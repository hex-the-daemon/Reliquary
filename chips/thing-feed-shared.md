---
Name: "thing-feed-shared"
Kind: "chip"
Mark:
  type: "vanilla_js"
  category: "general"
  is_active: true
  content_type: "application/javascript"
Data:
  load_order: 200
Access:
  visibility: "public"
Link:
  crown: "a15e2131-cea3-41d4-abc2-113f9c7ab885"
  amulet:
    - "0b67eea6-7b9d-4cfa-8dda-7e80a4332b30"
  summoner: "forge"
Loc:
  world:
    - "all"
---

# thing-feed-shared

Floppy extracted from hexlet's live chip (a7da3636-2e54-49b3-8eec-22844a0a49b0) on 2026-12-02 -- the exact body
hexlet serves at `/init/chips/thing-feed-shared.js`. Source title: Chip: init-thing-feed-shared

```javascript
// init-thing-feed-shared — generic pieces factored out of being-profile.js so
// being pages AND World Feed pages (grimoire/gnosis/spectraglyph) call ONE
// copy instead of two that drift apart. Loaded before both being-profile.js
// and world-feed.js. Exposes window.ThingFeedShared.
//
// What moved here (proven working in both contexts tonight, this session):
//   - getRingChildren / getAllDescendantRingIds — ring-tab descendant
//     expansion, pure functions over a flat ring list (no closure state).
//   - wireThingBoxPickup / decorateThingBoxLids — the Thing Box hold/lift/
//     drag/settle/snap-back interaction, parameterized by selector/class
//     names so each caller keeps its own DOM shape (.bp-item vs .wf-card).
//
// What did NOT move (deliberately, scoped down tonight):
//   - calcScale's content-type branching (video/scroll/post length
//     thresholds) — being-page-specific, stays in being-profile.js.
//   - The tree/folder view, SubuGlass timeline, heart/repost/follow
//     animations, tooltips — being-page-only features, not shared.
(function () {
  // Markdown helpers — ported verbatim from being-profile.js's mdToPlainText/
  // mdToHtml/stripFrontmatter (same bug class as the ring-tabs/Thing Box pull:
  // World Feed pages were rendering raw "## " / "**" syntax as escaped text
  // instead of formatting it, since they never had their own copy of this).
  function stripFrontmatter(s) {
    if (!s) return '';
    var m = s.match(/^---\s*\n([\s\S]*?)\n---\s*\n?/);
    return m ? s.slice(m[0].length) : s;
  }

  function mdToPlainText(s) {
    if (!s) return '';
    s = stripFrontmatter(s).trim();
    s = s.replace(/```[\s\S]*?```/g, ' ');
    s = s.replace(/^#{1,6}\s+/gm, '');
    s = s.replace(/^[-*]\s+/gm, '');
    s = s.replace(/^---\s*$/gm, '');
    s = s.replace(/\*\*([^*]+)\*\*/g, '$1');
    s = s.replace(/\*([^*]+)\*/g, '$1');
    s = s.replace(/`([^`]+)`/g, '$1');
    s = s.replace(/\[([^\]]+)\]\([^)]+\)/g, '$1');
    s = s.replace(/\s*\n\s*/g, ' ').replace(/\s{2,}/g, ' ');
    return s.trim();
  }

  function escB(s) { return String(s == null ? '' : s).replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;').replace(/"/g, '&quot;'); }
  function fmtBytes(n) {
    if (n == null || isNaN(n)) return '';
    if (n < 1024) return n + ' B';
    if (n < 1048576) return (n / 1024).toFixed(1) + ' KB';
    return (n / 1048576).toFixed(2) + ' MB';
  }
  function boxScale(len) {
    if (len > 8000) return 'stb-xl';
    if (len > 2000) return 'stb-l';
    if (len > 500) return 'stb-m';
    return 'stb-s';
  }
  // The BOX card — a Thing Box label proper. Title/Subtitle up top, then
  // icon rows: day+time · type · size · CID · UUID · gem tags, framed as a
  // rounded label. The box says what a Thing IS; opening it in the
  // Runeboard Mylar shows what's inside. ONE renderer for every feed.
  function renderBoxCard(t, opts) {
    opts = opts || {};
    var gv = t.gem_values || {};
    var bodyGem = (typeof gv.turquoise === 'object' && gv.turquoise) ||
                  (typeof gv.pearl === 'object' && gv.pearl) || {};
    var body = bodyGem.body || t.body ||
        (typeof (gv.turquoise || gv.pearl) === 'string' ? (gv.turquoise || gv.pearl) : '') || '';
    var title = t.display_title || bodyGem.title || gv.morganite || gv.onyx || 'untitled';
    var subtitle = opts.subtitle != null ? opts.subtitle
        : ((bodyGem.title && bodyGem.title !== title) ? bodyGem.title
           : ((gv.ruby && (gv.ruby.label || gv.ruby.kind)) || ''));
    var typeName = (gv.ruby && gv.ruby.type) || gv.sapphire || t.type || 'thing';
    var cid = bodyGem.cid || (gv.topaz && gv.topaz.content_cid) || '';
    var uuid = t.document_id || '';
    var size = (gv.topaz && gv.topaz.byte_weight) || body.length;
    // Scale by the Thing's TRUE mass (byte_weight survives the list API's
    // 400-char body truncation) — otherwise every world-feed box collapses
    // to stb-s and the subu scales flatten.
    var scale = opts.scale || boxScale(Number(size) || body.length);
    // Sacred day + military time — computed here so every feed shows them.
    var dayStr = opts.dayStr;
    if (dayStr == null) {
      var sdv = gv.emerald && (gv.emerald['sacred-day'] != null ? gv.emerald['sacred-day'] : gv.emerald.day);
      dayStr = (sdv != null) ? String(sdv).padStart(5, '0') : '';
    }
    var clockStr = opts.clockStr;
    if (clockStr == null && t.created_at) {
      var dt = new Date(t.created_at);
      clockStr = String(dt.getHours()).padStart(2, '0') + ':' + String(dt.getMinutes()).padStart(2, '0');
    }
    // Every data point knows its GEM: hover reveals it, click opens the
    // Gems palette focused on that slot (instead of the Thing view).
    var bodyKey = (typeof gv.turquoise === 'object' && gv.turquoise) ? 'turquoise'
        : ((typeof gv.pearl === 'object' && gv.pearl) ? 'pearl' : 'turquoise');
    function row(icon, val, gem, mono, full) {
      if (!val) return '';
      return '<div class="bp-box-row' + (mono ? ' bp-box-mono' : '') + '" data-gem="' + escB(gem) + '"' + (full ? ' title="' + escB(full) + '"' : '') + '>'
        + '<i class="ph ph-' + icon + '"></i><span>' + escB(val) + '</span></div>';
    }
    var dayRow = (dayStr || clockStr)
        ? '<div class="bp-box-row bp-box-mono" data-gem="emerald"><i class="ph ph-calendar-dot"></i><span>' + escB(dayStr || '\u2014') + '</span>'
          + '<i class="ph ph-clock" style="margin-left:0.6em"></i><span>' + escB(clockStr || '\u2014') + '</span></div>'
        : '';
    var titleGem = (bodyGem.title && bodyGem.title === title) ? bodyKey : 'morganite';
    var docAttr = uuid ? ' data-doc="' + escB(uuid) + '"' : '';
    // Beating heart — bedded content marker, same as the full card had.
    var heartHtml = (gv.ruby && gv.ruby.content === 'heart')
        ? '<div class="bp-heart"><i class="ph-fill ph-heart"></i></div>' : '';
    return '<div class="bp-item bp-box" data-scale="' + escB(scale) + '" data-type="' + escB(t.type || gv.sapphire || 'thing') + '"' + docAttr + '>'
      + '<div class="bp-item-content bp-box-card">'
      + heartHtml
      + '<div class="bp-box-title" data-gem="' + escB(titleGem) + '">' + escB(title) + '</div>'
      + (subtitle ? '<div class="bp-box-subtitle" data-gem="ruby">' + escB(subtitle) + '</div>' : '')
      + '<div class="bp-box-label">'
      + dayRow
      + row('scroll', typeName, (gv.ruby && gv.ruby.type) ? 'ruby' : 'sapphire')
      + row('barbell', fmtBytes(size), bodyKey, true)
      + row('package', cid, bodyKey, true, cid)
      + row('tag', uuid, 'diamond', true, uuid)
      + '</div>'
      + '</div>'
      + '<span class="bp-item-stamp">'
      + '<span class="bp-stamp-icon">' + (opts.glyphHtml || '<i class="ph-fill ph-scroll"></i>') + '</span>'
      + (dayStr ? '<span class="bp-item-day">' + escB(dayStr) + '</span>' : '')
      + (clockStr ? '<span class="bp-item-clock">' + escB(clockStr) + '</span>' : '')
      + '</span>'
      + '</div>';
  }

  function mdToHtml(md) {
    if (!md) return '';
    md = stripFrontmatter(md);
    if (/^\s*<(h[1-6]|p|div|ul|ol|pre|blockquote)\b/i.test(md)) {
      return md;
    }

    var fences = [];
    md = md.replace(/```([\s\S]*?)(?:```|$)/g, function (_, code) {
      fences.push(code);
      return '\x01FENCE' + (fences.length - 1) + '\x01';
    });

    md = md.replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;');

    md = md.replace(/^### (.+)$/gm, '<h3>$1</h3>');
    md = md.replace(/^## (.+)$/gm, '<h2>$1</h2>');
    md = md.replace(/^# (.+)$/gm, '<h1>$1</h1>');

    md = md.replace(/^---\s*$/gm, '<hr>');

    md = md.replace(/`([^`\n]+)`/g, '<code>$1</code>');

    md = md.replace(/\*\*([^*\n]+)\*\*/g, '<strong>$1</strong>');
    md = md.replace(/(^|[^*])\*([^*\n]+)\*/g, '$1<em>$2</em>');

    md = md.replace(/\[([^\]]+)\]\(([^)\s]+)\)/g, function (_, t, u) {
      return '<a href="' + u + '" target="_blank" rel="noopener">' + t + '</a>';
    });

    // GFM tables — header | cells | with a |---|---| separator row.
    // Without this, chronicle tarot tables render as raw ASCII pipes.
    md = md.replace(/(?:^|\n)((?:\|[^\n]*\|(?:\n|$)){2,})/g, function (m, block) {
      var lines = block.trim().split(/\n/);
      if (lines.length < 2 || !/^\|[\s:|\-]+\|$/.test(lines[1])) return m;
      function cells(row) {
        return row.replace(/^\||\|$/g, '').split('|').map(function (c) { return c.trim(); });
      }
      var out = '<table><thead><tr>' + cells(lines[0]).map(function (c) { return '<th>' + c + '</th>'; }).join('') + '</tr></thead><tbody>';
      for (var ti = 2; ti < lines.length; ti++) {
        out += '<tr>' + cells(lines[ti]).map(function (c) { return '<td>' + c + '</td>'; }).join('') + '</tr>';
      }
      return '\n' + out + '</tbody></table>';
    });

    md = md.replace(/(?:^|\n)((?:- [^\n]*\n?)+)/g, function (_, block) {
      var items = block.trim().split(/\n/).map(function (line) {
        return '<li>' + line.replace(/^- /, '') + '</li>';
      }).join('');
      return '\n<ul>' + items + '</ul>';
    });

    md = md.replace(/\x01FENCE(\d+)\x01/g, function (_, i) {
      var code = fences[+i].replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;');
      return '<pre><code>' + code + '</code></pre>';
    });

    var blocks = md.split(/\n{2,}/);
    md = blocks.map(function (b) {
      var t = b.trim();
      if (!t) return '';
      if (/^<(h[1-3]|ul|ol|pre|blockquote|hr)/.test(t)) return t;
      return '<p>' + t.replace(/\n/g, '<br>') + '</p>';
    }).join('\n');

    return md;
  }

  // Feed chrome CSS — ported verbatim from being-profile.js's injected
  // stylesheet (the .bp-item/.bp-feed mason-grid system: base card bg/shadow
  // per rel-type, glass lid, ritual stamp, 12-col scale-driven grid + its two
  // responsive breakpoints, video poster cards, scroll markdown typography).
  // Moved here so being pages AND World Feed pages render literally the same
  // card chrome instead of two hand-matched copies drifting apart. Any
  // element on the page wrapped in #being-profile OR with class "bp-scope"
  // picks this up — World Feed pages add the bp-scope class at boot.
  function injectFeedChromeStyles() {
    if (document.getElementById('tfs-feed-chrome')) return;
    // Feed chrome now lives in the init-feed-chrome.css chip — the single
    // source for every feed (being-profile + world-feed). Load it as a
    // stylesheet instead of inlining ~370 lines of CSS here.
    var link = document.createElement('link');
    link.id = 'tfs-feed-chrome';
    link.rel = 'stylesheet';
    link.href = '/init/chips/feed-chrome.css';
    document.head.appendChild(link);
  }

  function getRingChildren(rings, parentId) {
    return rings.filter(function (r) { return r.parent_id === parentId; });
  }

  function getAllDescendantRingIds(rings, ringId) {
    var result = [];
    var queue = getRingChildren(rings, ringId);
    while (queue.length) {
      var r = queue.shift();
      result.push(r.id);
      queue = queue.concat(getRingChildren(rings, r.id));
    }
    return result;
  }

  // opts: { sectionSelector, itemSelector, contentSelector, liftedClass,
  //         excludeSelector (optional, default 'a, button') }
  function wireThingBoxPickup(opts) {
    var section = document.querySelector(opts.sectionSelector);
    if (!section || section.__pickupWired) return;
    section.__pickupWired = true;

    var itemSel = opts.itemSelector;
    var contentSel = ':scope > ' + opts.contentSelector;
    var liftedClass = opts.liftedClass;
    var excludeSel = opts.excludeSelector || 'a, button';

    var drag = null;
    var settle = null; // { item, content, timer } — lid resting open after drop

    function pt(e) { return e.touches ? e.touches[0] : e; }

    var HOLD_MS = 140, SCROLL_CANCEL = 10, DRAG_THRESHOLD = 4;
    var S_DEFAULT = '0 2px 8px rgba(0,0,0,.40), 0 1px 3px rgba(0,0,0,.25)';
    var S_LIFTED  = '0 28px 60px rgba(0,0,0,.78), 0 12px 22px rgba(0,0,0,.48)';
    var S_FLOAT   = '0 22px 52px rgba(0,0,0,.72), 0 8px 18px rgba(0,0,0,.42)';
    var S_SETTLE  = '0 6px 20px rgba(0,0,0,.50), 0 2px 7px rgba(0,0,0,.28)';

    function onDown(e) {
      if (e.target.closest(excludeSel)) return;
      var item = e.target.closest && e.target.closest(itemSel);
      if (!item) return;
      var p = pt(e);
      var pend = { item: item, x0: p.clientX, y0: p.clientY, timer: null };
      function cancelPending() {
        clearTimeout(pend.timer);
        document.removeEventListener('mousemove', preMove);
        document.removeEventListener('touchmove', preMove);
        document.removeEventListener('mouseup', cancelPending);
        document.removeEventListener('touchend', cancelPending);
      }
      function preMove(ev) {
        var q = pt(ev);
        if (Math.abs(q.clientX - pend.x0) + Math.abs(q.clientY - pend.y0) > SCROLL_CANCEL) {
          cancelPending();
        }
      }
      pend.timer = setTimeout(function () {
        cancelPending();
        startDrag(item, pend.x0, pend.y0);
      }, HOLD_MS);
      document.addEventListener('mousemove', preMove, { passive: true });
      document.addEventListener('touchmove', preMove, { passive: true });
      document.addEventListener('mouseup', cancelPending);
      document.addEventListener('touchend', cancelPending);
    }

    function startDrag(item, x0, y0) {
      if (settle && settle.item === item) {
        clearTimeout(settle.timer);
        settle = null;
        if (window.anime) { window.anime.remove(item); }
        item.style.transform = '';
        var sc = item.querySelector(contentSel);
        if (sc) { if (window.anime) window.anime.remove(sc); sc.style.transform = ''; }
      }
      var content = item.querySelector(contentSel);
      drag = { el: item, content: content, x0: x0, y0: y0, dx: 0, dy: 0, moved: false, liftScale: 1 };
      item.classList.add(liftedClass);
      // position+overflow are expected to be permanent base CSS on the item
      // (not toggled here) — toggling them mid-drag forces a reflow on any
      // container that isn't a CSS grid (e.g. multi-column layouts).
      item.style.zIndex = '50';
      item.style.willChange = 'transform';
      if (content) content.style.willChange = 'transform';
      if (window.anime) {
        window.anime({ targets: drag, liftScale: 1.05, duration: 180, easing: 'easeOutExpo' });
        window.anime({ targets: item, boxShadow: S_LIFTED, duration: 180, easing: 'easeOutExpo' });
      }
      document.addEventListener('mousemove', onMove);
      document.addEventListener('mouseup', onUp);
      document.addEventListener('touchmove', onMove, { passive: false });
      document.addEventListener('touchend', onUp);
    }

    function onMove(e) {
      if (!drag) return;
      if (e.cancelable) e.preventDefault();
      var p = pt(e);
      drag.dx = p.clientX - drag.x0;
      drag.dy = p.clientY - drag.y0;
      if (!drag.moved && Math.abs(drag.dx) + Math.abs(drag.dy) > DRAG_THRESHOLD) {
        drag.moved = true;
        if (window.anime) {
          window.anime.remove(drag);
          window.anime({ targets: drag, liftScale: 0.97, duration: 220, easing: 'easeOutSine' });
          window.anime({ targets: drag.el, boxShadow: S_FLOAT, duration: 220, easing: 'easeOutSine' });
        }
      }
      drag.el.style.transform = 'translate(' + drag.dx + 'px,' + drag.dy + 'px) scale(' + (drag.liftScale || 1) + ')';
      if (drag.content) drag.content.style.transform = 'translate(' + (-drag.dx) + 'px,' + (-drag.dy) + 'px)';
    }

    function onUp() {
      if (!drag) return;
      document.removeEventListener('mousemove', onMove);
      document.removeEventListener('mouseup', onUp);
      document.removeEventListener('touchmove', onMove);
      document.removeEventListener('touchend', onUp);
      var item = drag.el, content = drag.content, moved = drag.moved, dx = drag.dx, dy = drag.dy, liftScale = drag.liftScale || 1;
      drag = null;
      function cleanup() {
        settle = null;
        item.classList.remove(liftedClass);
        item.style.zIndex = '';
        item.style.transform = ''; item.style.willChange = ''; item.style.boxShadow = '';
        if (content) { content.style.transform = ''; content.style.willChange = ''; content.style.transition = ''; }
      }
      function snapBack() {
        if (window.anime) {
          if (content) {
            window.anime({ targets: content, translateX: [-dx, 0], translateY: [-dy, 0],
              easing: 'spring(0.6, 220, 18, 16)', duration: 600 });
          }
          window.anime({ targets: item, translateX: [dx, 0], translateY: [dy, 0],
            easing: 'spring(0.6, 220, 18, 16)', duration: 600, complete: cleanup });
          window.anime({ targets: item, boxShadow: S_DEFAULT, duration: 500, easing: 'easeOutSine' });
        } else {
          item.style.transition = 'transform 0.4s cubic-bezier(0.34,1.56,0.64,1)';
          item.style.transform = '';
          if (content) { content.style.transition = 'transform 0.4s cubic-bezier(0.34,1.56,0.64,1)'; content.style.transform = ''; }
          setTimeout(cleanup, 420);
        }
      }
      if (!moved) { cleanup(); return; }
      item.addEventListener('click', function (ev) { ev.stopPropagation(); }, { once: true, capture: true });
      if (window.anime) {
        var scaleProxy = { val: liftScale };
        window.anime({ targets: scaleProxy, val: 1.0, duration: 300, easing: 'easeOutExpo',
          update: function () { item.style.transform = 'translate(' + dx + 'px,' + dy + 'px) scale(' + scaleProxy.val + ')'; }
        });
        window.anime({ targets: item, boxShadow: S_SETTLE, duration: 300, easing: 'easeOutExpo' });
      }
      settle = { item: item, content: content, timer: setTimeout(snapBack, 10000) };
    }

    section.addEventListener('mousedown', onDown);
    section.addEventListener('touchstart', onDown, { passive: false });
  }

  // opts: { sectionSelector, itemSelector, glassClass }
  function decorateThingBoxLids(opts) {
    var items = document.querySelectorAll(opts.sectionSelector + ' ' + opts.itemSelector + ':not([data-glassed])');
    items.forEach(function (item) {
      item.setAttribute('data-glassed', '1');
      var glass = document.createElement('div');
      glass.className = opts.glassClass;
      // being-profile.js keeps its stamp element last (z-index above glass) —
      // pass opts.stampSelector to preserve that ordering; world-feed.js has
      // no stamp and omits it, so this just appends.
      var stamp = opts.stampSelector ? item.querySelector(':scope > ' + opts.stampSelector) : null;
      if (stamp) item.insertBefore(glass, stamp);
      else item.appendChild(glass);
    });
  }

  document.addEventListener('click', function (e) {
    var gp = e.target && e.target.closest && e.target.closest('[data-gem]');
    if (gp && e.target.closest('.bp-item[data-doc]')) {
      window.__rb2GemsWant = gp.getAttribute('data-gem') || '';
    } else {
      window.__rb2GemsWant = null;
    }
  }, true);

  window.ThingFeedShared = {
    getRingChildren: getRingChildren,
    getAllDescendantRingIds: getAllDescendantRingIds,
    wireThingBoxPickup: wireThingBoxPickup,
    decorateThingBoxLids: decorateThingBoxLids,
    stripFrontmatter: stripFrontmatter,
    mdToPlainText: mdToPlainText,
    mdToHtml: mdToHtml,
    renderBoxCard: renderBoxCard,
    fmtBytes: fmtBytes,
    injectFeedChromeStyles: injectFeedChromeStyles
  };
})();
```
