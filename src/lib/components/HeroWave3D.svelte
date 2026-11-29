<script lang="ts">
  import { onMount } from "svelte";

  interface Props {
    onPointerMoveNorm?: (nx: number, ny: number, active: boolean) => void;
  }

  let { onPointerMoveNorm }: Props = $props();

  let canvas: HTMLCanvasElement | undefined = $state();

  interface Ripple {
    x: number;
    z: number;
    age: number;
    amp: number;
  }

  interface FloatingParticle {
    x: number;
    y: number;
    z: number;
    vx: number;
    vz: number;
    phase: number;
    size: number;
    hueMix: number;
  }

  onMount(() => {
    if (!canvas) return;
    const rawCtx = canvas.getContext("2d", { alpha: true });
    if (!rawCtx) return;
    const ctx: CanvasRenderingContext2D = rawCtx;

    const prefersReducedMotion = window.matchMedia(
      "(prefers-reduced-motion: reduce)",
    ).matches;

    let width = 0;
    let height = 0;
    let dpr = 1;
    let isVisible = true;
    let rafId = 0;

    // Grid configuration (adapts to viewport width)
    let cols = 52;
    let rows = 34;
    let totalVerts = cols * rows;

    let projX = new Float32Array(totalVerts);
    let projY = new Float32Array(totalVerts);
    let projZ = new Float32Array(totalVerts);
    let vertElev = new Float32Array(totalVerts);
    let vertCursor = new Float32Array(totalVerts);

    const worldMinX = -21;
    const worldMaxX = 21;
    const worldMinZ = -2.5;
    const worldMaxZ = 27.5;

    // Pointer state (normalized -1..1 and pixel coordinates)
    let targetNormX = 0;
    let targetNormY = 0;
    let smoothNormX = 0;
    let smoothNormY = 0;

    let pointerScreenX = 0;
    let pointerScreenY = 0;
    let pointerActive = false;
    let pointerPresence = 0;

    let smoothHitX = 0;
    let smoothHitZ = 9;
    let lastRippleSpawnX = 0;
    let lastRippleSpawnZ = 9;

    const ripples: Ripple[] = [];

    // Ambient 3D floating particles above the terrain
    const particleCount = 42;
    const particles: FloatingParticle[] = Array.from(
      { length: particleCount },
      () => ({
        x: (Math.random() - 0.5) * 34,
        y: 0.8 + Math.random() * 5.2,
        z: -1 + Math.random() * 25,
        vx: (Math.random() - 0.5) * 0.35,
        vz: (Math.random() - 0.5) * 0.35,
        phase: Math.random() * Math.PI * 2,
        size: 1.2 + Math.random() * 2.0,
        hueMix: Math.random(),
      }),
    );

    function allocateGrid(w: number) {
      const nextCols = w < 768 ? 34 : 54;
      const nextRows = w < 768 ? 24 : 36;
      if (nextCols !== cols || nextRows !== rows) {
        cols = nextCols;
        rows = nextRows;
        totalVerts = cols * rows;
        projX = new Float32Array(totalVerts);
        projY = new Float32Array(totalVerts);
        projZ = new Float32Array(totalVerts);
        vertElev = new Float32Array(totalVerts);
        vertCursor = new Float32Array(totalVerts);
      }
    }

    function updateSize() {
      if (!canvas) return;
      const rect = canvas.getBoundingClientRect();
      width = Math.max(1, rect.width);
      height = Math.max(1, rect.height);
      dpr = Math.min(window.devicePixelRatio || 1, 2);
      canvas.width = Math.round(width * dpr);
      canvas.height = Math.round(height * dpr);
      allocateGrid(width);
      if (!pointerActive) {
        pointerScreenX = width * 0.5;
        pointerScreenY = height * 0.6;
      }
    }

    function spawnRipple(x: number, z: number, amp: number) {
      if (ripples.length >= 6) {
        ripples.shift();
      }
      ripples.push({ x, z, age: 0, amp });
    }

    function handlePointerMove(e: PointerEvent) {
      if (!canvas) return;
      const rect = canvas.getBoundingClientRect();
      const localX = e.clientX - rect.left;
      const localY = e.clientY - rect.top;

      if (
        localX >= -40 &&
        localX <= rect.width + 40 &&
        localY >= -40 &&
        localY <= rect.height + 40
      ) {
        pointerScreenX = localX;
        pointerScreenY = localY;
        targetNormX = Math.max(-1, Math.min(1, (localX / rect.width) * 2 - 1));
        targetNormY = Math.max(-1, Math.min(1, (localY / rect.height) * 2 - 1));
        pointerActive = true;
        onPointerMoveNorm?.(targetNormX, targetNormY, true);
      } else if (pointerActive) {
        pointerActive = false;
        targetNormX = 0;
        targetNormY = 0;
        onPointerMoveNorm?.(0, 0, false);
      }
    }

    function handlePointerDown(e: PointerEvent) {
      if (!canvas) return;
      const rect = canvas.getBoundingClientRect();
      const localX = e.clientX - rect.left;
      const localY = e.clientY - rect.top;
      if (
        localX >= 0 &&
        localX <= rect.width &&
        localY >= 0 &&
        localY <= rect.height
      ) {
        spawnRipple(smoothHitX, smoothHitZ, 1.35);
      }
    }

    function handlePointerLeave() {
      pointerActive = false;
      targetNormX = 0;
      targetNormY = 0;
      onPointerMoveNorm?.(0, 0, false);
    }

    let lastTime = performance.now();
    let elapsed = 0;

    function render(now: number) {
      if (!isVisible) {
        rafId = 0;
        return;
      }

      const dt = Math.min(0.05, Math.max(0.001, (now - lastTime) * 0.001));
      lastTime = now;
      if (!prefersReducedMotion) {
        elapsed += dt;
      }

      // Smoothly damp normalized mouse & presence
      const ease = 1 - Math.exp(-dt * 6.5);
      smoothNormX += (targetNormX - smoothNormX) * ease;
      smoothNormY += (targetNormY - smoothNormY) * ease;
      pointerPresence += ((pointerActive ? 1 : 0) - pointerPresence) * (1 - Math.exp(-dt * 5));

      // Camera rig reacting in 3D to mouse movement
      const camX = smoothNormX * 3.8;
      const camY = 4.85 - smoothNormY * 1.35;
      const camZ = -6.4;

      const pitch = 0.34 + smoothNormY * 0.09; // downward pitch angle
      const yaw = smoothNormX * 0.16;
      const roll = -smoothNormX * 0.065;

      const cosPitch = Math.cos(pitch);
      const sinPitch = Math.sin(pitch);
      const cosYaw = Math.cos(yaw);
      const sinYaw = Math.sin(yaw);
      const cosRoll = Math.cos(roll);
      const sinRoll = Math.sin(roll);

      const focal = Math.max(width, height) * 0.78;
      const centerX = width * 0.5;
      const centerY = height * 0.56;

      // Raycast mouse screen position onto the y = 0 world plane
      const rayCamX = (pointerScreenX - centerX) / focal;
      const rayCamY = (centerY - pointerScreenY) / focal;
      const unrollX = rayCamX * cosRoll + rayCamY * sinRoll;
      const unrollY = -rayCamX * sinRoll + rayCamY * cosRoll;
      const unpitchY = unrollY * cosPitch - sinPitch;
      const unpitchZ = unrollY * sinPitch + cosPitch;
      const worldDirX = unrollX * cosYaw + unpitchZ * sinYaw;
      const worldDirY = Math.min(unpitchY, -0.11);
      const worldDirZ = -unrollX * sinYaw + unpitchZ * cosYaw;

      const hitT = -camY / worldDirY;
      const rawHitX = Math.max(
        worldMinX * 0.95,
        Math.min(worldMaxX * 0.95, camX + hitT * worldDirX),
      );
      const rawHitZ = Math.max(
        worldMinZ + 0.5,
        Math.min(worldMaxZ - 1.5, camZ + hitT * worldDirZ),
      );

      const hitEase = 1 - Math.exp(-dt * 10);
      smoothHitX += (rawHitX - smoothHitX) * hitEase;
      smoothHitZ += (rawHitZ - smoothHitZ) * hitEase;

      // Spawn subtle trailing ripples when cursor glides across the mesh
      if (pointerActive && !prefersReducedMotion) {
        const moveDistSq =
          (smoothHitX - lastRippleSpawnX) * (smoothHitX - lastRippleSpawnX) +
          (smoothHitZ - lastRippleSpawnZ) * (smoothHitZ - lastRippleSpawnZ);
        if (moveDistSq > 4.2) {
          spawnRipple(smoothHitX, smoothHitZ, 0.42);
          lastRippleSpawnX = smoothHitX;
          lastRippleSpawnZ = smoothHitZ;
        }
      }

      // Advance active ripples
      for (let i = ripples.length - 1; i >= 0; i--) {
        ripples[i].age += dt;
        if (ripples[i].age > 2.4) {
          ripples.splice(i, 1);
        }
      }

      // Project helper
      function projectPoint(
        wx: number,
        wy: number,
        wz: number,
      ): [number, number, number] {
        const dx = wx - camX;
        const dy = wy - camY;
        const dz = wz - camZ;

        const x1 = dx * cosYaw - dz * sinYaw;
        const z1 = dx * sinYaw + dz * cosYaw;

        const y2 = dy * cosPitch + z1 * sinPitch;
        const z2 = -dy * sinPitch + z1 * cosPitch;

        const cx = x1 * cosRoll - y2 * sinRoll;
        const cy = x1 * sinRoll + y2 * cosRoll;

        if (z2 <= 0.3) return [0, 0, -1];
        const invZ = focal / z2;
        return [centerX + cx * invZ, centerY - cy * invZ, z2];
      }

      // Compute 3D wave vertices & project
      const stepX = (worldMaxX - worldMinX) / (cols - 1);
      const stepZ = (worldMaxZ - worldMinZ) / (rows - 1);

      for (let r = 0; r < rows; r++) {
        const wz = worldMinZ + r * stepZ;
        const rowOffset = r * cols;

        // Edge taper so outer boundaries blend softly
        const zEdgeFade =
          Math.min(1, (r + 1) / 4) * Math.min(1, (rows - r) / 5);

        for (let c = 0; c < cols; c++) {
          const wx = worldMinX + c * stepX;
          const idx = rowOffset + c;

          // Multi-layered harmonic wave motion
          const w1 = Math.sin(wx * 0.32 + elapsed * 1.15 + wz * 0.19) * 0.68;
          const w2 = Math.cos(wz * 0.35 - elapsed * 0.95 + wx * 0.14) * 0.54;
          const w3 =
            Math.sin((wx * 0.56 - wz * 0.44) + elapsed * 1.6) * 0.24;
          let wy = (w1 + w2 + w3) * zEdgeFade;

          // 3D cursor magnetic elevation + harmonic ring
          let cInf = 0;
          if (pointerPresence > 0.005) {
            const dxC = wx - smoothHitX;
            const dzC = wz - smoothHitZ;
            const d2 = dxC * dxC + dzC * dzC;
            const gauss = Math.exp(-d2 / 14.5) * pointerPresence;
            const dist = Math.sqrt(d2);
            const cursorWave =
              gauss * (1.75 + 0.42 * Math.cos(dist * 1.85 - elapsed * 4.5));
            wy += cursorWave;
            cInf = Math.min(1, gauss * 1.35);
          }

          // Expanding shockwave ripples
          for (let k = 0; k < ripples.length; k++) {
            const rp = ripples[k];
            const dxR = wx - rp.x;
            const dzR = wz - rp.z;
            const distR = Math.sqrt(dxR * dxR + dzR * dzR);
            const radius = rp.age * 9.0;
            const diff = distR - radius;
            const envelope =
              Math.exp(-(diff * diff) / 2.4) *
              Math.max(0, 1 - rp.age / 2.4) *
              rp.amp;
            wy += Math.cos(diff * 2.6) * envelope;
            cInf = Math.min(1, cInf + envelope * 0.65);
          }

          vertElev[idx] = wy;
          vertCursor[idx] = cInf;

          const [sx, sy, sz] = projectPoint(wx, wy, wz);
          projX[idx] = sx;
          projY[idx] = sy;
          projZ[idx] = sz;
        }
      }

      // Begin drawing
      ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
      ctx.clearRect(0, 0, width, height);

      // 1. Atmospheric horizon mist & 3D cursor glow
      const [, horizonY, horizonZ] = projectPoint(0, 0, worldMaxZ);
      if (horizonZ > 0) {
        const horizonGrad = ctx.createRadialGradient(
          centerX + smoothNormX * 60,
          horizonY + 20,
          10,
          centerX,
          horizonY + 40,
          Math.max(width * 0.55, 420),
        );
        horizonGrad.addColorStop(0, "rgba(99, 102, 241, 0.16)");
        horizonGrad.addColorStop(0.45, "rgba(168, 85, 247, 0.07)");
        horizonGrad.addColorStop(1, "rgba(10, 10, 10, 0)");
        ctx.fillStyle = horizonGrad;
        ctx.fillRect(0, 0, width, height);
      }

      if (pointerPresence > 0.01) {
        const [gx, gy, gz] = projectPoint(smoothHitX, 0.8, smoothHitZ);
        if (gz > 0) {
          const glowRadius = Math.max(150, Math.min(420, (focal / gz) * 5.6));
          const grad = ctx.createRadialGradient(
            gx,
            gy,
            0,
            gx,
            gy,
            glowRadius,
          );
          grad.addColorStop(
            0,
            `rgba(168, 85, 247, ${(0.28 * pointerPresence).toFixed(3)})`,
          );
          grad.addColorStop(
            0.42,
            `rgba(34, 211, 238, ${(0.15 * pointerPresence).toFixed(3)})`,
          );
          grad.addColorStop(1, "rgba(10, 10, 10, 0)");
          ctx.fillStyle = grad;
          ctx.beginPath();
          ctx.arc(gx, gy, glowRadius, 0, Math.PI * 2);
          ctx.fill();
        }
      }

      // 2. Render 3D terrain back-to-front (painter's occlusion + depth-shaded mesh)
      ctx.lineCap = "round";
      ctx.lineJoin = "round";

      for (let r = rows - 1; r >= 0; r--) {
        const rowOffset = r * cols;
        const depthNorm = r / (rows - 1); // 0 = near, 1 = far
        const depthFade =
          Math.pow(1 - depthNorm, 1.45) * Math.min(1, r * 0.45 + 0.22);
        const occlusionFade = Math.pow(1 - depthNorm, 2.1);

        // Occlusion + subtle surface shading for front-facing quad strips between r and r + 1
        if (r < rows - 1) {
          const farOffset = (r + 1) * cols;
          for (let c = 0; c < cols - 1; c++) {
            const i00 = rowOffset + c;
            const i10 = rowOffset + c + 1;
            const i01 = farOffset + c;
            const i11 = farOffset + c + 1;

            if (
              projZ[i00] < 0 ||
              projZ[i10] < 0 ||
              projZ[i01] < 0 ||
              projZ[i11] < 0
            ) {
              continue;
            }

            const nearMidY = (projY[i00] + projY[i10]) * 0.5;
            const farMidY = (projY[i01] + projY[i11]) * 0.5;

            // Front-facing slope occludes background rows behind wave crests
            if (nearMidY > farMidY - 1.5) {
              const xNormQuad = ((c + 0.5) / (cols - 1)) * 2 - 1;
              const quadEdgeFade = Math.max(
                0,
                1 - Math.pow(Math.abs(xNormQuad), 2.4),
              );
              const fillAlpha = 0.82 * occlusionFade * quadEdgeFade;
              if (fillAlpha <= 0.02) continue;

              const avgCursor =
                (vertCursor[i00] +
                  vertCursor[i10] +
                  vertCursor[i01] +
                  vertCursor[i11]) *
                0.25;
              const avgElev =
                (vertElev[i00] +
                  vertElev[i10] +
                  vertElev[i01] +
                  vertElev[i11]) *
                0.25;

              ctx.beginPath();
              ctx.moveTo(projX[i00], projY[i00]);
              ctx.lineTo(projX[i10], projY[i10]);
              ctx.lineTo(projX[i11], projY[i11]);
              ctx.lineTo(projX[i01], projY[i01]);
              ctx.closePath();

              if (avgCursor > 0.06 || avgElev > 0.42) {
                const highlight = Math.min(
                  1,
                  avgCursor * 0.9 + Math.max(0, avgElev - 0.35) * 0.38,
                );
                const red = Math.round(10 + highlight * 46);
                const green = Math.round(10 + highlight * 64);
                const blue = Math.round(14 + highlight * 124);
                ctx.fillStyle = `rgba(${red}, ${green}, ${blue}, ${fillAlpha.toFixed(3)})`;
              } else {
                ctx.fillStyle = `rgba(10, 10, 12, ${fillAlpha.toFixed(3)})`;
              }
              ctx.fill();
            }
          }

          // Z-axis connecting ribs from row r to row r + 1
          for (let c = 0; c < cols; c++) {
            const iNear = rowOffset + c;
            const iFar = farOffset + c;
            if (projZ[iNear] < 0 || projZ[iFar] < 0) continue;

            const xEdgeFade =
              1 - Math.pow(Math.abs((c / (cols - 1)) * 2 - 1), 2.5);
            if (xEdgeFade <= 0.02) continue;

            const cInf = (vertCursor[iNear] + vertCursor[iFar]) * 0.5;
            const elev = (vertElev[iNear] + vertElev[iFar]) * 0.5;
            const crestMix = Math.max(0, Math.min(1, (elev + 0.65) / 1.9));
            const alpha =
              depthFade * xEdgeFade * (0.22 + crestMix * 0.28 + cInf * 0.52);

            if (alpha <= 0.015) continue;

            const mix = Math.min(1, crestMix * 0.48 + cInf * 0.88);
            const rCol = Math.round(99 + (34 - 99) * mix);
            const gCol = Math.round(102 + (211 - 102) * mix);
            const bCol = Math.round(241 + (238 - 241) * mix);

            ctx.strokeStyle = `rgba(${rCol}, ${gCol}, ${bCol}, ${Math.min(0.92, alpha).toFixed(3)})`;
            ctx.lineWidth = 0.8 + cInf * 0.85;
            ctx.beginPath();
            ctx.moveTo(projX[iNear], projY[iNear]);
            ctx.lineTo(projX[iFar], projY[iFar]);
            ctx.stroke();
          }
        }

        // X-axis wave ridge segments along row r
        for (let c = 0; c < cols - 1; c++) {
          const i0 = rowOffset + c;
          const i1 = rowOffset + c + 1;
          if (projZ[i0] < 0 || projZ[i1] < 0) continue;

          const xNorm = ((c + 0.5) / (cols - 1)) * 2 - 1;
          const xEdgeFade = 1 - Math.pow(Math.abs(xNorm), 2.4);
          if (xEdgeFade <= 0.02) continue;

          const cInf = (vertCursor[i0] + vertCursor[i1]) * 0.5;
          const elev = (vertElev[i0] + vertElev[i1]) * 0.5;
          const crestMix = Math.max(0, Math.min(1, (elev + 0.55) / 1.8));

          const alpha =
            depthFade * xEdgeFade * (0.32 + crestMix * 0.45 + cInf * 0.58);
          if (alpha <= 0.015) continue;

          // Blend from primary purple/indigo (#a855f7 / #818cf8) to bright cyan (#22d3ee) at crests/cursor
          const mix = Math.min(1, crestMix * 0.52 + cInf * 0.88);
          const rCol = Math.round(162 + (34 - 162) * mix);
          const gCol = Math.round(94 + (211 - 94) * mix);
          const bCol = Math.round(247 + (238 - 247) * mix);

          ctx.strokeStyle = `rgba(${rCol}, ${gCol}, ${bCol}, ${Math.min(0.98, alpha).toFixed(3)})`;
          ctx.lineWidth = 1.0 + crestMix * 0.75 + cInf * 1.25;
          ctx.beginPath();
          ctx.moveTo(projX[i0], projY[i0]);
          ctx.lineTo(projX[i1], projY[i1]);
          ctx.stroke();

          // Luminous intersection nodes on wave crests and near cursor
          if (cInf > 0.14 || (crestMix > 0.62 && (c + r) % 2 === 0)) {
            const nodeAlpha = Math.min(
              0.98,
              depthFade * xEdgeFade * (cInf * 0.95 + crestMix * 0.52),
            );
            if (nodeAlpha > 0.08) {
              const nodeRadius =
                (1.2 + cInf * 2.1) * Math.min(1.4, 10.5 / projZ[i0]);
              ctx.fillStyle =
                cInf > 0.3
                  ? `rgba(165, 243, 252, ${nodeAlpha.toFixed(3)})`
                  : `rgba(216, 180, 254, ${nodeAlpha.toFixed(3)})`;
              ctx.beginPath();
              ctx.arc(projX[i0], projY[i0], nodeRadius, 0, Math.PI * 2);
              ctx.fill();
            }
          }
        }
      }

      // 3. Floating 3D depth particles reacting to camera & cursor
      for (let i = 0; i < particleCount; i++) {
        const p = particles[i];
        if (!prefersReducedMotion) {
          p.x += p.vx * dt;
          p.z += p.vz * dt;

          // Subtle attraction/swirl around 3D cursor
          if (pointerPresence > 0.05) {
            const dx = smoothHitX - p.x;
            const dz = smoothHitZ - p.z;
            const d2 = dx * dx + dz * dz + 4;
            const pull = (1.8 * pointerPresence * dt) / d2;
            p.x += (-dz * 0.8 + dx * 0.35) * pull;
            p.z += (dx * 0.8 + dz * 0.35) * pull;
          }

          if (p.x < -18) p.x = 18;
          if (p.x > 18) p.x = -18;
          if (p.z < -1) p.z = 24;
          if (p.z > 24) p.z = -1;
        }

        const bobY = p.y + Math.sin(elapsed * 1.3 + p.phase) * 0.35;
        const [px, py, pz] = projectPoint(p.x, bobY, p.z);
        if (pz <= 0.8) continue;

        const pDepthAlpha = Math.max(0, Math.min(1, 1 - pz / 28));
        const pulse = 0.55 + 0.45 * Math.sin(elapsed * 2.1 + p.phase);
        const alpha = pDepthAlpha * pulse * 0.65;
        if (alpha <= 0.03) continue;

        const radius = Math.max(0.7, p.size * (9 / pz));
        ctx.fillStyle =
          p.hueMix > 0.5
            ? `rgba(34, 211, 238, ${alpha.toFixed(3)})`
            : `rgba(192, 132, 252, ${alpha.toFixed(3)})`;
        ctx.beginPath();
        ctx.arc(px, py, radius, 0, Math.PI * 2);
        ctx.fill();
      }

      rafId = requestAnimationFrame(render);
    }

    updateSize();

    const resizeObserver = new ResizeObserver(() => {
      updateSize();
    });
    resizeObserver.observe(canvas);

    const intersectionObserver = new IntersectionObserver(
      (entries) => {
        const visible = entries[0]?.isIntersecting ?? true;
        if (visible && !isVisible) {
          isVisible = true;
          lastTime = performance.now();
          if (!rafId) rafId = requestAnimationFrame(render);
        } else if (!visible) {
          isVisible = false;
        }
      },
      { threshold: 0.01 },
    );
    intersectionObserver.observe(canvas);

    window.addEventListener("pointermove", handlePointerMove, {
      passive: true,
    });
    window.addEventListener("pointerdown", handlePointerDown, {
      passive: true,
    });
    document.addEventListener("mouseleave", handlePointerLeave);

    rafId = requestAnimationFrame(render);

    return () => {
      if (rafId) cancelAnimationFrame(rafId);
      resizeObserver.disconnect();
      intersectionObserver.disconnect();
      window.removeEventListener("pointermove", handlePointerMove);
      window.removeEventListener("pointerdown", handlePointerDown);
      document.removeEventListener("mouseleave", handlePointerLeave);
    };
  });
</script>

<canvas
  bind:this={canvas}
  aria-hidden="true"
  class="absolute inset-0 w-full h-full pointer-events-none z-[1]"
></canvas>
