---
Name: hx-bridge
Kind: chip
Mark:
  category: init
  content_type: application/javascript
  injection_target: head
  is_active: true
  type: vanilla_js
Access:
  tags:
  - portal
  - init
  - hx
  - websocket
  visibility: public
Link:
  amulet:
  - 0b67eea6-7b9d-4cfa-8dda-7e80a4332b30
---

# hx-bridge

The `hx://` WebSocket transport, standalone. Same wire protocol as
`init-terminal.js`'s `connect()`/`sendHxCommand()`, with every terminal/UI
concern stripped out: no xterm, no DOM rendering, no runeboard drawer
state. Exposes `window.HXBridge.run(cmd) -> Promise<string>` so a bare page
(e.g. `/init/hx`) can prove the transport works before any database,
terminal UI, or runeboard chrome exists.

## Protocol

Matches `init-terminal.js` exactly — do not diverge.

- **send:** `{id, cmd, context: {token, client_host, client_user}}`
- **receive:** `{type: "start"|"out"|"err"|"json"|"end"|"set_cookie", id, content: {data}}`

## Served content

Only the fenced block below is what actually ships to the browser — this
prose never leaves the server (extracted at impress time by
`parse_frontmatter_file`, which prefers a fenced block matching
`ruby.content_type` over the whole remainder when one exists).

```javascript
(function () {
    "use strict";

    var protocol = window.location.protocol === "https:" ? "wss:" : "ws:";
    var wsUrl = protocol + "//" + window.location.host + "/hx";

    var socket = null;
    var socketReady = null; // Promise, resolves once socket.onopen fires
    var pending = null; // { resolve, reject, buffer } for the in-flight command

    function hxUuid() {
        return 'xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx'.replace(/[xy]/g, function (c) {
            var r = Math.random() * 16 | 0;
            return (c === 'x' ? r : (r & 0x3 | 0x8)).toString(16);
        });
    }

    function ensureSocket() {
        if (socketReady) return socketReady;

        socketReady = new Promise(function (resolve, reject) {
            socket = new WebSocket(wsUrl);

            socket.onopen = function () {
                resolve(socket);
            };

            socket.onerror = function (err) {
                reject(err);
            };

            socket.onclose = function () {
                socket = null;
                socketReady = null;
                if (pending) {
                    pending.reject(new Error("hx:// connection closed"));
                    pending = null;
                }
            };

            socket.onmessage = function (event) {
                if (!pending) return;
                var msg;
                try {
                    msg = JSON.parse(event.data);
                } catch (e) {
                    return;
                }
                switch (msg.type) {
                    case "out":
                    case "err":
                        if (msg.content && msg.content.data) {
                            pending.buffer += msg.content.data;
                        }
                        break;
                    case "json":
                        if (msg.content && msg.content.data) {
                            // Render like the terminal's fallback path: lines,
                            // message, or raw JSON — whichever the payload has.
                            var data = msg.content.data;
                            if (data.lines) {
                                pending.buffer += data.lines.join("\n") + "\n";
                            } else if (data.message) {
                                pending.buffer += data.message + "\n";
                            } else {
                                pending.buffer += JSON.stringify(data) + "\n";
                            }
                        }
                        break;
                    case "end":
                        var p = pending;
                        pending = null;
                        p.resolve(p.buffer);
                        break;
                    // "start" and "set_cookie" — nothing a bare transport
                    // proof needs to act on.
                }
            };
        });

        return socketReady;
    }

    function run(cmd) {
        return ensureSocket().then(function (sock) {
            return new Promise(function (resolve, reject) {
                if (pending) {
                    reject(new Error("hx-bridge: a command is already in flight"));
                    return;
                }
                pending = { resolve: resolve, reject: reject, buffer: "" };
                sock.send(JSON.stringify({
                    id: hxUuid(),
                    cmd: cmd,
                    context: {
                        token: null,
                        client_host: window.location.host,
                        client_user: "hx-bridge"
                    }
                }));
            });
        });
    }

    window.HXBridge = { run: run };
})();
```
