#
KiiiKiii - Game

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>KiiiKiii Pack Roll & Photocard Binder</title>
  <style>
    :root {
      --bg: #0f0e17;
      --surface: #1a1829;
      --text: #fffffe;
      --muted: #a7a9be;
      --accent: #ff6ac1;
      --common: #7f8c8d;
      --rare: #3498db;
      --ssr: #9b59b6;
      --ur: #f1c40f;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; font-family: system-ui, -apple-system, sans-serif; }
    body { background: var(--bg); color: var(--text); padding: 20px; max-width: 900px; margin: 0 auto; }

    header { text-align: center; margin-bottom: 24px; }
    h1 { font-size: 2rem; background: linear-gradient(90deg, #ff6ac1, #61dafb); -webkit-background-clip: text; -webkit-text-fill-color: transparent; }
    .stats { margin-top: 8px; color: var(--muted); font-size: 0.95rem; }

    .packs { display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 16px; margin-bottom: 28px; }
    .pack-btn {
      background: var(--surface); border: 2px solid #2e2b45; border-radius: 14px;
      padding: 18px; color: var(--text); cursor: pointer; transition: 0.2s; text-align: center;
    }
    .pack-btn:hover { border-color: var(--accent); transform: translateY(-3px); }
    .pack-title { font-weight: 700; font-size: 1.1rem; margin-bottom: 4px; }
    .pack-sub { font-size: 0.85rem; color: var(--muted); }

    .pull-area {
      background: var(--surface); border-radius: 16px; padding: 24px; min-height: 220px;
      display: flex; flex-wrap: wrap; justify-content: center; align-items: center; gap: 16px;
      margin-bottom: 32px; border: 1px dashed #383454;
    }

    .card {
      width: 150px; height: 215px; border-radius: 12px; padding: 12px;
      display: flex; flex-direction: column; justify-content: space-between;
      position: relative; overflow: hidden; animation: pop 0.35s ease;
      box-shadow: 0 8px 20px rgba(0,0,0,0.4); border: 2px solid rgba(255,255,255,0.2);
    }
    @keyframes pop { from { transform: scale(0.7); opacity: 0; } to { transform: scale(1); opacity: 1; } }

    .card.Common { border-color: var(--common); }
    .card.Rare { border-color: var(--rare); }
    .card.SSR { border-color: var(--ssr); box-shadow: 0 0 15px rgba(155, 89, 182, 0.5); }
    .card.UR { border-color: var(--ur); box-shadow: 0 0 20px rgba(241, 196, 15, 0.7); }

    .badge {
      align-self: flex-start; font-size: 0.7rem; font-weight: 800; padding: 3px 8px;
      border-radius: 20px; background: rgba(0,0,0,0.55); text-transform: uppercase;
    }
    .emoji { font-size: 3rem; text-align: center; margin: auto 0; }
    .card-info { background: rgba(0,0,0,0.5); padding: 8px; border-radius: 8px; }
    .member-name { font-weight: 700; font-size: 1rem; }
    .concept-name { font-size: 0.75rem; color: #eee; }

    h2 { margin-bottom: 14px; font-size: 1.3rem; display: flex; justify-content: space-between; align-items: center; }
    .reset-btn { background: transparent; border: 1px solid #444; color: var(--muted); padding: 4px 10px; border-radius: 6px; cursor: pointer; font-size: 0.8rem; }
    .binder { display: grid; grid-template-columns: repeat(auto-fill, minmax(140px, 1fr)); gap: 12px; }
    .locked { opacity: 0.25; filter: grayscale(1); }
  </style>
</head>
<body>

  <header>
    <h1>✨ KiiiKiii Photocard Roll ✨</h1>
    <p class="stats" id="stats">Unlocked: 0 / 20 Cards | Packs Opened: 0</p>
  </header>

  <section class="packs">
    <button class="pack-btn" onclick="openPack('UNCUT GEM')">
      <div class="pack-title">💎 UNCUT GEM Pack</div>
      <div class="pack-sub">Debut Era • 3 Cards per Roll</div>
    </button>
    <button class="pack-btn" onclick="openPack('Delulu Pack')">
      <div class="pack-title">🔮 Delulu Pack</div>
      <div class="pack-sub">404 (New Era) • 3 Cards per Roll</div>
    </button>
    <button class="pack-btn" onclick="openPack('WhyKiiiKiii')">
      <div class="pack-title">🎀 WhyKiiiKiii Pack</div>
      <div class="pack-sub">Pop Off Era • 3 Cards per Roll</div>
    </button>
  </section>

  <section class="pull-area" id="pullArea">
    <p style="color: var(--muted);">Click a KiiiKiii album pack above to roll 3 photocards!</p>
  </section>

  <h2>
    <span>📖 TiiiKiii Photocard Binder</span>
    <button class="reset-btn" onclick="resetProgress()">Reset Collection</button>
  </h2>
  <section class="binder" id="binder"></section>

  <script>
    const MEMBERS = [
      { name: "Jiyu", emoji: "🐌", color: "#c2185b" },
      { name: "Leesol", emoji: "🦋", color: "#1976d2" },
      { name: "Sui", emoji: "🦩", color: "#607d8b" },
      { name: "Haum", emoji: "🐮", color: "#388e3c" },
      { name: "Kya", emoji: "💥", color: "#d32f2f" }
    ];

    const CONCEPTS = [
      { era: "UNCUT GEM", title: "I DO ME Selfie", rarity: "Common", weight: 50 },
      { era: "Delulu Pack", title: "404 Glitch Ver.", rarity: "Rare", weight: 30 },
      { era: "WhyKiiiKiii", title: "Flip Phone Holo", rarity: "SSR", weight: 15 },
      { era: "Special", title: "Signed Fansign Polaroid", rarity: "UR", weight: 5 }
    ];

    // Build 20 total cards (5 members x 4 concepts)
    const ALL_CARDS = [];
    MEMBERS.forEach(m => {
      CONCEPTS.forEach(c => {
        ALL_CARDS.push({
          id: `${m.name}-${c.rarity}`,
          member: m.name,
          emoji: m.emoji,
          color: m.color,
          title: c.title,
          era: c.era,
          rarity: c.rarity,
          weight: c.weight
        });
      });
    });

    let unlocked = JSON.parse(localStorage.getItem("kiiikiii_unlocked") || "[]");
    let packsOpened = Number(localStorage.getItem("kiiikiii_packs") || 0);

    function rollSingleCard(selectedEra) {
      // Slightly boost weight if card matches the chosen pack's era
      const pool = ALL_CARDS.map(card => ({
        ...card,
        adjWeight: card.era === selectedEra ? card.weight * 1.8 : card.weight
      }));
      const totalWeight = pool.reduce((sum, c) => sum + c.adjWeight, 0);
      let rand = Math.random() * totalWeight;
      for (const card of pool) {
        if (rand < card.adjWeight) return card;
        rand -= card.adjWeight;
      }
      return pool[0];
    }

    function openPack(era) {
      const pullArea = document.getElementById("pullArea");
      pullArea.innerHTML = "";
      packsOpened++;

      for (let i = 0; i < 3; i++) {
        const card = rollSingleCard(era);
        const isNew = !unlocked.includes(card.id);
        if (isNew) unlocked.push(card.id);

        pullArea.innerHTML += createCardHTML(card, isNew);
      }

      localStorage.setItem("kiiikiii_unlocked", JSON.stringify(unlocked));
      localStorage.setItem("kiiikiii_packs", packsOpened);
      renderBinder();
    }

    function createCardHTML(card, isNew = false, isLocked = false) {
      return `
        <div class="card ${card.rarity} ${isLocked ? "locked" : ""}" style="background: linear-gradient(135deg, ${card.color}, #1e1b2e);">
          <span class="badge">${card.rarity} ${isNew ? "• NEW!" : ""}</span>
          <div class="emoji">${isLocked ? "❓" : card.emoji}</div>
          <div class="card-info">
            <div class="member-name">${card.member}</div>
            <div class="concept-name">${isLocked ? "Locked" : card.title}</div>
          </div>
        </div>
      `;
    }

    function renderBinder() {
      const binder = document.getElementById("binder");
      binder.innerHTML = ALL_CARDS.map(card =>
        createCardHTML(card, false, !unlocked.includes(card.id))
      ).join("");

      document.getElementById("stats").textContent =
        `Unlocked: ${unlocked.length} / ${ALL_CARDS.length} Cards | Packs Opened: ${packsOpened}`;
    }

    function resetProgress() {
      unlocked = [];
      packsOpened = 0;
      localStorage.clear();
      renderBinder();
    }

    renderBinder();
  </script>
</body>
</html>
