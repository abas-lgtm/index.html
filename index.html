cat << 'EOF' > index.html
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover" />
  <title>برج إيفل 3D — احبـج شهوده</title>
  <style>
    :root {
      --bg-0: #03050a;
      --bg-1: #0b1326;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html, body {
      width: 100%;
      height: 100%;
      overflow: hidden;
      background: radial-gradient(circle at 50% 44%, var(--bg-1), var(--bg-0) 76%);
      font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
      touch-action: none;
    }

    canvas {
      width: 100vw;
      height: 100vh;
      display: block;
      cursor: grab;
    }

    canvas:active {
      cursor: grabbing;
    }
  </style>
</head>
<body>
  <canvas id="scene" aria-label="برج إيفل ثلاثي الأبعاد مع عبارة احبـج شهوده"></canvas>

  <script>
    (() => {
      const canvas = document.getElementById("scene");
      const ctx = canvas.getContext("2d");

      const digits = "0123456789";
      const tags = ["<div>", "</>", "{ }", "()", "01", "&&", "=>"];

      function pickGlyph(seed) {
        if (seed % 5 === 0) return tags[(seed * 7) % tags.length];
        return digits[(seed * 13) % digits.length];
      }

      const Y_BASE = 140;
      const Y_TOP = -165;

      function halfSpan(y) {
        const t = Math.max(0, Math.min(1, (Y_BASE - y) / (Y_BASE - Y_TOP)));
        return 74 * Math.pow(1 - t, 1.38) + 3.5;
      }

      const points = [];
      let idx = 0;

      function add3D(x, y, z, hue, sat, lit, size, delay, group) {
        points.push({
          x,
          y,
          z,
          hue,
          sat,
          lit,
          size,
          delay,
          group,
          glyph: pickGlyph(idx++),
          phase: (idx * 0.57) % (Math.PI * 2)
        });
      }

      const corners = [
        [-1, -1],
        [1, -1],
        [1, 1],
        [-1, 1]
      ];

      const legSteps = 72;
      for (let i = 0; i <= legSteps; i++) {
        const t = i / legSteps;
        const y = Y_BASE - t * (Y_BASE - Y_TOP);
        const s = halfSpan(y);
        const delay = t * 2.1;
        const lit = 52 + Math.round(t * 24);

        corners.forEach(([sx, sz]) => {
          add3D(sx * s, y, sz * s, 40, 96, lit, 9.8, delay, "leg");
          if (i % 2 === 0) {
            add3D(sx * (s - 2.6), y, sz * (s - 2.6), 36, 92, lit - 6, 8.2, delay + 0.04, "leg");
          }
        });
      }

      const archTopY = 66;
      const archSpan = halfSpan(archTopY);
      const sides = [
        { fixed: "z", val: 1 },
        { fixed: "z", val: -1 },
        { fixed: "x", val: 1 },
        { fixed: "x", val: -1 }
      ];

      sides.forEach((side) => {
        for (let i = 0; i <= 28; i++) {
          const a = (i / 28) * Math.PI;
          const u = -Math.cos(a) * archSpan;
          const y = Y_BASE - Math.sin(a) * (Y_BASE - archTopY);
          const d = 0.4 + Math.sin(a) * 0.55;
          if (side.fixed === "z") {
            add3D(u, y, side.val * archSpan, 30, 98, 60, 8.6, d, "arch");
          } else {
            add3D(side.val * archSpan, y, u, 30, 98, 60, 8.6, d, "arch");
          }
        }
      });

      const bays = 12;
      for (let b = 0; b < bays; b++) {
        const y0 = Y_BASE - (b / bays) * (Y_BASE - Y_TOP);
        const y1 = Y_BASE - ((b + 1) / bays) * (Y_BASE - Y_TOP);
        const s0 = halfSpan(y0);
        const s1 = halfSpan(y1);
        const d0 = (b / bays) * 2.05;

        const segs = 6;
        for (let j = 0; j <= segs; j++) {
          const u = j / segs;
          const yy = y0 + (y1 - y0) * u;
          const s = s0 + (s1 - s0) * u;
          const a = -s + 2 * s * u;
          const c = s - 2 * s * u;

          add3D(a, yy, s, 192, 92, 58, 7.6, d0 + u * 0.12, "brace");
          add3D(c, yy, s, 192, 92, 58, 7.6, d0 + u * 0.12, "brace");
          add3D(a, yy, -s, 198, 92, 56, 7.6, d0 + u * 0.12, "brace");
          add3D(c, yy, -s, 198, 92, 56, 7.6, d0 + u * 0.12, "brace");

          add3D(s, yy, a, 188, 90, 56, 7.6, d0 + u * 0.12, "brace");
          add3D(s, yy, c, 188, 90, 56, 7.6, d0 + u * 0.12, "brace");
          add3D(-s, yy, a, 202, 90, 54, 7.6, d0 + u * 0.12, "brace");
          add3D(-s, yy, c, 202, 90, 54, 7.6, d0 + u * 0.12, "brace");
        }
      }

      const decks = [
        { y: 66, d: 0.95 },
        { y: -18, d: 1.5 },
        { y: -102, d: 1.95 }
      ];

      decks.forEach((dk) => {
        const s = halfSpan(dk.y) * 1.18;
        const count = Math.max(5, Math.round(s * 0.24));
        for (let i = -count; i <= count; i++) {
          const p = (i / count) * s;
          add3D(p, dk.y, s, 28, 100, 68, 8.8, dk.d, "deck");
          add3D(p, dk.y, -s, 28, 100, 68, 8.8, dk.d, "deck");
          add3D(s, dk.y, p, 28, 100, 68, 8.8, dk.d, "deck");
          add3D(-s, dk.y, p, 28, 100, 68, 8.8, dk.d, "deck");
        }
      });

      for (let i = 0; i <= 18; i++) {
        const t = i / 18;
        add3D(0, Y_TOP - t * 28, 0, 345, 96, 74, 9.6, 2.15 + t * 0.35, "spire");
      }

      for (let gx = -120; gx <= 120; gx += 30) {
        for (let gz = -120; gz <= 120; gz += 30) {
          if (Math.hypot(gx, gz) < 42) continue;
          add3D(gx, Y_BASE + 8, gz, 215, 70, 42, 6.8, 0.2, "grid");
        }
      }

      let rotY = 0;
      let rotX = -0.18;
      let dragging = false;
      let lastX = 0;
      let lastY = 0;
      let autoSpin = true;

      canvas.addEventListener("pointerdown", (e) => {
        dragging = true;
        autoSpin = false;
        lastX = e.clientX;
        lastY = e.clientY;
        canvas.setPointerCapture(e.pointerId);
      });

      canvas.addEventListener("pointermove", (e) => {
        if (!dragging) return;
        const dx = e.clientX - lastX;
        const dy = e.clientY - lastY;
        lastX = e.clientX;
        lastY = e.clientY;
        rotY += dx * 0.008;
        rotX = Math.max(-0.85, Math.min(0.45, rotX + dy * 0.006));
      });

      canvas.addEventListener("pointerup", () => {
        dragging = false;
        autoSpin = true;
      });

      let w = 0;
      let h = 0;
      let dpr = 1;

      function resize() {
        const rect = canvas.getBoundingClientRect();
        dpr = Math.min(window.devicePixelRatio || 1, 2);
        w = rect.width;
        h = rect.height;
        canvas.width = Math.round(w * dpr);
        canvas.height = Math.round(h * dpr);
        ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
      }

      window.addEventListener("resize", resize, { passive: true });
      resize();

      const t0 = performance.now();
      const projected = new Array(points.length);

      function frame(now) {
        const elapsed = (now - t0) / 1000;
        if (autoSpin) rotY += 0.0085;

        const cosY = Math.cos(rotY);
        const sinY = Math.sin(rotY);
        const cosX = Math.cos(rotX);
        const sinX = Math.sin(rotX);

        const baseScale = Math.min(w / 245, h / 370);
        const fov = 420;
        const cx = w * 0.5;
        const cy = h * 0.54;

        ctx.clearRect(0, 0, w, h);

        const glowP = Math.max(0, Math.min(1, (elapsed - 1.8) / 1.1));
        if (glowP > 0) {
          const g = ctx.createRadialGradient(cx, cy - 10 * baseScale, 10, cx, cy - 10 * baseScale, 155 * baseScale);
          g.addColorStop(0, `rgba(255, 190, 75, ${(0.18 * glowP).toFixed(3)})`);
          g.addColorStop(0.55, `rgba(255, 75, 145, ${(0.08 * glowP).toFixed(3)})`);
          g.addColorStop(1, "rgba(3, 5, 10, 0)");
          ctx.fillStyle = g;
          ctx.fillRect(0, 0, w, h);
        }

        const sparkle = elapsed > 2.4;
        let count = 0;

        for (let i = 0; i < points.length; i++) {
          const pt = points[i];
          const p = Math.max(0, Math.min(1, (elapsed - pt.delay) / 0.45));
          if (p <= 0) continue;

          const ease = 1 - Math.pow(1 - p, 3);
          const yLift = pt.y + (1 - ease) * 18;

          const x1 = pt.x * cosY - pt.z * sinY;
          const z1 = pt.x * sinY + pt.z * cosY;
          const y2 = yLift * cosX - z1 * sinX;
          const z2 = yLift * sinX + z1 * cosX;

          const depth = fov / (fov + z2 + 120);
          if (depth <= 0) continue;

          let hue = pt.hue;
          let lit = pt.lit;
          if (sparkle && pt.group !== "grid") {
            const wave = Math.sin(elapsed * 8.5 - pt.y * 0.055 + i * 0.29);
            if (wave > 0.78) {
              lit = 90;
              hue = pt.group === "spire" ? 345 : 48;
            }
          }

          const depthFade = Math.max(0.18, Math.min(1, (depth - 0.52) * 1.9));
          const alpha = pt.group === "grid"
            ? ease * depthFade * 0.35
            : ease * depthFade * 0.96;

          projected[count++] = {
            sx: cx + x1 * baseScale * depth,
            sy: cy + y2 * baseScale * depth,
            z: z2,
            size: Math.max(7, Math.round(pt.size * baseScale * depth * 0.72)),
            glyph: pt.glyph,
            hue,
            sat: pt.sat,
            lit,
            alpha
          };
        }

        const drawList = projected.slice(0, count);
        drawList.sort((a, b) => b.z - a.z);

        ctx.textAlign = "center";
        ctx.textBaseline = "middle";

        for (let i = 0; i < drawList.length; i++) {
          const d = drawList[i];
          ctx.font = `700 ${d.size}px ui-monospace, monospace`;
          ctx.fillStyle = `hsla(${d.hue}, ${d.sat}%, ${d.lit}%, ${d.alpha.toFixed(3)})`;
          ctx.fillText(d.glyph, d.sx, d.sy);
        }

        // العبارة فوق البرج بعد اكتماله
        const msgP = Math.max(0, Math.min(1, (elapsed - 2.35) / 0.95));
        if (msgP > 0) {
          const easeMsg = 1 - Math.pow(1 - msgP, 3);
          const floatY = Math.sin(elapsed * 2.2) * 3 * baseScale;
          const msgY = cy - 135 * baseScale + floatY;
          const arSize = Math.max(18, Math.round(24 * baseScale * 0.65));
          const enSize = Math.max(12, Math.round(15 * baseScale * 0.65));

          ctx.save();
          ctx.globalAlpha = easeMsg;
          ctx.textAlign = "center";
          ctx.textBaseline = "middle";
          ctx.shadowColor = "rgba(255, 75, 145, 0.9)";
          ctx.shadowBlur = 16;

          ctx.font = `700 ${arSize}px system-ui, -apple-system, sans-serif`;
          ctx.fillStyle = "#fff4f8";
          ctx.fillText("احبـج شهوده", cx, msgY);

          ctx.font = `600 ${enSize}px ui-monospace, monospace`;
          ctx.fillStyle = "#ffc4dc";
          ctx.fillText("I love you, Shahd", cx, msgY + arSize * 0.95);
          ctx.restore();
        }

        requestAnimationFrame(frame);
      }

      requestAnimationFrame(frame);
    })();
  </script>
</body>
</html>
EOF
