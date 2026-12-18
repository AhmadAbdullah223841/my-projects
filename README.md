<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>2049 // Uplinks</title>
  <style>
    :root {
      --bg: #07090e;
      --amber: #f59e0b;
      --amber-soft: rgba(245, 158, 11, 0.22);
      --cyan: #38bdf8;
      --emerald: #34d399;
      --violet: #c084fc;
    }

    body {
      margin: 0;
      min-height: 100vh;
      display: grid;
      place-items: center;
      background:
        radial-gradient(circle at 20% 15%, rgba(245, 158, 11, 0.14), transparent 45%),
        radial-gradient(circle at 80% 85%, rgba(56, 189, 248, 0.12), transparent 45%),
        var(--bg);
      font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
      color: #f8fafc;
    }

    .uplink-stack {
      display: flex;
      flex-direction: column;
      gap: 16px;
      width: min(92vw, 560px);
    }

    .uplink-link {
      position: relative;
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 15px 20px;
      border-radius: 12px;
      background: rgba(15, 20, 32, 0.85);
      border: 1px solid rgba(245, 158, 11, 0.28);
      color: #fef3c7;
      font-weight: 700;
      text-decoration: none;
      letter-spacing: 0.03em;
      overflow: hidden;
      opacity: 0;
      transition: transform 0.35s cubic-bezier(0.22, 1, 0.36, 1),
                  box-shadow 0.35s ease,
                  border-color 0.35s ease,
                  color 0.35s ease;
    }

    /* Non-repeatable unique entrance animations per link */
    .uplink-link[data-slot="1"] {
      animation: glideFromLeft 0.7s cubic-bezier(0.16, 1, 0.3, 1) 0.10s forwards;
    }
    .uplink-link[data-slot="2"] {
      animation: unfoldDepth 0.75s cubic-bezier(0.22, 1, 0.36, 1) 0.28s forwards;
    }
    .uplink-link[data-slot="3"] {
      animation: shutterReveal 0.8s cubic-bezier(0.19, 1, 0.22, 1) 0.46s forwards;
    }
    .uplink-link[data-slot="4"] {
      animation: riseSettled 0.85s cubic-bezier(0.25, 1, 0.5, 1) 0.64s forwards;
    }

    /* One-shot sheen sweep on first hover (never repeats) */
    .uplink-link::after {
      content: "";
      position: absolute;
      inset: 0;
      background: linear-gradient(110deg, transparent 20%, rgba(255, 255, 255, 0.22) 50%, transparent 80%);
      transform: translateX(-130%);
      pointer-events: none;
    }
    .uplink-link.sheen-done::after {
      animation: oneShotSweep 0.65s ease-out forwards;
    }

    .uplink-link:hover {
      transform: translateY(-2px);
      border-color: var(--accent, var(--amber));
      color: #ffffff;
      box-shadow: 0 12px 28px -12px var(--accent, var(--amber-soft));
    }

    .meta-tag {
      font-size: 11px;
      font-weight: 600;
      padding: 4px 8px;
      border-radius: 999px;
      background: rgba(255, 255, 255, 0.06);
      color: var(--accent, var(--amber));
    }

    @keyframes glideFromLeft {
      from { opacity: 0; transform: translateX(-36px); filter: blur(4px); }
      to   { opacity: 1; transform: translateX(0);     filter: blur(0); }
    }
    @keyframes unfoldDepth {
      from { opacity: 0; transform: perspective(700px) rotateX(-24deg) scale(0.96); }
      to   { opacity: 1; transform: perspective(700px) rotateX(0deg) scale(1); }
    }
    @keyframes shutterReveal {
      from { opacity: 0; clip-path: inset(0 100% 0 0); }
      to   { opacity: 1; clip-path: inset(0 0 0 0); }
    }
    @keyframes riseSettled {
      from { opacity: 0; transform: translateY(24px) scale(0.98); }
      to   { opacity: 1; transform: translateY(0) scale(1); }
    }
    @keyframes oneShotSweep {
      from { transform: translateX(-130%); }
      to   { transform: translateX(130%); }
    }

    .status-bar {
      margin-top: 6px;
      font-size: 12px;
      color: #94a3b8;
      min-height: 18px;
    }
  </style>
