<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title> ninaku enne ishttam anno😒, Jazzu? 💕</title>
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,700;1,400&family=Lato:wght@300;400&display=swap" rel="stylesheet" />
  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    :root {
      --pink: #ff6b8a;
      --deep: #c94070;
      --blush: #ffe0e9;
      --cream: #fff5f8;
      --heart: #ff3e6c;
    }

    html, body {
      width: 100%; height: 100%;
      overflow: hidden;
    }

    body {
      background: var(--cream);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      font-family: 'Lato', sans-serif;
      position: relative;
      min-height: 100vh;
    }

    .hearts-bg {
      position: fixed; inset: 0;
      pointer-events: none;
      overflow: hidden;
      z-index: 0;
    }

    .heart-particle {
      position: absolute;
      bottom: -60px;
      font-size: 1.4rem;
      opacity: 0;
      animation: floatUp linear infinite;
    }

    @keyframes floatUp {
      0%   { transform: translateY(0) rotate(0deg) scale(0.8); opacity: 0; }
      10%  { opacity: 0.6; }
      90%  { opacity: 0.3; }
      100% { transform: translateY(-110vh) rotate(30deg) scale(1.2); opacity: 0; }
    }

    .card {
      position: relative;
      z-index: 1;
      background: #fff;
      border-radius: 32px;
      padding: 48px 56px 48px;
      text-align: center;
      box-shadow:
        0 4px 24px rgba(255, 107, 138, 0.18),
        0 1px 4px rgba(255, 107, 138, 0.08);
      max-width: 480px;
      width: 90vw;
      animation: cardPop 0.7s cubic-bezier(0.34, 1.56, 0.64, 1) both;
    }

    @keyframes cardPop {
      from { transform: scale(0.7) translateY(40px); opacity: 0; }
      to   { transform: scale(1) translateY(0); opacity: 1; }
    }

    .big-heart {
      font-size: 4rem;
      display: block;
      animation: heartbeat 1.2s ease-in-out infinite;
      margin-bottom: 16px;
      filter: drop-shadow(0 4px 12px rgba(255,62,108,0.35));
    }

    @keyframes heartbeat {
      0%, 100% { transform: scale(1); }
      14%       { transform: scale(1.18); }
      28%       { transform: scale(1); }
      42%       { transform: scale(1.12); }
      70%       { transform: scale(1); }
    }

    .name-label {
      font-family: 'Playfair Display', serif;
      font-size: clamp(1rem, 3vw, 1.15rem);
      color: var(--pink);
      font-style: italic;
      letter-spacing: 0.06em;
      margin-bottom: 6px;
    }

    h1 {
      font-family: 'Playfair Display', Georgia, serif;
      font-size: clamp(1.8rem, 6vw, 2.7rem);
      color: #2a1020;
      line-height: 1.15;
      margin-bottom: 8px;
      letter-spacing: -0.5px;
    }

    h1 em {
      color: var(--deep);
      font-style: italic;
    }

    .subtitle {
      color: #b07080;
      font-size: 0.92rem;
      font-weight: 300;
      margin-bottom: 38px;
      letter-spacing: 0.04em;
    }

    .btn-group {
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 18px;
    }

    /* YES button */
    .btn-yes {
      background: linear-gradient(135deg, var(--pink) 0%, var(--deep) 100%);
      color: #fff;
      border: none;
      border-radius: 50px;
      padding: 18px 52px;
      font-size: 1.25rem;
      font-family: 'Playfair Display', serif;
      font-weight: 700;
      cursor: pointer;
      letter-spacing: 0.02em;
      box-shadow: 0 6px 24px rgba(201,64,112,0.38);
      transition: transform 0.15s, box-shadow 0.15s;
      position: relative;
      overflow: hidden;
    }

    .btn-yes::after {
      content: '';
      position: absolute;
      inset: 0;
      background: rgba(255,255,255,0.12);
      opacity: 0;
      transition: opacity 0.2s;
    }

    .btn-yes:hover { transform: translateY(-3px) scale(1.04); box-shadow: 0 12px 36px rgba(201,64,112,0.48); }
    .btn-yes:hover::after { opacity: 1; }
    .btn-yes:active { transform: translateY(0) scale(0.98); }

    /* ILLA (No) button */
    .btn-no {
      background: transparent;
      color: #c8a0b0;
      border: 2px solid #f0c8d8;
      border-radius: 50px;
      padding: 12px 36px;
      font-size: 0.95rem;
      font-family: 'Lato', sans-serif;
      font-weight: 400;
      cursor: not-allowed;
      letter-spacing: 0.05em;
      position: fixed;
      z-index: 999;
      white-space: nowrap;
      user-select: none;
    }

    /* Success screen */
    .success {
      display: none;
      flex-direction: column;
      align-items: center;
      gap: 14px;
    }

    .success.show {
      display: flex;
      animation: cardPop 0.5s cubic-bezier(0.34, 1.56, 0.64, 1) both;
    }

    .card-content.hide { display: none; }

    .success-emoji { font-size: 4rem; animation: heartbeat 1s infinite; }

    .success h2 {
      font-family: 'Playfair Display', serif;
      font-size: 1.9rem;
      color: var(--deep);
      line-height: 1.2;
    }

    .success p {
      color: #b07080;
      font-size: 1rem;
      font-weight: 300;
      line-height: 1.6;
      max-width: 320px;
    }

    /* Back button — shown in success after 7s */
    .btn-back {
      display: none;
      margin-top: 10px;
      background: transparent;
      color: #c8a0b0;
      border: 1.5px solid #f0c8d8;
      border-radius: 50px;
      padding: 10px 30px;
      font-size: 0.88rem;
      font-family: 'Lato', sans-serif;
      cursor: pointer;
      letter-spacing: 0.05em;
      transition: background 0.2s, color 0.2s;
      animation: fadeInUp 0.5s ease both;
    }

    @keyframes fadeInUp {
      from { opacity: 0; transform: translateY(12px); }
      to   { opacity: 1; transform: translateY(0); }
    }

    .btn-back.visible { display: inline-block; }

    .btn-back:hover {
      background: #fff0f5;
      color: var(--deep);
    }

    /* Confetti */
    .confetti-piece {
      position: fixed;
      width: 10px; height: 10px;
      top: -20px;
      border-radius: 2px;
      opacity: 0;
      pointer-events: none;
      z-index: 9999;
      animation: confettiFall linear forwards;
    }

    @keyframes confettiFall {
      0%   { transform: translateY(0) rotate(0deg); opacity: 1; }
      100% { transform: translateY(100vh) rotate(720deg); opacity: 0; }
    }

    .no-tooltip {
      position: fixed;
      z-index: 1000;
      background: #fff0f5;
      border: 1.5px solid #f9c6d8;
      color: #d46080;
      border-radius: 12px;
      padding: 6px 14px;
      font-size: 0.82rem;
      font-family: 'Lato', sans-serif;
      pointer-events: none;
      opacity: 0;
      transition: opacity 0.2s;
      white-space: nowrap;
    }
    .no-tooltip.visible { opacity: 1; }
  </style>
