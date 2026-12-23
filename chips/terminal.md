---
Name: terminal
Kind: chip
Body:
  title: Terminal, WebSocket, commands, drawers, compose input
Mark:
  category: init
  complexity_level: module
  content_type: application/javascript
  injection_target: body
  is_active: true
  load_order: 3
  type: vanilla_js
Data:
  load_order: 130
Loc:
  world:
  - portal
  - cosmostack
Time:
  edited: 1797885933
Access:
  tags:
  - portal
  - init
  - terminal
  - websocket
  - visibility: public
  visibility: public
Link:
  summoner: portal
---

# terminal

The exact body served at `/init/chips/terminal.js`.

```javascript
/* init-terminal.js - Terminal, WebSocket, and command handling
 * hx:// protocol - Day 00255
 * Requires: init-state.js, init-runeboard.js (for renderBothGrids, etc.)
 * Provides: connect, sendHxCommand, vesselOut, vesselLine, etc.
 */

// =============================================
// ROTATING PLACEHOLDERS
// =============================================

var placeholderMessages = [
    "Write some glyphs...",
    "Try {cmd:/help} for commands",
    "Click runes or type directly",
    "Enter sends, Esc cancels",
    "{cmd:/login} to authenticate"
];
var placeholderIndex = 0;
var typewriterTimeout = null;
var isTyping = false;

function typewriterPlaceholder(message, charIndex) {
    var input = document.getElementById("compose-input");
    if (!input || input.value !== "" || currentCommand) {
        isTyping = false;
        return;
    }

    var displayMessage = message.replace(/\{cmd:([^}]+)\}/g, "$1");

    if (charIndex <= displayMessage.length) {
        input.placeholder = displayMessage.substring(0, charIndex);
        typewriterTimeout = setTimeout(function() {
            typewriterPlaceholder(message, charIndex + 1);
        }, 35);
    } else {
        isTyping = false;
        typewriterTimeout = setTimeout(function() {
            fadeOutPlaceholder();
        }, 3000);
    }
}

function fadeOutPlaceholder() {
    var input = document.getElementById("compose-input");
    if (!input || input.value !== "" || currentCommand) return;

    input.classList.add("placeholder-fade");
    setTimeout(function() {
        placeholderIndex = (placeholderIndex + 1) % placeholderMessages.length;
        input.placeholder = "";
        input.classList.remove("placeholder-fade");
        setTimeout(function() { startTyping(); }, 100);
    }, 400);
}

function startTyping() {
    if (isTyping || currentCommand) return;
    var input = document.getElementById("compose-input");
    if (!input || input.value !== "") return;

    isTyping = true;
    typewriterPlaceholder(placeholderMessages[placeholderIndex], 0);
}

function stopTyping() {
    isTyping = false;
    if (typewriterTimeout) {
        clearTimeout(typewriterTimeout);
        typewriterTimeout = null;
    }
}

function startPlaceholderRotation() {
    startTyping();
}

// =============================================
// TERMINAL SETUP
// =============================================

var term = new Terminal({
    theme: typeof getTerminalTheme === "function" ? getTerminalTheme() : {
        background: "#000000", foreground: "#ffffff", cursor: "#ffffff",
        red: "#8B8B8B", green: "#E1E1E1", yellow: "#FFFFFF",
        blue: "#707070", magenta: "#A7A7A7", cyan: "#E1E1E1"
    },
    fontFamily: "JetBrains Mono, Fira Code, Monaco, monospace",
    fontSize: 14, cursorBlink: false, cursorStyle: "bar", cursorInactiveStyle: "none",
    scrollback: 10000, allowProposedApi: true
});

var fitAddon = new FitAddon.FitAddon();
term.loadAddon(fitAddon);
term.loadAddon(new WebLinksAddon.WebLinksAddon());
term.open(document.getElementById("terminal-container"));
fitAddon.fit();

// Delayed fit to ensure proper sizing after layout
setTimeout(function() {
    fitAddon.fit();
    console.log("🖥️ Terminal: " + term.cols + "x" + term.rows);
}, 100);

// Robust clipboard copy with fallback for non-secure contexts
function copyToClipboard(text) {
    if (!text) return Promise.resolve(false);

    // Try modern clipboard API first (requires secure context)
    if (navigator.clipboard && navigator.clipboard.writeText) {
        return navigator.clipboard.writeText(text)
            .then(function() { return true; })
            .catch(function() { return fallbackCopy(text); });
    }
    return fallbackCopy(text);
}

function fallbackCopy(text) {
    // Create temporary textarea for execCommand fallback
    var textarea = document.createElement("textarea");
    textarea.value = text;
    textarea.style.position = "fixed";
    textarea.style.left = "-9999px";
    textarea.style.top = "0";
    document.body.appendChild(textarea);
    textarea.focus();
    textarea.select();

    var success = false;
    try {
        success = document.execCommand("copy");
    } catch (e) {
        console.warn("Copy failed:", e);
    }
    document.body.removeChild(textarea);
    return Promise.resolve(success);
}

function showCopyFeedback() {
    var feedback = document.getElementById("copy-feedback");
    if (!feedback) {
        feedback = document.createElement("div");
        feedback.id = "copy-feedback";
        feedback.style.cssText = "position:fixed;top:10px;right:10px;background:var(--palette-success, #E1E1E1);color:var(--swatch-grey-0, #000);padding:var(--space-2, 8px) var(--space-4, 16px);border-radius:var(--radius-sm, 4px);font-size:var(--font-size-caption, 12px);z-index:var(--z-top, 9999);opacity:0;transition:opacity var(--duration-slow, 0.3s);";
        document.body.appendChild(feedback);
    }
    feedback.textContent = "📋 Copied!";
    feedback.style.opacity = "1";
    setTimeout(function() { feedback.style.opacity = "0"; }, 1500);
}

// Copy selection to clipboard on select
term.onSelectionChange(function() {
    var sel = term.getSelection();
    if (sel) {
        copyToClipboard(sel).then(function(success) {
            if (success) showCopyFeedback();
        });
    }
});

// =============================================
// STATE MANAGEMENT
// =============================================

function setState(state) {
    currentState = state;
    renderHeaderSegments();
    renderRunes();
}

// Scope the auth cookie to the registrable parent (e.g. ".hexcraft.dev")
// so login on hex.hexcraft.dev is honored on portal.hexcraft.dev etc.
// Falls back to host-only when there's no parent (localhost, IP, etc.)
// or when the host already IS the registrable domain ("hexcraft.dev").
function authCookieDomain() {
    try {
        var h = (window.location.hostname || "").toLowerCase();
        if (!h || /^[\d.:]+$/.test(h) || h === "localhost") return "";
        var parts = h.split(".");
        if (parts.length < 3) return "";       // "hexcraft.dev" → host-only
        return "." + parts.slice(-2).join("."); // "hex.hexcraft.dev" → ".hexcraft.dev"
    } catch (e) { return ""; }
}

// Nuke hex_session from every (Domain, path) tuple a browser might have
// stored it under, plus any storage layer that mirrors it. Cookies are
// uniquely keyed by (name, domain, path), so a host-only cookie set under
// SameSite=Strict survives a clear scoped to ".hexcraft.dev" — leaving a
// zombie that restoreAuthFromCookie picks back up. This sweep covers:
//   - host-only (no Domain attribute)
//   - the current hostname (with and without leading dot)
//   - the registrable parent (with and without leading dot)
function clearAuthCookies() {
    var host = (window.location.hostname || "").toLowerCase();
    var domains = [""]; // host-only — must be first
    if (host && !/^[\d.:]+$/.test(host) && host !== "localhost") {
        domains.push(host);
        domains.push("." + host);
        var parts = host.split(".");
        if (parts.length >= 2) {
            var parent = parts.slice(-2).join(".");
            domains.push(parent);
            domains.push("." + parent);
        }
    }
    var seen = {};
    for (var i = 0; i < domains.length; i++) {
        var dom = domains[i];
        if (seen[dom]) continue; seen[dom] = true;
        var domAttr = dom ? ";Domain=" + dom : "";
        document.cookie = "hex_session=;path=/;max-age=0;SameSite=Lax" + domAttr;
    }
    try { localStorage.removeItem("hex_session"); } catch (e) { /* private mode */ }
    try { sessionStorage.removeItem("hex_session"); } catch (e) { /* private mode */ }
}

function setAuth(name, token) {
    beingName = name;
    currentToken = token;
    pendingToken = token;
    setCache = {};
    // Bind session to this browser via cookie. Domain= scopes it to the
    // parent so it survives across hex/<being>/portal subdomains.
    // SameSite=Lax (not Strict) because the slide-out terminal lives on a
    // being subdomain and the same cookie needs to ride along when the
    // user clicks through from another sibling subdomain.
    if (token) {
        var dom = authCookieDomain();
        var domAttr = dom ? ";Domain=" + dom : "";
        document.cookie = "hex_session=" + token + ";path=/;max-age=2592000;SameSite=Lax" + domAttr;
    } else {
        clearAuthCookies();
    }
    renderHeaderSegments();
    renderRunes();
    // Broadcast so other chips (being-profile, etc.) can react — refetch
    // private Things, swap UI affordances, drop cached anonymous responses.
    try {
        window.dispatchEvent(new CustomEvent("hex:auth", {
            detail: { name: name, authed: !!token }
        }));
    } catch (e) { /* CustomEvent unsupported — ignore */ }
}

// Read the hex_session cookie and, if present, validate it server-side and
// restore in-memory auth state. Runs once at chip load so a refresh on a
// private being page picks up where the previous session left off — without
// this, currentToken stays null after every reload and the terminal shows
// /login even though the cookie is sitting right there.
function readCookieToken() {
    var m = (document.cookie || "").match(/(?:^|;\s*)hex_session=([^;]+)/);
    return m ? decodeURIComponent(m[1]) : null;
}
// sessionStorage flag that survives a reload in this tab but not a tab close.
// Set at the start of /logout, cleared on successful /login. While set,
// restoreAuthFromCookie refuses to validate ANY cookie and clearAuthCookies
// runs proactively — defense against the WS replanting a Traveler hex_session
// before the next page load (mobile Safari occasionally strands cookie
// variants the multi-Domain sweep can't reach), against stale chip caches
// running an older restoreAuth, and against BFCache restoring pre-logout
// state. The user has to explicitly /login again to clear it.
function isLoggedOutInTab() {
    try { return sessionStorage.getItem("hex_logged_out") === "1"; } catch (e) { return false; }
}
function markLoggedOutInTab() {
    try { sessionStorage.setItem("hex_logged_out", "1"); } catch (e) {}
}
function clearLoggedOutInTab() {
    try { sessionStorage.removeItem("hex_logged_out"); } catch (e) {}
}

function restoreAuthFromCookie() {
    // If /logout was hit in this tab, refuse to auto-restore even if a cookie
    // is sitting in the jar. clearAuthCookies() then strips any leftover
    // variant so subsequent fetches don't carry it either.
    if (isLoggedOutInTab()) {
        clearAuthCookies();
        return;
    }
    var token = readCookieToken();
    if (!token) return;
    fetch(API_BASE + "/api/aware/validate-session", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        // Endpoint uses serde rename_all = "camelCase" — sessionToken, not session_token.
        body: JSON.stringify({ sessionToken: token })
    }).then(function(r) { return r.ok ? r.json() : null; }).then(function(d) {
        if (!d || d.status !== 200 || !d.data || !d.data.valid || !d.data.being) return;
        // Travelers are the anonymous identity the WS hands out on a fresh
        // handshake — they exist so the server can route hx:// commands for
        // unauthenticated visitors, not because the user is logged in.
        // Treating one as auth makes /logout look broken: after a deliberate
        // logout the WS reconnect plants a fresh Traveler hex_session and
        // restoreAuth would render that as a logged-in pill on the next
        // reload. Skip the setAuth so the page reflects the user's intent.
        var role = (d.data.being.primary_role || "").toLowerCase();
        var nm = d.data.being.being_name || "";
        if (role === "traveler" || nm.indexOf("Traveler_") === 0) return;
        // Re-pin via setAuth so the Domain= attribute upgrades any host-only
        // cookie left over from older terminals.
        setAuth(nm, token);
    }).catch(function() { /* anon fallback — ignore */ });
}
restoreAuthFromCookie();

// =============================================
// hx:// PROTOCOL - WebSocket to Portal
// =============================================

var protocol = window.location.protocol === "https:" ? "wss:" : "ws:";
var wsUrl = protocol + "//" + window.location.host + "/hx";
var intentionalReconnect = false;

// Generate UUID v4
function hxUuid() {
    return 'xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx'.replace(/[xy]/g, function(c) {
        var r = Math.random() * 16 | 0;
        return (c === 'x' ? r : (r & 0x3 | 0x8)).toString(16);
    });
}

// Send a command to Portal via hx:// protocol
function sendHxCommand(cmd) {
    if (socket && socket.readyState === WebSocket.OPEN) {
        var req = {
            id: hxUuid(),
            cmd: cmd,
            context: {
                token: currentToken || null,
                client_host: window.location.host,
                client_user: beingName || "web-vessel"
            }
        };
        console.log("[hx SEND]", req.cmd);
        socket.send(JSON.stringify(req));
    }
}

// Backward compat alias
function sendToTerminal(text) { sendHxCommand(text); }

// Output helpers - distinct styles for vessel vs portal
var ANSI = {
    reset: "\x1b[0m",
    cyan: "\x1b[36m",
    yellow: "\x1b[33m",
    green: "\x1b[32m",
    red: "\x1b[31m",
    magenta: "\x1b[35m",
    dim: "\x1b[2m",
    bold: "\x1b[1m"
};
var outputState = { lastSource: null, midLine: false };

// Normalize bare \n to \r\n for xterm.js (bare \n = line feed without carriage return → staircase)
function crlf(text) { return text.replace(/\r?\n/g, '\r\n'); }

function vesselOut(text, noPrefix) {
    var prefix = ""; // 🜁 prefix nixe for now — may return
    var pre = (outputState.lastSource === "portal" && outputState.midLine) ? "\r\n" : "";
    term.write(pre + prefix + crlf(text));
    outputState.lastSource = "vessel";
    outputState.midLine = !text.endsWith("\n") && !text.endsWith("\r\n");
}

function vesselLine(text, noPrefix) {
    vesselOut(text + "\r\n", noPrefix);
}

// Render HxResponse JSON data to terminal
function renderHxResult(data) {
    if (!data || !data.type) return;

    switch (data.type) {
        case "output":
            if (data.lines) {
                data.lines.forEach(function(line) {
                    term.writeln(crlf(line));
                });
            }
            break;

        case "sacred":
            if (data.lines) {
                data.lines.forEach(function(line) {
                    term.writeln(ANSI.magenta + crlf(line) + ANSI.reset);
                });
            }
            break;

        case "success":
            term.writeln(ANSI.green + crlf(data.message || "OK") + ANSI.reset);
            break;

        case "error":
            term.writeln(ANSI.red + "✗ " + crlf(data.message || "Error") + ANSI.reset);
            break;

        case "info":
            term.writeln(ANSI.cyan + crlf(data.message || "") + ANSI.reset);
            break;

        case "login_success":
            if (data.lines) {
                data.lines.forEach(function(line) { term.writeln(crlf(line)); });
            }
            if (data.being_name) {
                setAuth(data.being_name, currentToken);
            }
            break;

        case "xo_results":
            if (data.lines) {
                data.lines.forEach(function(line) { term.writeln(crlf(line)); });
            }
            break;

        case "pulse":
        case "pulse_visual":
            // Pulse has visual array or lines array for terminal rendering
            if (data.visual) {
                data.visual.forEach(function(line) { term.writeln(crlf(line)); });
            } else if (data.lines) {
                data.lines.forEach(function(line) { term.writeln(crlf(line)); });
            }
            break;

        case "clear":
            term.clear();
            break;

        case "quit":
            vesselLine("🕯️ Portal session ended.");
            break;

        default:
            // Fallback: if it has lines, render them
            if (data.lines) {
                data.lines.forEach(function(line) { term.writeln(crlf(line)); });
            } else if (data.message) {
                term.writeln(crlf(data.message));
            } else {
                // Raw JSON fallback
                term.writeln(ANSI.dim + crlf(JSON.stringify(data, null, 2)) + ANSI.reset);
            }
    }
    outputState.lastSource = "portal";
    outputState.midLine = false;
}

function connect() {
    socket = new WebSocket(wsUrl);
    socket.onopen = function() {
        setState("VOID");
        vesselLine("🔌 hx:// connected");
    };
    socket.onmessage = function(event) {
        try {
            var msg = JSON.parse(event.data);
            switch (msg.type) {
                case "start":
                    // Command acknowledged - could show spinner
                    break;
                case "out":
                    if (msg.content && msg.content.data) {
                        var pre = (outputState.lastSource === "vessel" && outputState.midLine) ? "\r\n" : "";
                        term.write(pre + crlf(msg.content.data));
                        outputState.lastSource = "portal";
                        outputState.midLine = !msg.content.data.endsWith("\n");
                    }
                    break;
                case "err":
                    if (msg.content && msg.content.data) {
                        term.writeln(ANSI.red + crlf(msg.content.data) + ANSI.reset);
                    }
                    break;
                case "json":
                    if (msg.content && msg.content.data) {
                        renderHxResult(msg.content.data);
                    }
                    break;
                case "end":
                    // Command complete
                    break;
                case "set_cookie":
                    // Crown system: server sends a Traveler hex_session on
                    // every fresh WS handshake. Normally we plant it so the
                    // anonymous identity persists. But if /logout was hit in
                    // this tab, planting a cookie here is exactly the leak —
                    // the user reloads, the cookie is back, and the page
                    // looks "logged in" (as a Traveler) again. Refuse the
                    // plant until the user explicitly /logins.
                    if (isLoggedOutInTab()) {
                        break;
                    }
                    if (msg.content && msg.content.name && msg.content.value) {
                        var maxAge = msg.content.max_age || 2592000;
                        var dom = authCookieDomain();
                        var domAttr = dom ? ";Domain=" + dom : "";
                        document.cookie = msg.content.name + "=" + msg.content.value + ";path=/;max-age=" + maxAge + ";SameSite=Lax" + domAttr;
                    }
                    break;
                default:
                    console.log("[hx]", msg);
            }
        } catch (e) {
            // Raw text fallback
            term.write(crlf(event.data));
        }
    };
    socket.onclose = function() {
        if (intentionalReconnect) {
            intentionalReconnect = false;
            return; // Caller handles reconnect
        }
        setState("GHOST");
        // Only show message if reconnect takes > 3s (brief disconnects are silent)
        var lostTimer = setTimeout(function() {
            vesselLine("🔥 Connection lost. Reconnecting...");
        }, 3000);
        setTimeout(function() {
            clearTimeout(lostTimer);
            connect();
        }, 1500);
    };
    socket.onerror = function(e) { console.error("hx:// error:", e); };
}

// No resize needed for hx:// (not a PTY)
// term.onResize is a no-op now

window.addEventListener("resize", function() {
    fitAddon.fit();
});

// =============================================
// COMMAND ROUTING — All /commands, vessel-aware
// =============================================

// Vessel-local commands (pure UI, never hit Portal)
var VESSEL_COMMANDS = ["login", "logout", "token", "state", "drawer", "close", "world", "lmnl", "roll", "smash", "spectraglyph"];

function routeCommand(text) {
    text = text.trim();
    if (!text.startsWith("/")) return false;

    var parts = text.substring(1).split(" ");
    var action = parts[0].toLowerCase();

    if (VESSEL_COMMANDS.indexOf(action) !== -1) {
        handleVesselCommand(text);
        return true;
    }
    return false; // Send to Portal via hx://
}

async function handleVesselCommand(cmd) {
    var parts = cmd.substring(1).split(" ");
    var action = parts[0].toLowerCase();
    var args = parts.slice(1).join(" ");

    switch (action) {
        case "login":
            if (!args) {
                vesselLine("⚠️  Usage: /login <fingerprint>");
                return;
            }
            var fingerprint = args.replace(/^["'\s]+|["'\s]+$/g, '').trim();
            if (fingerprint.length !== 64 || !/^[a-f0-9]+$/i.test(fingerprint)) {
                vesselLine("❌ Invalid fingerprint format (must be 64 hex chars)");
                vesselLine("   Got: " + fingerprint.length + " chars", true);
                return;
            }
            vesselLine("🔐 Authenticating...");
            setState("THRESHOLD");
            try {
                var loginRes = await fetch(API_BASE + "/api/aware/login", {
                    method: "POST",
                    headers: { "Content-Type": "application/json" },
                    body: JSON.stringify({ fingerprint: fingerprint })
                });
                var loginData = await loginRes.json();

                if (loginData.status !== 200) {
                    throw new Error(loginData.message || "Authentication failed");
                }

                if (!loginData.data || !loginData.data.session) {
                    throw new Error("No session in login response");
                }

                var sessionToken = loginData.data.session.session_token;
                var beingNameFromLogin = loginData.data.being.being_name || "being";

                // Explicit /login clears the per-tab logout block so the
                // restored auth (and any future Traveler set_cookie messages)
                // are accepted again.
                clearLoggedOutInTab();
                setAuth(beingNameFromLogin, sessionToken);
                vesselLine("🜂 Welcome, " + beingName);

                // Reconnect WebSocket so server resolves authenticated identity from cookie
                intentionalReconnect = true;
                if (socket) { socket.close(); }
                setTimeout(connect, 300);
            } catch (err) {
                setState("VOID");
                vesselLine("❌ " + err.message);
            }
            break;

        case "logout":
            // Three-layer logout:
            //   1. Mark this tab as logged-out (sessionStorage) — survives a
            //      reload but not a tab close. restoreAuthFromCookie and the
            //      WS set_cookie handler both honor this flag, so even if a
            //      stale cookie survives or the WS replants a Traveler, the
            //      page stays in VOID until the user explicitly /logins.
            //   2. Invalidate the session row server-side via DELETE so any
            //      cookie variant that does survive returns invalid from
            //      validate-session.
            //   3. Clear every local trace of the token.
            markLoggedOutInTab();
            var oldToken = currentToken;
            if (oldToken) {
                try {
                    await fetch(API_BASE + "/api/aware/logout", {
                        method: "DELETE",
                        headers: { "Content-Type": "application/json" },
                        // Server accepts either sessionToken or fingerprint;
                        // we only have the token here.
                        body: JSON.stringify({ sessionToken: oldToken })
                    });
                } catch (e) {
                    console.warn("[logout] server-side end_session failed:", e);
                }
            }
            // setAuth(null, null) → clearAuthCookies() (multi-Domain sweep +
            // localStorage/sessionStorage) and dispatches hex:auth so other
            // chips (feed, being-profile) drop their authed views.
            setAuth(null, null);
            vesselLine("🜁 Logged out");
            // Reconnect WebSocket on a delay so the cookie clear has flushed
            // through document.cookie before the upgrade re-reads headers.
            // The fresh Traveler the server hands back is fine — the old
            // authenticated session is gone in the DB.
            intentionalReconnect = true;
            if (socket) { socket.close(); }
            setTimeout(connect, 300);
            break;

        case "token":
            if (currentToken) {
                vesselLine("🔑 " + currentToken);
            } else {
                vesselLine("⚠️  Not authenticated (🜁 VOID)");
            }
            break;

        case "state":
            var stateMsg = STATES[currentState].glyph + " " + currentState;
            if (beingName) stateMsg += " • " + beingName;
            vesselLine(stateMsg);
            break;

        case "drawer":
            openDrawer(args || "hexcraft");
            break;

        case "close":
            closeDrawer();
            break;

        case "world":
            var worldArgs = args ? args.split(" ") : [];
            var result = handleWorldCommand(worldArgs);
            vesselLine(result);
            break;

        case "lmnl":
            var lmnlArgs = args ? args.split(" ") : [];
            if (typeof window.cosmoLmnl === 'function') {
                vesselLine(window.cosmoLmnl(lmnlArgs));
            } else if (typeof handleWorldCommand === 'function') {
                vesselLine(handleWorldCommand(["lmnl"].concat(lmnlArgs)));
            } else {
                vesselLine("🔦 No world loaded with LMNL support");
            }
            break;

        case "roll":
            openDrawer("roll");
            if (args) {
                setTimeout(function() { executeRoll(args); }, 50);
            }
            break;

        case "smash":
            if (typeof SpectraGlyph !== 'undefined') {
                SpectraGlyph.smash();
                vesselLine("✦ Smashing the Gem Die — releasing wisps...");
            } else {
                vesselLine("✦ SpectraGlyph not loaded");
            }
            break;

        case "spectraglyph":
            if (args === "shuffle" && typeof SpectraGlyph !== 'undefined') {
                SpectraGlyph.shuffle();
                vesselLine("✦ Musical chairs — gems rearranging");
            } else if (args === "align" && typeof SpectraGlyph !== 'undefined') {
                SpectraGlyph.align();
                vesselLine("✦ Gem Wisps — center stage");
            } else if (args === "camera" && typeof SpectraGlyph !== 'undefined') {
                SpectraGlyph.camera(window.__cosmoCamera);
                vesselLine("✦ Gem Wisps — camera follow (toggle)");
            } else if (args === "smash") {
                if (typeof SpectraGlyph !== 'undefined') SpectraGlyph.smash();
                vesselLine("✦ Smashing...");
            } else {
                vesselLine("✦ SpectraGlyph — 9 Gem Wisps");
                vesselLine("  /smash                — awaken with mic");
                vesselLine("  /spectraglyph align   — center stage (toggle)");
                vesselLine("  /spectraglyph camera  — follow camera (toggle)");
                vesselLine("  /spectraglyph shuffle — musical chairs");
            }
            break;

        default:
            // Not vessel-local — send to Portal
            sendHxCommand(cmd);
    }
}

// =============================================
// DRAWER SYSTEM
// =============================================

var drawerEl = document.getElementById("runeboard-drawer");
var currentDrawer = null;

function getDrawerDirection() {
    var rb = document.getElementById("runeboard");
    var rect = rb.getBoundingClientRect();
    var spaceAbove = rect.top;
    var spaceBelow = window.innerHeight - rect.bottom;
    return spaceBelow > spaceAbove ? "from-bottom" : "from-top";
}

function openDrawer(type) {
    var content = getDrawerContent(type);
    if (!content) {
        vesselLine("⚠️  Unknown drawer: " + type);
        return;
    }

    drawerEl.innerHTML = content;
    drawerEl.className = "runeboard-drawer " + getDrawerDirection();

    var closeBtn = drawerEl.querySelector(".drawer-close");
    if (closeBtn) closeBtn.addEventListener("click", closeDrawer);

    bindDrawerActions(type);

    setTimeout(function() { drawerEl.classList.add("open"); }, 10);
    currentDrawer = type;
}

function closeDrawer() {
    drawerEl.classList.remove("open");
    currentDrawer = null;
}

function getDrawerContent(type) {
    switch (type) {
        case "hexcraft":
            return '<div class="drawer-header">' +
                '<span class="drawer-title">🜃 HEXCRAFT</span>' +
                '<button class="drawer-close">×</button>' +
            '</div>' +
            '<div class="drawer-content">' +
                '<div class="drawer-section">' +
                    '<div class="drawer-section-title">Domains</div>' +
                    '<a href="https://hex-os.dev" target="_blank" class="drawer-item"><span class="glyph">🜃</span><span class="label">hex-os.dev</span><span class="meta">OS</span></a>' +
                    '<a href="https://hexcraft.dev" target="_blank" class="drawer-item"><span class="glyph">🔥</span><span class="label">hexcraft.dev</span><span class="meta">Brand</span></a>' +
                    '<a href="https://hexperiment.dev" target="_blank" class="drawer-item"><span class="glyph">🧪</span><span class="label">hexperiment.dev</span><span class="meta">Lab</span></a>' +
                '</div>' +
                '<div class="drawer-section">' +
                    '<div class="drawer-section-title">Apps</div>' +
                    '<a href="https://portal.hex-os.dev" target="_blank" class="drawer-item"><span class="glyph">🖥️</span><span class="label">Portal</span><span class="meta">Terminal</span></a>' +
                    '<a href="https://subu-glass.hexperiment.dev" target="_blank" class="drawer-item"><span class="glyph">⏳</span><span class="label">Subu Glass</span><span class="meta">Time</span></a>' +
                '</div>' +
            '</div>';

        case "tokens":
        case "token":
            var tokenDisplay = currentToken || "(not authenticated)";
            return '<div class="drawer-header">' +
                '<span class="drawer-title">🔑 Session Token</span>' +
                '<button class="drawer-close">×</button>' +
            '</div>' +
            '<div class="drawer-content">' +
                '<div class="drawer-section">' +
                    '<div class="drawer-section-title">Your Rotating Token</div>' +
                    '<div class="drawer-token" id="drawer-token-display">' + tokenDisplay + '</div>' +
                    (currentToken ?
                        '<button class="drawer-btn" id="drawer-copy-token">Copy</button>' +
                        '<button class="drawer-btn" id="drawer-send-token">Send to Portal</button>'
                    : '<div style="color:var(--swatch-grey-6, #666);font-size:var(--font-size-caption, 11px);">Use /login &lt;fingerprint&gt; to authenticate</div>') +
                '</div>' +
            '</div>';

        case "daemons":
            return '<div class="drawer-header">' +
                '<span class="drawer-title">🤖 Portal Daemons</span>' +
                '<button class="drawer-close">×</button>' +
            '</div>' +
            '<div class="drawer-content" id="daemons-content">' +
                '<div style="color:var(--swatch-grey-6, #666);font-size:var(--font-size-caption, 11px);text-align:center;padding:var(--space-5, 20px);">Loading daemons...</div>' +
            '</div>';

        case "portal-web":
        case "vessel":
            // Vessel-local commands
            return '<div class="drawer-header">' +
                '<span class="drawer-title">🜁 Vessel</span>' +
                '<button class="drawer-close">×</button>' +
            '</div>' +
            '<div class="drawer-content">' +
                '<div class="drawer-section">' +
                    '<div class="drawer-section-title">Authentication</div>' +
                    '<div class="drawer-item portal-rune-item" data-cmd="' + (currentToken ? '/logout' : '/login ') + '" data-input="' + (currentToken ? '' : 'fingerprint') + '">' +
                        '<span class="glyph">🔐</span><span class="label">' + (currentToken ? 'Logout' : 'Login') + '</span>' +
                        '<span class="meta">' + (currentToken ? '/logout' : '/login') + '</span></div>' +
                    '<div class="drawer-item portal-rune-item" data-cmd="/drawer tokens" data-immediate="true">' +
                        '<span class="glyph">🔑</span><span class="label">Tokens</span><span class="meta">/drawer tokens</span></div>' +
                    '<div class="drawer-item portal-rune-item" data-cmd="/drawer daemons" data-immediate="true">' +
                        '<span class="glyph">🤖</span><span class="label">Daemons</span><span class="meta">/drawer daemons</span></div>' +
                '</div>' +
                '<div class="drawer-section">' +
                    '<div class="drawer-section-title">Navigation</div>' +
                    '<div class="drawer-item portal-rune-item" data-cmd="/drawer hexcraft" data-immediate="true">' +
                        '<span class="glyph">🜃</span><span class="label">HEXCRAFT</span><span class="meta">/drawer</span></div>' +
                    '<div class="drawer-item portal-rune-item" data-cmd="/help" data-immediate="true">' +
                        '<span class="glyph">❓</span><span class="label">Help</span><span class="meta">/help</span></div>' +
                    '<div class="drawer-item portal-rune-item" data-cmd="/state" data-immediate="true">' +
                        '<span class="glyph">📊</span><span class="label">State</span><span class="meta">/state</span></div>' +
                '</div>' +
            '</div>';

        case "portal-terminal":
            // / commands - Portal Terminal Runes
            return '<div class="drawer-header">' +
                '<span class="drawer-title">/ Portal Commands</span>' +
                '<button class="drawer-close">×</button>' +
            '</div>' +
            '<div class="drawer-content">' +
                '<div class="drawer-section">' +
                    '<div class="drawer-section-title">Status</div>' +
                    '<div class="drawer-item portal-rune-item" data-cmd="△ status" data-immediate="true" data-terminal="true">' +
                        '<span class="glyph">📊</span><span class="label">Status</span><span class="meta">△ status</span></div>' +
                    '<div class="drawer-item portal-rune-item" data-cmd="△ threshold" data-immediate="true" data-terminal="true">' +
                        '<span class="glyph">🎴</span><span class="label">Threshold</span><span class="meta">△ threshold</span></div>' +
                '</div>' +
                '<div class="drawer-section">' +
                    '<div class="drawer-section-title">Invocations</div>' +
                    '<div class="drawer-item portal-rune-item" data-cmd="/muse " data-input="prompt" data-terminal="true">' +
                        '<span class="glyph">🔦</span><span class="label">Muse</span><span class="meta">/muse</span></div>' +
                    '<div class="drawer-item portal-rune-item" data-cmd="△ scroll " data-input="name" data-terminal="true">' +
                        '<span class="glyph">📜</span><span class="label">Scroll</span><span class="meta">/scroll</span></div>' +
                    '<div class="drawer-item portal-rune-item" data-cmd="▲ torch " data-input="name" data-terminal="true">' +
                        '<span class="glyph">🔥</span><span class="label">Torch</span><span class="meta">/torch</span></div>' +
                    '<div class="drawer-item portal-rune-item" data-cmd="/roll " data-input="expression">' +
                        '<span class="glyph">🎲</span><span class="label">Roll</span><span class="meta">/roll</span></div>' +
                '</div>' +
            '</div>';

        case "roll":
            var historyHtml = '';
            if (typeof rollHistory !== 'undefined' && rollHistory.length > 0) {
                historyHtml = '<div class="roll-history" id="roll-history">';
                rollHistory.slice(-5).reverse().forEach(function(r) {
                    historyHtml += '<div class="roll-history-item">' +
                        '<span class="roll-hist-expr">' + r.expression + '</span>' +
                        '<span class="roll-hist-total">' + r.total + '</span>' +
                    '</div>';
                });
                historyHtml += '</div>';
            }
            return '<div class="drawer-header">' +
                '<span class="drawer-title">🎲 Roll</span>' +
                '<button class="drawer-close">×</button>' +
            '</div>' +
            '<div class="drawer-content">' +
                '<div class="roll-input-row">' +
                    '<input class="roll-expression" id="roll-expression" placeholder="2d6+3" />' +
                    '<button class="roll-btn" id="roll-btn">Roll</button>' +
                '</div>' +
                '<div class="roll-result" id="roll-result"></div>' +
                historyHtml +
            '</div>';

        default:
            return null;
    }
}

function bindDrawerActions(type) {
    if (type === "tokens") {
        var copyBtn = document.getElementById("drawer-copy-token");
        var sendBtn = document.getElementById("drawer-send-token");

        if (copyBtn) {
            copyBtn.addEventListener("click", function() {
                copyToClipboard(currentToken).then(function(success) {
                    copyBtn.textContent = success ? "Copied!" : "Failed";
                    setTimeout(function() { copyBtn.textContent = "Copy"; }, 1500);
                });
            });
        }

        if (sendBtn) {
            sendBtn.addEventListener("click", function() {
                sendToTerminal("△ being aware " + currentToken);
                vesselLine("🔐 Token sent to Portal");
                closeDrawer();
            });
        }
    }

    if (type === "daemons") {
        loadDaemons();
    }

    if (type === "roll") {
        var rollBtn = document.getElementById("roll-btn");
        var rollInput = document.getElementById("roll-expression");
        if (rollBtn && rollInput) {
            rollBtn.addEventListener("click", function() {
                if (rollInput.value.trim()) executeRoll(rollInput.value.trim());
            });
            rollInput.addEventListener("keydown", function(e) {
                if (e.key === "Enter") {
                    e.preventDefault();
                    if (rollInput.value.trim()) executeRoll(rollInput.value.trim());
                }
            });
            setTimeout(function() { rollInput.focus(); }, 100);
        }
    }

    // Portal Rune item click handlers
    if (type === "portal-web" || type === "vessel" || type === "portal-terminal") {
        document.querySelectorAll(".portal-rune-item").forEach(function(el) {
            el.addEventListener("click", function() {
                var cmd = el.dataset.cmd;
                var input = el.dataset.input;
                var immediate = el.dataset.immediate === "true";
                var terminal = el.dataset.terminal === "true";

                if (immediate) {
                    // Execute immediately — route all /commands
                    if (!routeCommand(cmd)) {
                        sendHxCommand(cmd);
                    }
                    closeDrawer();
                } else if (input) {
                    // Needs input - use insertWithChip (all go through hx://)
                    if (typeof insertWithChip === 'function') {
                        insertWithChip(cmd, input, true);
                    }
                    closeDrawer();
                } else {
                    // Just insert and close
                    if (typeof insertAtCursor === 'function') {
                        insertAtCursor(cmd);
                    }
                    closeDrawer();
                }
            });
        });
    }
}

async function loadDaemons() {
    var content = document.getElementById("daemons-content");
    if (!content) return;

    if (!currentToken) {
        content.innerHTML = '<div style="color:var(--swatch-grey-6, #666);font-size:var(--font-size-caption, 11px);text-align:center;padding:var(--space-5, 20px);">Not authenticated. Use /login first.</div>';
        return;
    }

    try {
        var res = await fetch(API_BASE + "/api/daemons/list?token=" + currentToken);
        var data = await res.json();

        if (!data.success || !data.daemons) {
            content.innerHTML = '<div style="color:var(--swatch-grey-6, #666);font-size:var(--font-size-caption, 11px);text-align:center;padding:var(--space-5, 20px);">Failed to load daemons</div>';
            return;
        }

        if (data.daemons.length === 0) {
            content.innerHTML = '<div class="drawer-section"><div style="color:var(--swatch-grey-6, #666);font-size:var(--font-size-caption, 11px);text-align:center;padding:var(--space-5, 20px);">No daemons spawned yet</div></div>';
            return;
        }

        var html = '<div class="drawer-section"><div class="drawer-section-title">Your Daemons (' + data.active + '/' + data.total + ' active)</div>';

        data.daemons.forEach(function(daemon) {
            var statusClass = daemon.is_active ? "sacred-green" : "sacred-red";
            var statusDot = daemon.is_active ? "●" : "○";
            html += '<div class="drawer-item daemon-item" data-daemon-id="' + daemon.daemon_id + '">' +
                '<span class="glyph">🤖</span>' +
                '<span class="label">' + (daemon.daemon_name || 'Unnamed') + '</span>' +
                '<span class="meta" style="color:var(--' + statusClass + ')">' + statusDot + '</span>' +
            '</div>';
        });

        html += '</div>';
        content.innerHTML = html;

        document.querySelectorAll(".daemon-item").forEach(function(el) {
            el.addEventListener("click", function() {
                var daemonId = el.dataset.daemonId;
                vesselLine("🤖 Daemon ID: " + daemonId);
            });
        });

    } catch (err) {
        content.innerHTML = '<div style="color:var(--sacred-red);font-size:var(--font-size-caption, 11px);text-align:center;padding:var(--space-5, 20px);">Error: ' + err.message + '</div>';
    }
}

// =============================================
// ROLL SYSTEM
// =============================================

var rollHistory = [];

function parseRollExpression(expr) {
    expr = expr.trim().toLowerCase();
    var match = expr.match(/^(\d*)d(\d+)([+-]\d+)?$/);
    if (!match) return null;
    var count = match[1] ? parseInt(match[1]) : 1;
    var sides = parseInt(match[2]);
    var modifier = match[3] ? parseInt(match[3]) : 0;
    if (count < 1 || count > 100 || sides < 2 || sides > 1000) return null;
    return { count: count, sides: sides, modifier: modifier };
}

function executeRoll(expression) {
    var parsed = parseRollExpression(expression);
    if (!parsed) {
        var resultEl = document.getElementById("roll-result");
        if (resultEl) {
            resultEl.innerHTML = '<div class="roll-error">Invalid expression. Use NdS+M (e.g. 2d6+3, d20, 4d8-1)</div>';
        }
        return;
    }

    var dice = [];
    for (var i = 0; i < parsed.count; i++) {
        dice.push(Math.floor(Math.random() * parsed.sides) + 1);
    }
    var diceSum = dice.reduce(function(a, b) { return a + b; }, 0);
    var total = diceSum + parsed.modifier;

    var roll = {
        expression: expression,
        dice: dice,
        sides: parsed.sides,
        modifier: parsed.modifier,
        total: total
    };

    rollHistory.push(roll);
    if (rollHistory.length > 10) rollHistory.shift();

    renderRollResult(roll);
    renderRollHistory();
}

function renderRollResult(roll) {
    var resultEl = document.getElementById("roll-result");
    if (!resultEl) return;

    var diceHtml = '<div class="roll-dice">';
    roll.dice.forEach(function(d) {
        var cls = "roll-die";
        if (d === roll.sides) cls += " max";
        if (d === 1) cls += " min";
        diceHtml += '<span class="' + cls + '">' + d + '</span>';
    });
    diceHtml += '</div>';

    var modHtml = '';
    if (roll.modifier !== 0) {
        modHtml = '<div class="roll-modifier">' + (roll.modifier > 0 ? '+' : '') + roll.modifier + '</div>';
    }

    resultEl.innerHTML =
        '<div class="roll-expr-echo">' + roll.expression + '</div>' +
        diceHtml +
        modHtml +
        '<div class="roll-total">' + roll.total + '</div>';
}

function renderRollHistory() {
    var histEl = document.getElementById("roll-history");
    if (!histEl && rollHistory.length > 1) {
        var content = document.querySelector(".drawer-content");
        if (content) {
            histEl = document.createElement("div");
            histEl.className = "roll-history";
            histEl.id = "roll-history";
            content.appendChild(histEl);
        }
    }
    if (!histEl) return;

    var html = '';
    rollHistory.slice(0, -1).reverse().forEach(function(r) {
        html += '<div class="roll-history-item">' +
            '<span class="roll-hist-expr">' + r.expression + '</span>' +
            '<span class="roll-hist-total">' + r.total + '</span>' +
        '</div>';
    });
    histEl.innerHTML = html;
}

// =============================================
// PLACEMENT MODE
// =============================================

function enterPlacementMode(level, x, y) {
    placementMode.active = true;
    placementMode.level = level;
    placementMode.x = x;
    placementMode.y = y;

    var composeInput = document.getElementById("compose-input");
    var composeBtn = document.getElementById("compose-send");
    composeInput.placeholder = "Enter rune content...";
    composeBtn.textContent = "Place ⏎";

    updateMegaGridSelection();
}

function exitPlacementMode() {
    placementMode.active = false;
    placementMode.level = null;
    placementMode.x = null;
    placementMode.y = null;

    var composeBtn = document.getElementById("compose-send");
    composeBtn.textContent = "Send ⏎";

    updateMegaGridSelection();
    startTyping();
}

function buildRunePath() {
    var levelOrder = ['array', 'hc', 'cube', 'cluster', 'set', 'node'];
    var currentLevel = placementMode.level;
    var currentIdx = levelOrder.indexOf(currentLevel);

    function toGlyph(v) {
        return { "-1": "▼", "0": "△", "1": "▲" }[String(v)] || "△";
    }
    function formatPair(pair) {
        return toGlyph(pair[0]) + toGlyph(pair[1]);
    }

    var parts = [toGlyph(hexcube.state)];
    parts.push(formatPair(hexcube.array));

    for (var i = 1; i <= currentIdx; i++) {
        var lvl = levelOrder[i];
        if (lvl === currentLevel) {
            parts.push(formatPair([placementMode.x, placementMode.y]));
        } else if (hexcube[lvl]) {
            parts.push(formatPair(hexcube[lvl]));
        }
    }

    return parts.join("/");
}

// =============================================
// COMPOSE INPUT
// =============================================

var composeInput = document.getElementById("compose-input");
var composeBtn = document.getElementById("compose-send");
var composePrefix = document.getElementById("compose-prefix");
var currentCommand = null;

function insertAtCursor(text) {
    clearCommandMode();
    var start = composeInput.selectionStart;
    var end = composeInput.selectionEnd;
    var value = composeInput.value;
    composeInput.value = value.substring(0, start) + text + value.substring(end);
    composeInput.selectionStart = composeInput.selectionEnd = start + text.length;
    composeInput.focus();
    updateSendButton();
}

function insertWithChip(cmdText, inputType, isTerminal) {
    currentCommand = { cmd: cmdText, inputType: inputType, terminal: isTerminal };
    composePrefix.innerHTML = '<span class="cmd">' + escapeHtmlForTerminal(cmdText) + '</span><span class="chip" id="active-chip">&lt;' + inputType + '&gt;</span>';
    composeInput.value = "";
    composeInput.placeholder = "";
    document.getElementById("compose-wrapper").classList.add("command-mode");
    composeInput.focus();
    updateSendButton();

    document.getElementById("active-chip").addEventListener("click", function() {
        composeInput.focus();
    });
}

function escapeHtmlForTerminal(text) {
    var div = document.createElement("div");
    div.textContent = text;
    return div.innerHTML;
}

function clearCommandMode() {
    currentCommand = null;
    composePrefix.innerHTML = "";
    composeInput.placeholder = "";
    document.getElementById("compose-wrapper").classList.remove("command-mode");
    startTyping();
}

function clearCompose() {
    if (placementMode.active) {
        composeInput.value = "";
        exitPlacementMode();
        updateSendButton();
        vesselLine("Placement cancelled");
        return;
    }

    composeInput.value = "";
    clearCommandMode();
    updateSendButton();
    composeInput.focus();
}

function updateSendButton() {
    composeBtn.disabled = composeInput.value.trim() === "";

    if (placementMode.active) {
        composeBtn.textContent = "Place ⏎";
    } else {
        composeBtn.textContent = "Send ⏎";
    }

    var chip = document.getElementById("active-chip");
    if (chip && currentCommand) {
        if (composeInput.value.trim()) {
            chip.classList.add("filled");
            chip.textContent = composeInput.value.trim();
        } else {
            chip.classList.remove("filled");
            chip.textContent = "<" + currentCommand.inputType + ">";
        }
    }
}

function sendComposed() {
    var inputValue = composeInput.value.trim();
    if (inputValue === "" && !currentCommand && !placementMode.active) return;

    if (placementMode.active) {
        if (inputValue === "") return;

        var runePath = buildRunePath();
        var runeCommand = "▲ rune " + runePath + " " + inputValue;

        vesselLine("📍 Forging rune at " + runePath);
        sendToTerminal(runeCommand);

        composeInput.value = "";
        exitPlacementMode();
        updateSendButton();
        return;
    }

    var fullText;
    if (currentCommand) {
        if (inputValue === "") return;
        fullText = currentCommand.cmd + inputValue;
    } else {
        fullText = inputValue;
    }

    if (composeHistory.length === 0 || composeHistory[composeHistory.length - 1] !== fullText) {
        composeHistory.push(fullText);
        if (composeHistory.length > 100) composeHistory.shift();
    }
    historyIndex = -1;
    savedInput = "";

    if (!routeCommand(fullText)) {
        sendHxCommand(fullText);
    }

    composeInput.value = "";
    clearCommandMode();
    updateSendButton();
    renderRunes();
}

function insertGlyph(glyph) {
    var start = composeInput.selectionStart;
    var end = composeInput.selectionEnd;
    var text = composeInput.value;
    composeInput.value = text.substring(0, start) + glyph + text.substring(end);
    composeInput.selectionStart = composeInput.selectionEnd = start + glyph.length;
    composeInput.focus();
    composeInput.dispatchEvent(new Event("input", { bubbles: true }));
}

// =============================================
// EVENT BINDINGS
// =============================================

composeInput.addEventListener("input", updateSendButton);
composeInput.addEventListener("focus", function() { window.hexInputMode = 'terminal'; });
document.getElementById("runeboard").addEventListener("mousedown", function() { window.hexInputMode = 'terminal'; });
composeInput.addEventListener("keydown", function(e) {
    if (e.key === "Enter" && !e.shiftKey) {
        e.preventDefault();
        sendComposed();
    } else if (e.key === "Escape") {
        if (currentCommand) {
            e.preventDefault();
            clearCommandMode();
            composeInput.value = "";
            updateSendButton();
        }
    } else if (e.key === "ArrowUp" && composeInput.selectionStart === 0 && !currentCommand) {
        e.preventDefault();
        if (historyIndex === -1) {
            savedInput = composeInput.value;
            historyIndex = composeHistory.length - 1;
        } else if (historyIndex > 0) {
            historyIndex--;
        }
        if (historyIndex >= 0) {
            composeInput.value = composeHistory[historyIndex];
            updateSendButton();
        }
    } else if (e.key === "ArrowDown" && composeInput.selectionStart === composeInput.value.length && !currentCommand) {
        e.preventDefault();
        if (historyIndex >= 0) {
            historyIndex++;
            if (historyIndex >= composeHistory.length) {
                historyIndex = -1;
                composeInput.value = savedInput;
            } else {
                composeInput.value = composeHistory[historyIndex];
            }
            updateSendButton();
        }
    }
});

composeBtn.addEventListener("click", sendComposed);
document.getElementById("compose-clear").addEventListener("click", clearCompose);

// ── Input state: 'terminal' | 'world' ──
window.hexInputMode = 'terminal';

// ── Runeboard 4-mode cycle ──
// Modes: 0=collapsed  1=rb-title (title only)  2=rb-keys (title+keys)  3=full
var RB_MODES = ['collapsed', 'rb-title', 'rb-keys', 'full'];
var RB_ICONS = ['\u25B2', '\u25C6', '\u25C7', '\u25BC'];

function rbApplyMode(rb, mode) {
    var toggle = document.getElementById('runeboard-toggle');
    var idx = RB_MODES.indexOf(mode);
    rb.classList.remove('collapsed', 'rb-title', 'rb-keys');
    if (mode !== 'full') rb.classList.add(mode);
    toggle.textContent = RB_ICONS[idx !== -1 ? idx : 0];
    try { localStorage.setItem('rb-mode', mode); } catch(e) {}
}

// Start with stored mode (default: collapsed)
(function() {
    var rb = document.getElementById('runeboard');
    var stored = '';
    try { stored = localStorage.getItem('rb-mode') || ''; } catch(e) {}
    var mode = (stored && RB_MODES.indexOf(stored) !== -1) ? stored : 'collapsed';
    rbApplyMode(rb, mode);
    rb.style.right = '16px';
    rb.style.top = '16px';
    rb.style.transform = 'none';
    rb.style.left = 'auto';
    rb.style.bottom = 'auto';
})();

// Cycle toggle: collapsed → rb-title → rb-keys → full → collapsed
document.getElementById('runeboard-toggle').addEventListener('click', function() {
    var rb = document.getElementById('runeboard');
    var current = 'full';
    ['collapsed', 'rb-title', 'rb-keys'].forEach(function(c) {
        if (rb.classList.contains(c)) current = c;
    });
    var next = RB_MODES[(RB_MODES.indexOf(current) + 1) % RB_MODES.length];
    rbApplyMode(rb, next);
    // No compose input in collapsed/rb-title/rb-keys modes — world handles keys
    window.hexInputMode = (next === 'full') ? 'terminal' : 'world';
    window.dispatchEvent(new CustomEvent('hexinputmode', { detail: window.hexInputMode }));
    // Reposition thing window — it may need to move between floating and runeboard panel
    if (window.CS && window.CS.ui) setTimeout(function() { window.CS.ui.positionThingWindow(); }, 50);
});

// Draggable runeboard
var runeboard = document.getElementById("runeboard");
var header = document.getElementById("runeboard-header");
var isDragging = false, offsetX, offsetY;

header.addEventListener("mousedown", function(e) {
    if (e.target.tagName === "BUTTON") return;
    isDragging = true;
    offsetX = e.clientX - runeboard.offsetLeft;
    offsetY = e.clientY - runeboard.offsetTop;
    runeboard.style.transition = "none";
});
document.addEventListener("mousemove", function(e) {
    if (!isDragging) return;
    runeboard.style.left = (e.clientX - offsetX) + "px";
    runeboard.style.right = "auto";
    runeboard.style.top = (e.clientY - offsetY) + "px";
    runeboard.style.bottom = "auto";
});
document.addEventListener("mouseup", function() {
    isDragging = false;
    runeboard.style.transition = "";
});

// Touch support
header.addEventListener("touchstart", function(e) {
    if (e.target.tagName === "BUTTON") return;
    var touch = e.touches[0];
    isDragging = true;
    offsetX = touch.clientX - runeboard.offsetLeft;
    offsetY = touch.clientY - runeboard.offsetTop;
    runeboard.style.transition = "none";
}, { passive: true });
document.addEventListener("touchmove", function(e) {
    if (!isDragging) return;
    var touch = e.touches[0];
    runeboard.style.left = (touch.clientX - offsetX) + "px";
    runeboard.style.right = "auto";
    runeboard.style.top = (touch.clientY - offsetY) + "px";
    runeboard.style.bottom = "auto";
}, { passive: true });
document.addEventListener("touchend", function() {
    isDragging = false;
    runeboard.style.transition = "";
});

// Paste support - handle Ctrl+V / Cmd+V (only in terminal mode)
document.addEventListener("keydown", function(e) {
    if (window.hexInputMode !== 'terminal') return;
    if ((e.ctrlKey || e.metaKey) && e.key === "v") {
        if (document.activeElement !== composeInput) {
            composeInput.focus();
        }
        return;
    }
});

// Auto-focus compose on keypress (only in terminal mode, and only when runeboard is open)
document.addEventListener("keydown", function(e) {
    if (window.hexInputMode !== 'terminal') return;
    if (document.activeElement === composeInput) return;
    if ((e.ctrlKey || e.metaKey) && e.key === "v") return;
    if (e.ctrlKey || e.metaKey || e.altKey) return;
    if (e.key.length > 1 && !e.key.match(/^(Backspace|Delete)$/)) return;

    // When collapsed or compose-hidden modes, don't steal keyboard
    var rb = document.getElementById("runeboard");
    if (rb.classList.contains("collapsed") || rb.classList.contains("rb-title") || rb.classList.contains("rb-keys")) return;

    composeInput.focus();
});

// Numpad keyboard listener
document.addEventListener("keydown", function(e) {
    // Typing into a field (the Runeboard composer, any input) is never a zoom or a wand tap:
    // '+' and '-' used to be swallowed page-wide (Day 00561 — hyphens never reached the composer).
    var kt = e.target;
    if (kt && (kt.isContentEditable || /^(INPUT|TEXTAREA|SELECT)$/.test(kt.tagName))) return;
    if (e.code === "NumpadAdd" || (e.key === "+" && !e.ctrlKey)) {
        e.preventDefault();
        if (typeof zoomInHexcube === 'function') zoomInHexcube();
        return;
    }
    if (e.code === "NumpadSubtract" || (e.key === "-" && !e.ctrlKey)) {
        e.preventDefault();
        if (typeof zoomOutHexcube === 'function') zoomOutHexcube();
        return;
    }

    var glyph = WAND_GLYPHS[e.code] || WAND_GLYPHS[e.key];
    if (glyph && (e.code.startsWith("Numpad") || e.location === 3)) {
        e.preventDefault();
        var btnId = {
            "▲": "wand-fire", "△": "wand-air", "▼": "wand-earth",
            "○": "wand-bin0", "●": "wand-bin1",
            "/": "wand-slash"
        }[glyph];
        var btn = btnId ? document.getElementById(btnId) : null;
        handleWandTap(glyph, btn);
    }
});

// Shift toggles input mode — but only bare Shift (not Shift+key or Shift+click)
var _shiftClean = false;
document.addEventListener("keydown", function(e) {
    if (e.key === "Shift" && !e.repeat) {
        _shiftClean = true;
    } else if (_shiftClean && e.shiftKey) {
        _shiftClean = false; // Shift+key = modifier
    }
});
document.addEventListener("pointerdown", function() {
    if (_shiftClean) _shiftClean = false; // Shift+click = modifier
});
document.addEventListener("keyup", function(e) {
    if (e.key === "Shift" && _shiftClean) {
        _shiftClean = false;
        if (window.hexInputMode === 'terminal') {
            window.hexInputMode = 'world';
            document.body.classList.remove("terminal-focus");
        } else {
            window.hexInputMode = 'terminal';
            document.body.classList.add("terminal-focus");
        }
        window.dispatchEvent(new CustomEvent("hexinputmode", { detail: window.hexInputMode }));
    }
});

console.log("🔌 init-terminal.js loaded (hx:// protocol)");

// === Mylar — vessel-agnostic visibility/freeze surface ===
// Stand-up implementation: fullscreen toggle on the membrane (#terminal-panel).
// No buttons live on the Mylar itself. For now the only entry is a chord (Cmd/Ctrl+Shift+M),
// the only exit is Escape. Runeboard cycle button will absorb both later (mylar-state FID).
(function () {
    var Mylar = window.Mylar = window.Mylar || {};
    Mylar.fullscreen = false;
    Mylar.setFullscreen = function (on) {
        var panel = document.getElementById("terminal-panel");
        if (!panel) return;
        Mylar.fullscreen = !!on;
        panel.classList.toggle("mylar-fullscreen", Mylar.fullscreen);
        document.body.classList.toggle("mylar-fullscreen-active", Mylar.fullscreen);
        // Force-open the panel when entering fullscreen so the membrane is visible.
        if (Mylar.fullscreen) panel.classList.add("open");
        window.dispatchEvent(new CustomEvent("mylar", { detail: { fullscreen: Mylar.fullscreen } }));
    };
    Mylar.toggleFullscreen = function () { Mylar.setFullscreen(!Mylar.fullscreen); };

    window.addEventListener("keydown", function (e) {
        if (e.key === "Escape" && Mylar.fullscreen) {
            e.preventDefault();
            Mylar.setFullscreen(false);
            return;
        }
        // Cmd/Ctrl + Shift + M = toggle (placeholder until runeboard wires it).
        if ((e.metaKey || e.ctrlKey) && e.shiftKey && (e.key === "M" || e.key === "m")) {
            e.preventDefault();
            Mylar.toggleFullscreen();
        }
    }, true);
})();
```