</head>
<body>
  <nav class="uplink-stack" aria-label="Primary Uplinks">
    <a class="uplink-link" data-slot="1" style="--accent:#f59e0b"
       href="https://khanelectro.freehosting.dev" target="_blank" rel="noopener noreferrer">
      <span>khanelectro.freehosting.dev</span>
      <span class="meta-tag" id="badge-1">READY</span>
    </a>

    <a class="uplink-link" data-slot="2" style="--accent:#34d399"
       href="https://ewaste.wuaze.com" target="_blank" rel="noopener noreferrer">
      <span>ewaste.wuaze.com</span>
      <span class="meta-tag" id="badge-2">READY</span>
    </a>

    <a class="uplink-link" data-slot="3" style="--accent:#c084fc"
       href="https://lastneontubeadvancekd37093.wuaze.com" target="_blank" rel="noopener noreferrer">
      <span>lastneontubeadvancekd37093.wuaze.com</span>
      <span class="meta-tag" id="badge-3">READY</span>
    </a>

    <a class="uplink-link" data-slot="4" style="--accent:#38bdf8"
       href="https://studentkd63.wuaze.com" target="_blank" rel="noopener noreferrer">
      <span>studentkd63.wuaze.com</span>
      <span class="meta-tag" id="badge-4">READY</span>
    </a>

    <div class="status-bar" id="telemetry-log">Telemetry idle — hover or click any node.</div>
  </nav>

  <script>
    const logEl = document.getElementById("telemetry-log");
    const visitedNodes = new Set();

    // Extra Function 1: One-shot hover sheen (never repeats on the same link)
    function armSingleSheen(el) {
      let triggered = false;
      el.addEventListener("pointerenter", () => {
        if (triggered) return;
        triggered = true;
        el.classList.add("sheen-done");
      }, { once: true });
    }

    // Extra Function 2: Protocol & subdomain classifier (adds https + node class badge)
    function classifyEndpoint(el, slot) {
      const url = new URL(el.href);
      const badge = document.getElementById(`badge-${slot}`);
      const hostType = url.hostname.endsWith("wuaze.com") ? "WUAZE-EDGE" : "FREEHOST";
      if (badge) badge.textContent = `${url.protocol.replace(":", "").toUpperCase()} · ${hostType}`;
    }

    // Extra Function 3: Clipboard copy on Alt+Click (without blocking normal click)
    function enableAltCopy(el) {
      el.addEventListener("click", async (e) => {
        if (!e.altKey) return;
        e.preventDefault();
        try {
          await navigator.clipboard.writeText(el.href);
          logEl.textContent = `Copied to clipboard: ${el.href}`;
        } catch {
          logEl.textContent = `Clipboard blocked — manual link: ${el.href}`;
        }
      });
    }

    // Extra Function 4: Session visit ledger (records first-time open count once per slot)
    function trackFirstOpen(el, slot) {
      el.addEventListener("auxclick", () => markOpened(slot, el.hostname));
      el.addEventListener("click", (e) => {
        if (!e.altKey) markOpened(slot, el.hostname);
      });
    }

    function markOpened(slot, host) {
      if (visitedNodes.has(slot)) return;
      visitedNodes.add(slot);
      logEl.textContent = `Opened ${host} (${visitedNodes.size}/4 unique uplinks visited this session).`;
    }

    document.querySelectorAll(".uplink-link").forEach((el) => {
      const slot = el.dataset.slot;
      armSingleSheen(el);
      classifyEndpoint(el, slot);
      enableAltCopy(el);
      trackFirstOpen(el, slot);
    });
  </script>
</body>
</html>