</head>
<body>

  <div class="hearts-bg" id="heartsBg"></div>
  <div class="no-tooltip" id="noTooltip">Illa alle? 😏</div>

  <div class="card">
    <!-- Phase 1 -->
    <div class="card-content" id="cardContent">
      <span class="big-heart">💕</span>
      <p class="name-label">Jazzu,</p>
      <h1>Will you be <em>mine?</em></h1>
      <p class="subtitle">Think carefully… 🌹</p>
      <div class="btn-group">
        <button class="btn-yes" id="btnYes">Yes, I would! 💖</button>
      </div>
    </div>

    <!-- Phase 2 -->
    <div class="success" id="successScreen">
      <span class="success-emoji">🥹</span>
      <h2>appol ayirunnu alle 😩🫶!</h2>
      <p>eniku ariyam ninaku enne ishttam annu ennu 🥹🥹😘</p>
      <button class="btn-back" id="btnBack">← Back</button>
    </div>
  </div>

  <!-- Floating Illa button -->
  <button class="btn-no" id="btnNo">Illayo </button>

  <script>
    // ── Floating hearts background ──────────────────────────────────
    const heartsBg = document.getElementById('heartsBg');
    const heartEmojis = ['💗','💓','💕','💞','🌸','✨','💝','🌷'];

    for (let i = 0; i < 24; i++) {
      const h = document.createElement('span');
      h.className = 'heart-particle';
      h.textContent = heartEmojis[Math.floor(Math.random() * heartEmojis.length)];
      h.style.left = Math.random() * 100 + 'vw';
      h.style.fontSize = (0.8 + Math.random() * 1.4) + 'rem';
      const dur = 6 + Math.random() * 10;
      h.style.animationDuration = dur + 's';
      h.style.animationDelay = -(Math.random() * dur) + 's';
      heartsBg.appendChild(h);
    }

    // ── Illa button physics ─────────────────────────────────────────
    const btnNo = document.getElementById('btnNo');
    const tooltip = document.getElementById('noTooltip');
    let tooltipTimeout;
    let noRunning = true;

    let noX = window.innerWidth / 2 - 40;
    let noY = window.innerHeight * 0.78;
    let velX = (Math.random() - 0.5) * 2.5;
    let velY = (Math.random() - 0.5) * 2.5;
    let mouseX = -999, mouseY = -999;

    const FLEE_RADIUS = 140;
    const FLEE_FORCE  = 18;
    const WANDER_FORCE = 0.18;
    const DAMPING = 0.94;
    const SPEED_CAP = 14;

    function clampNo() {
      const w = btnNo.offsetWidth  || 90;
      const h = btnNo.offsetHeight || 44;
      const margin = 10;
      if (noX < margin)                          { noX = margin;                      velX =  Math.abs(velX) * 1.2; }
      if (noX > window.innerWidth  - w - margin) { noX = window.innerWidth - w - margin; velX = -Math.abs(velX) * 1.2; }
      if (noY < margin)                          { noY = margin;                      velY =  Math.abs(velY) * 1.2; }
      if (noY > window.innerHeight - h - margin) { noY = window.innerHeight - h - margin; velY = -Math.abs(velY) * 1.2; }
    }

    function showTooltip(messages) {
      const msg = messages[Math.floor(Math.random() * messages.length)];
      tooltip.textContent = msg;
      tooltip.style.left = (noX + 10) + 'px';
      tooltip.style.top  = (noY - 42) + 'px';
      tooltip.classList.add('visible');
      clearTimeout(tooltipTimeout);
      tooltipTimeout = setTimeout(() => tooltip.classList.remove('visible'), 1200);
    }

    const fleeMessages  = ['Illa! 😏','Pidi eniku kazhiyilla!','Aavilla!','Hehe~ 🥹'];
    const wanderMessages = ['...','Hmm 😳','Illa 😭','Nah~','...illa'];

    let wanderMsgTimer = 0;

    function loop() {
      if (!noRunning) return;

      const btnRect = btnNo.getBoundingClientRect();
      const cx = btnRect.left + btnRect.width  / 2;
      const cy = btnRect.top  + btnRect.height / 2;
      const dist = Math.hypot(mouseX - cx, mouseY - cy);

      if (dist < FLEE_RADIUS) {
        const angle = Math.atan2(cy - mouseY, cx - mouseX);
        const strength = FLEE_FORCE * (1 - dist / FLEE_RADIUS) + 4;
        velX += Math.cos(angle) * strength;
        velY += Math.sin(angle) * strength;
        if (!tooltip.classList.contains('visible')) showTooltip(fleeMessages);
      } else {
        velX += (Math.random() - 0.5) * WANDER_FORCE * 2;
        velY += (Math.random() - 0.5) * WANDER_FORCE * 2;
        const centerX = window.innerWidth  / 2;
        const centerY = window.innerHeight / 2;
        velX += (centerX - noX) * 0.0003;
        velY += (centerY - noY) * 0.0003;
        wanderMsgTimer++;
        if (wanderMsgTimer > 220 + Math.random() * 180) {
          wanderMsgTimer = 0;
          showTooltip(wanderMessages);
        }
      }

      velX *= DAMPING;
      velY *= DAMPING;
      const speed = Math.hypot(velX, velY);
      if (speed > SPEED_CAP) { velX = velX/speed*SPEED_CAP; velY = velY/speed*SPEED_CAP; }

      noX += velX;
      noY += velY;
      clampNo();

      btnNo.style.left = noX + 'px';
      btnNo.style.top  = noY + 'px';

      const scaleX = 1 + velX * 0.018;
      const scaleY = 1 - Math.abs(velX) * 0.009;
      btnNo.style.transform = `scale(${scaleX.toFixed(3)}, ${scaleY.toFixed(3)})`;

      requestAnimationFrame(loop);
    }

    btnNo.style.left = noX + 'px';
    btnNo.style.top  = noY + 'px';
    requestAnimationFrame(loop);

    document.addEventListener('mousemove', (e) => { mouseX = e.clientX; mouseY = e.clientY; });
    document.addEventListener('touchmove', (e) => { mouseX = e.touches[0].clientX; mouseY = e.touches[0].clientY; }, { passive: true });
    document.addEventListener('touchend', () => { mouseX = -999; mouseY = -999; });

    btnNo.addEventListener('click',      (e) => { e.preventDefault(); velX += (Math.random()-0.5)*20; velY -= 12; });
    btnNo.addEventListener('touchstart', (e) => { e.preventDefault(); velX += (Math.random()-0.5)*20; velY -= 12; }, { passive: false });

    // ── Yes button ──────────────────────────────────────────────────
    document.getElementById('btnYes').addEventListener('click', () => {
      document.getElementById('cardContent').classList.add('hide');
      document.getElementById('successScreen').classList.add('show');
      // Hide illa button
      noRunning = false;
      btnNo.style.display = 'none';
      tooltip.classList.remove('visible');
      launchConfetti();

      // Show back button after 7 seconds
      setTimeout(() => {
        const back = document.getElementById('btnBack');
        back.classList.add('visible');
      }, 7000);
    });

    // ── Back button ─────────────────────────────────────────────────
    document.getElementById('btnBack').addEventListener('click', () => {
      // Reset to phase 1
      document.getElementById('successScreen').classList.remove('show');
      document.getElementById('cardContent').classList.remove('hide');
      document.getElementById('btnBack').classList.remove('visible');

      // Restart illa button
      noX = window.innerWidth / 2 - 40;
      noY = window.innerHeight * 0.78;
      velX = (Math.random() - 0.5) * 2.5;
      velY = (Math.random() - 0.5) * 2.5;
      btnNo.style.left = noX + 'px';
      btnNo.style.top  = noY + 'px';
      btnNo.style.display = '';
      noRunning = true;
      requestAnimationFrame(loop);
    });

    // ── Confetti ────────────────────────────────────────────────────
    const confettiColors = ['#ff6b8a','#ffb3c6','#ff3e6c','#ffd6e0','#c94070','#fff0a0','#a0e0ff'];

    function launchConfetti() {
      for (let i = 0; i < 80; i++) {
        setTimeout(() => {
          const el = document.createElement('div');
          el.className = 'confetti-piece';
          el.style.left = Math.random() * 100 + 'vw';
          el.style.background = confettiColors[Math.floor(Math.random() * confettiColors.length)];
          el.style.width  = (6 + Math.random() * 10) + 'px';
          el.style.height = (6 + Math.random() * 10) + 'px';
          el.style.borderRadius = Math.random() > 0.5 ? '50%' : '2px';
          const dur = 1.5 + Math.random() * 2;
          el.style.animationDuration = dur + 's';
          el.style.animationDelay = (Math.random() * 0.6) + 's';
          document.body.appendChild(el);
          setTimeout(() => el.remove(), (dur + 0.8) * 1000);
        }, i * 20);
      }
    }
  </script>
</body>
</html>
