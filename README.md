# Chrome DevTools Protocol — API Discovery Playbook

A practical workflow for reverse-engineering single-page web apps and Electron desktop apps via Chrome's built-in remote-debugging interface. Lower-trust footprint than a system-wide proxy CA, narrower blast radius than full network capture, and well-suited to modern SPAs whose APIs are buried inside obfuscated JavaScript bundles. Methodology only — no specific app targets.

---

## 1. When to use this vs mitmproxy

CDP is the right tool when:

- The target is an Electron, QtWebEngine, or CEF desktop app (most of these expose `--remote-debugging-port` if launched with the right flag, or via env var)
- The target is a browser SPA you can open in your own Chrome
- You want to use a dedicated Chrome `--user-data-dir` so the session is isolated from your daily browser
- You don't want to install a proxy CA system-wide (less invasive on shared machines)

mitmproxy is still the better tool when:

- The target is a native mobile app (iOS/Android) — CDP doesn't apply
- The desktop app doesn't expose remote debugging and can't be coerced into doing so
- You need to capture traffic that doesn't go through a Chromium engine (e.g. a Go binary, a JVM client)

The two tools are complementary. Use CDP first when the target is browser-shaped — it's faster to set up and the data you capture is already structured (DOM events, JS callstacks, source maps).

---

## 2. Launching Chrome with remote debugging

```bash
google-chrome \
  --remote-debugging-port=9222 \
  --user-data-dir="$HOME/.config/chrome-cdp-target" \
  https://example.com
```

`--user-data-dir` MUST point at a dedicated profile, not your daily browser profile. Reasons:

- Cookies, tokens, and saved passwords from your real session don't leak into capture artifacts
- Browser extensions in your daily profile can inject requests that pollute the capture
- Anything you accidentally do during exploration (signing in, accepting consent dialogs) stays scoped to a throwaway profile you can `rm -rf` later
- Your real browsing history isn't visible to scripts that read `chrome://history`

Once Chrome is up, list the open targets:

```bash
curl -s http://localhost:9222/json | jq '.[] | {title, url, webSocketDebuggerUrl}'
```

Each entry has a `webSocketDebuggerUrl` like `ws://localhost:9222/devtools/page/<id>` — that's what you connect to.

---

## 3. Picking a CDP client in Python

For a no-magic, low-dependency approach, use the `websockets` package and frame messages as JSON-RPC yourself. CDP is just JSON-RPC over a WebSocket — no client library is strictly required.

Higher-level alternatives exist:

- **`pychrome`** — a thin sync wrapper, fine for simple scripts
- **`playwright`** — full browser automation; ships its own browser, can attach to existing CDP via `connect_over_cdp()`
- **`puppeteer` (Node)** — same idea, JS ecosystem

Below is a 20-line example using `websockets` directly:

```python
import asyncio, json, websockets, httpx

async def main():
    targets = httpx.get("http://localhost:9222/json").json()
    page = next(t for t in targets if t["type"] == "page")
    ws_url = page["webSocketDebuggerUrl"]

    async with websockets.connect(ws_url, max_size=None) as ws:
        async def call(method, params=None, _id=[0]):
            _id[0] += 1
            await ws.send(json.dumps({"id": _id[0], "method": method, "params": params or {}}))
            while True:
                msg = json.loads(await ws.recv())
                if msg.get("id") == _id[0]:
                    return msg.get("result")

        await call("Page.enable")
        await call("Page.navigate", {"url": "https://example.com"})
        await asyncio.sleep(2)
        shot = await call("Page.captureScreenshot")
        open("shot.png", "wb").write(__import__("base64").b64decode(shot["data"]))

asyncio.run(main())
```

Keep a single `recv()` loop in real code so unsolicited events (everything without an `id`) don't get dropped.

---

## 4. Fetch domain — narrow interception (RECOMMENDED)

This section is the actual point of the playbook. The Fetch domain lets you intercept requests matching a URL pattern, inspect them, optionally rewrite, and continue. Three rules:

- **`Fetch.enable` with a `patterns` array restricts interception to endpoints you actually care about.** Don't enable it bare — you'll pause every request.
- **Every paused request must be released** via `Fetch.continueRequest` (let it through), `Fetch.fulfillRequest` (return a synthetic response), or `Fetch.failRequest` (block). If you forget, the page hangs forever waiting on that request.
- **For response capture, set `requestStage: "Response"`** and on each pause call `Fetch.getResponseBody` then `Fetch.continueResponse` to release.

```python
await call("Fetch.enable", {
    "patterns": [
        {"urlPattern": "*api/graphql*", "requestStage": "Request"},
        {"urlPattern": "*api/graphql*", "requestStage": "Response"},
    ]
})

# In your event loop:
async for raw in ws:
    msg = json.loads(raw)
    if msg.get("method") == "Fetch.requestPaused":
        p = msg["params"]
        rid = p["requestId"]
        if "responseStatusCode" in p:
            body = await call("Fetch.getResponseBody", {"requestId": rid})
            print("RESP", p["request"]["url"], body.get("base64Encoded"), len(body.get("body", "")))
            await call("Fetch.continueResponse", {"requestId": rid})
        else:
            print("REQ", p["request"]["method"], p["request"]["url"], p["request"].get("postData", "")[:200])
            await call("Fetch.continueRequest", {"requestId": rid})
```

### Why not the Network domain?

