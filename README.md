<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Nat - love you</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      background: radial-gradient(circle at center, #1e293b 0%, #090d16 100%);
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      overflow: hidden;
      color: #fef08a;
    }

    canvas {
      width: min(92vw, 460px);
      height: auto;
      display: block;
    }
  </style>
</head>
<body>
  <canvas id="scene" width="500" height="650"></canvas>

  <script>
    const canvas = document.getElementById("scene");
    const ctx = canvas.getContext("2d");

    let t = 0;

    // Partículas suaves flotando
    const particles = Array.from({ length: 24 }, () => ({
      x: Math.random() * canvas.width,
      y: Math.random() * canvas.height,
      r: Math.random() * 2.2 + 0.8,
      speed: Math.random() * 0.4 + 0.15,
      alpha: Math.random() * 0.5 + 0.2
    }));

    function drawParticles() {
      for (const p of particles) {
        p.y -= p.speed;
        if (p.y < -10) {
          p.y = canvas.height + 10;
          p.x = Math.random() * canvas.width;
        }
        ctx.fillStyle = `rgba(253, 224, 71, ${p.alpha})`;
        ctx.beginPath();
        ctx.arc(p.x, p.y, p.r, 0, Math.PI * 2);
        ctx.fill();
      }
    }

    function drawStemAndLeaves(sway, stemProgress) {
      const topY = 620 - 360 * stemProgress;
      ctx.save();
      ctx.translate(250, 620);

      // Tallo verde
      ctx.strokeStyle = "#22c55e";
      ctx.lineWidth = 10;
      ctx.lineCap = "round";
      ctx.beginPath();
      ctx.moveTo(0, 0);
      ctx.quadraticCurveTo(sway * 16 * stemProgress, (topY - 620) * 0.5, sway * 8 * stemProgress, topY - 620);
      ctx.stroke();

      // Hojas (aparecen cuando el tallo ya creció un poco)
      const leafFactor = Math.max(0, Math.min(1, (stemProgress - 0.35) / 0.65));
      if (leafFactor > 0) {
        // Hoja izquierda
        ctx.save();
        ctx.translate(sway * 5, -150);
        ctx.scale(leafFactor, leafFactor);
        ctx.fillStyle = "#16a34a";
        ctx.beginPath();
        ctx.moveTo(0, 0);
        ctx.quadraticCurveTo(-85, -45, -100, 25);
        ctx.quadraticCurveTo(-45, 45, 0, 0);
        ctx.fill();
        ctx.restore();

        // Hoja derecha
        ctx.save();
        ctx.translate(sway * 6, -210);
        ctx.scale(leafFactor, leafFactor);
        ctx.fillStyle = "#15803d";
        ctx.beginPath();
        ctx.moveTo(0, 0);
        ctx.quadraticCurveTo(88, -45, 102, 25);
        ctx.quadraticCurveTo(45, 45, 0, 0);
        ctx.fill();
        ctx.restore();
      }

      ctx.restore();
    }

    function drawSunflower(progress, sway) {
      const cx = 250 + sway * 8;
      const cy = 260;
      const petalCount = 18;
      const openFactor = Math.max(0, Math.min(1, (progress - 35) / 55));
      if (openFactor <= 0) return;

      // Resplandor suave detrás de la flor
      const glow = ctx.createRadialGradient(cx, cy, 20, cx, cy, 95 * openFactor);
      glow.addColorStop(0, "rgba(250, 204, 21, 0.25)");
      glow.addColorStop(1, "rgba(250, 204, 21, 0)");
      ctx.fillStyle = glow;
      ctx.beginPath();
      ctx.arc(cx, cy, 95 * openFactor, 0, Math.PI * 2);
      ctx.fill();

      // Pétalos amarillos
      for (let i = 0; i < petalCount; i++) {
        const angle = (i * Math.PI * 2) / petalCount + sway * 0.04;
        ctx.save();
        ctx.translate(cx, cy);
        ctx.rotate(angle);

        const len = (62 + Math.sin(t * 0.05 + i) * 3) * openFactor;
        const width = 19 * openFactor;

        ctx.fillStyle = i % 2 === 0 ? "#facc15" : "#eab308";
        ctx.beginPath();
        ctx.moveTo(0, 0);
        ctx.quadraticCurveTo(width, -len * 0.55, 0, -len);
        ctx.quadraticCurveTo(-width, -len * 0.55, 0, 0);
        ctx.fill();
        ctx.restore();
      }

      // Centro del girasol
      ctx.fillStyle = "#451a03";
      ctx.beginPath();
      ctx.arc(cx, cy, 34 * openFactor, 0, Math.PI * 2);
      ctx.fill();

      ctx.fillStyle = "#78350f";
      ctx.beginPath();
      ctx.arc(cx, cy, 25 * openFactor, 0, Math.PI * 2);
      ctx.fill();
    }

    function drawText(progress) {
      const alpha = Math.max(0, Math.min(1, (progress - 75) / 45));
      if (alpha <= 0) return;

      const floatY = Math.sin(t * 0.04) * 4;

      ctx.save();
      ctx.globalAlpha = alpha;
      ctx.textAlign = "center";

      ctx.fillStyle = "#fef08a";
      ctx.font = "700 42px system-ui, sans-serif";
      ctx.fillText("Nat", 250, 95 + floatY);

      ctx.fillStyle = "#fde047";
      ctx.font = "500 24px system-ui, sans-serif";
      ctx.fillText("love you", 250, 130 + floatY);

      ctx.restore();
    }

    function animate() {
      ctx.clearRect(0, 0, canvas.width, canvas.height);
      t++;

      const sway = Math.sin(t * 0.03);
      const stemProgress = Math.min(1, t / 40);

      drawParticles();
      drawStemAndLeaves(sway, stemProgress);
      drawSunflower(t, sway);
      drawText(t);

      requestAnimationFrame(animate);
    }

    animate();
  </script>
</body>
</html>