`Network.enable` captures EVERY request — every favicon, every analytics beacon, every chunk of every JS bundle. On a busy SPA this saturates the CDP WebSocket: events arrive faster than your client can drain them, the buffer fills, and the browser's own UI starts stalling because the DevTools transport is backpressured. Tabs stop loading, clicks lag, the whole browser feels broken.

**Use Fetch with a URL pattern when you only need a handful of endpoints.** Reserve `Network.enable` for short, scoped sessions where you genuinely need the full firehose — and even then, disable it as soon as you have what you need.

---

## 5. HAR export — the no-code path

Sometimes you don't need to script anything. Open DevTools (F12) → **Network** tab → reproduce the action you care about → right-click any request → **"Save all as HAR with content"**.

The HAR file is just JSON — every request, response, headers, body, timing. Parse it later in Python:

```python
import json
har = json.load(open("example.har"))
for entry in har["log"]["entries"]:
    req = entry["request"]
    if "graphql" in req["url"]:
        print(req["method"], req["url"])
        for h in req["headers"]:
            print(" ", h["name"], h["value"][:80])
```

Use HAR export when:

- It's a one-off capture and you don't need real-time interception
- You want to share the trace with someone else for offline analysis
- You're not sure yet which endpoints matter, and you'd rather grep through everything once than guess a Fetch pattern

CDP scripting wins when you need to drive the page programmatically, run a long capture, or transform requests on the fly.

---

## 6. Bundle grepping for SPA APIs

Modern SPAs ship their GraphQL queries, mutation strings, REST endpoint paths, and variable shapes inside `/static/assets/*.js` bundles. You often don't need to fire a single live mutation to map the API surface.

Workflow:

1. Drive a CDP-attached tab through a few **read-only** screens — list views, detail pages, settings panels you can open without saving
2. The browser eagerly fetches the JS chunks needed to render anything reachable from those views, including the chunks that *would* fire mutations if the user clicked
3. Dump the loaded scripts and grep them

To dump every script the page has loaded:

```python
await call("Debugger.enable")
# Listen for Debugger.scriptParsed events, collect scriptIds
# Then for each:
src = await call("Debugger.getScriptSource", {"scriptId": sid})
open(f"scripts/{sid}.js", "w").write(src["scriptSource"])
```

Then on disk:

```bash
grep -hEo 'mutation\s+\w+[^{]*\{[^}]+\}' scripts/*.js | sort -u
grep -hEo 'query\s+\w+[^{]*\{[^}]+\}'    scripts/*.js | sort -u
grep -hEo '"/api/[a-zA-Z0-9/_-]+"'        scripts/*.js | sort -u
```

This gives you mutation names, the variables they accept, and the REST path templates — without authenticating against the server's mutation endpoint at all. Pair the grep output with HAR/Fetch captures of the matching live requests and you have the full schema.

---

## 7. Replay with curl_cffi (TLS fingerprint matters)

Most production sites sit behind a CDN that fingerprints TLS handshakes (JA3/JA4). Plain `requests` ships Python's TLS stack — easy to flag — and gets a 403 or a captcha challenge even with perfect headers and cookies.

`curl_cffi` ships actual Chrome's TLS profile via libcurl-impersonate. Use it any time you're replaying captured browser traffic:

```python
from curl_cffi import requests as cffi_requests

s = cffi_requests.Session(impersonate="chrome")

# Reuse cookies you pulled out of the CDP session
for k, v in chrome_cookies.items():
    s.cookies.set(k, v, domain=".example.com")

r = s.post(
    "https://api.example.com/graphql",
    json=payload,
    headers={
        "User-Agent": captured_ua,
        "Origin": "https://example.com",
        "Referer": "https://example.com/some/path",
        "Accept-Language": "en-US,en;q=0.9",
        "X-Custom-Tenant": tenant_id,  # whatever custom headers you saw
    },
)
```

Re-use the **exact** request headers you saw on the wire. `User-Agent`, `Origin`, `Referer`, `Accept-Language`, `Content-Type`, plus any custom `X-...` tenant or scope headers. A missing custom header is the #1 reason a captured request "works in the browser, fails in my script." When in doubt, copy every non-cookie request header verbatim, then prune one at a time to find which ones the server actually checks.

If a request still fails with matching headers and TLS profile, the server may be checking a separate token cookie (some apps issue scoped tokens per subdomain or per resource type), or a header derived from the browser's extension fingerprint — both are visible in the HAR/CDP capture if you look carefully.

---

## 8. Cleanup and safety

Captured traffic is sensitive. Treat it the same way you'd treat a `.env` file.

- Never commit your `--user-data-dir` profile directory — it contains login cookies, local storage, IndexedDB, often saved auth state
- Never commit captured request bodies, HAR files, or response dumps without redacting cookies, bearer tokens, signed URLs, and any fields that look like session identifiers
- `.gitignore` the capture directories from day one. A reasonable starter:

  ```
  scripts/
  captures/
  *.har
  cookies.json
  user-data-dir/
  ```

- When you're done with a target, kill the Chrome instance and `rm -rf` the dedicated profile directory. Don't keep "old captures" lying around on your laptop
- Rotate any session, refresh, or API tokens that were captured during exploration if the target supports it. Long-lived tokens that touched disk during a debug session should be considered burned
- If you share captures with a teammate, share them through an end-to-end encrypted channel and delete after the joint debugging session ends

The whole point of a dedicated user-data-dir is that cleanup is a single `rm -rf`. Use that.
