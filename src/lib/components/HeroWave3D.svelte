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

  const MAX_RIPPLES = 6;

  const SHARED_GLSL = `
    uniform vec2 uResolution;
    uniform float uTime;
    uniform vec2 uPointerNorm;
    uniform float uPointerPresence;
    uniform vec2 uHorizonScreen;

    float ignDither(vec2 fragCoord) {
      vec3 magic = vec3(0.06711056, 0.00583715, 52.9829189);
      return fract(magic.z * fract(dot(fragCoord, magic.xy))) - 0.5;
    }

    vec3 computeAtmosphere(vec2 uv) {
      // Base rich dark neutral (#0a0a0a)
      vec3 col = vec3(0.0392, 0.0392, 0.041);

      vec2 aspect = vec2(uResolution.x / max(uResolution.y, 1.0), 1.0);

      // Ambient top-left indigo/violet glow
      vec2 p1 = (uv - vec2(0.16 - uPointerNorm.x * 0.03, 0.82 + uPointerNorm.y * 0.03)) * aspect;
      float g1 = exp(-dot(p1, p1) * 2.6);
      col += vec3(0.22, 0.16, 0.58) * g1 * 0.09;

      // Ambient bottom-right cyan/blue glow
      vec2 p2 = (uv - vec2(0.86 + uPointerNorm.x * 0.035, 0.20 - uPointerNorm.y * 0.03)) * aspect;
      float g2 = exp(-dot(p2, p2) * 2.4);
      col += vec3(0.06, 0.28, 0.62) * g2 * 0.08;

      // Soft horizon aurora mist behind the distant 3D wave crests
      vec2 hDelta = (uv - uHorizonScreen) * vec2(aspect.x * 0.68, 2.2);
      float hGlow = exp(-dot(hDelta, hDelta) * 3.6);
      float breath = 0.9 + 0.1 * sin(uTime * 0.55);
      col += mix(vec3(0.24, 0.16, 0.65), vec3(0.08, 0.42, 0.72), clamp(uv.x * 0.85 + 0.1, 0.0, 1.0)) * hGlow * 0.11 * breath;

      return col;
    }
  `;

  const WAVE_FIELD_GLSL = `
    uniform vec2 uHitPos;
    uniform vec4 uRipples[${MAX_RIPPLES}];

    // Smooth organic 2D gradient noise for non-repetitive liquid motion
    vec2 hash22(vec2 p) {
      p = vec2(dot(p, vec2(127.1, 311.7)), dot(p, vec2(269.5, 183.3)));
      return -1.0 + 2.0 * fract(sin(p) * 43758.5453123);
    }

    float gnoise(vec2 p) {
      vec2 i = floor(p);
      vec2 f = fract(p);
      vec2 u = f * f * f * (f * (f * 6.0 - 15.0) + 10.0);
      return mix(
        mix(dot(hash22(i + vec2(0.0, 0.0)), f - vec2(0.0, 0.0)),
            dot(hash22(i + vec2(1.0, 0.0)), f - vec2(1.0, 0.0)), u.x),
        mix(dot(hash22(i + vec2(0.0, 1.0)), f - vec2(0.0, 1.0)),
            dot(hash22(i + vec2(1.0, 1.0)), f - vec2(1.0, 1.0)), u.x),
        u.y
      );
    }

    vec2 evalWave(vec2 pos, float t) {
      // Organic domain warp so silk folds curve gracefully in 3D S-bends
      vec2 warp = vec2(
        sin(pos.y * 0.18 + t * 0.36) + cos(pos.x * 0.13 - t * 0.28),
        cos(pos.x * 0.16 + t * 0.32) - sin(pos.y * 0.15 + t * 0.25)
      ) * 1.05;
      vec2 q = pos + warp;

      // Sculpted asymmetric Gerstner-inspired silk swells (broad dark valleys + sleek 3D crests)
      float p1 = dot(q, vec2(0.76, 0.65)) * 0.24 + t * 0.68;
      float w1 = sin(p1 + 0.38 * sin(p1)) * 1.05;

      float p2 = dot(q, vec2(-0.66, 0.75)) * 0.29 - t * 0.54;
      float w2 = sin(p2 + 0.34 * sin(p2)) * 0.82;

      float p3 = dot(q, vec2(0.28, 0.96)) * 0.42 - t * 0.82;
      float w3 = sin(p3 + 0.28 * sin(p3)) * 0.46;

      float p4 = dot(q, vec2(-0.91, 0.41)) * 0.36 + t * 0.62;
      float w4 = sin(p4) * 0.30;

      // Smooth organic liquid flow octaves
      float flow = gnoise(q * 0.14 + vec2(t * 0.15, -t * 0.12)) * 0.82
                 + gnoise(q * 0.30 - vec2(t * 0.20, t * 0.16)) * 0.34;

      // Taper only at the far horizon so foreground waves flow cleanly off bottom of screen
      float zFade = smoothstep(-6.2, -3.2, pos.y) * (1.0 - smoothstep(18.5, 29.5, pos.y));
      float h = (w1 + w2 + w3 + w4 + flow) * zFade - 0.35;

      // Interactive 3D cursor magnetic swell + smooth liquid wake
      float cInf = 0.0;
      if (uPointerPresence > 0.002) {
        vec2 dc = pos - uHitPos;
        float d2 = dot(dc, dc);
        float dome = exp(-d2 / 16.0) * uPointerPresence;
        float dist = sqrt(d2 + 0.35);
        float wake = exp(-d2 / 36.0) * cos(dist * 1.35 - t * 3.2) * 0.30 * uPointerPresence;
        h += dome * 1.55 + wake;
        cInf = clamp(dome * 1.3, 0.0, 1.0);
      }

      // Click & glide dispersive liquid ripples
      for (int i = 0; i < ${MAX_RIPPLES}; i++) {
        vec4 rp = uRipples[i];
        if (rp.w > 0.001) {
          vec2 dr = pos - rp.xy;
          float distR = sqrt(dot(dr, dr) + 0.15);
          float radius = rp.z * 7.8;
          float diff = distR - radius;
          float life = max(0.0, 1.0 - rp.z / 2.8);
          float env = exp(-(diff * diff) / 3.8) * life * life * rp.w;
          h += cos(diff * 1.75) * env;
          cInf = clamp(cInf + env * 0.7, 0.0, 1.0);
        }
      }

      return vec2(h, cInf);
    }
  `;

  const BG_VERT = `
    attribute vec2 aQuadPos;
    void main() {
      gl_Position = vec4(aQuadPos, 0.999, 1.0);
    }
  `;

  const BG_FRAG = `
    precision highp float;
    ${SHARED_GLSL}
    void main() {
      vec2 uv = gl_FragCoord.xy / uResolution;
      vec3 col = computeAtmosphere(uv);
      col += ignDither(gl_FragCoord.xy) * (1.2 / 255.0);
      gl_FragColor = vec4(max(col, 0.0), 1.0);
    }
  `;

  const WAVE_VERT = `
    precision highp float;
    attribute vec2 aGridPos;

    uniform vec3 uCamPos;
    uniform vec3 uCamAngles; // pitch, yaw, roll
    uniform vec2 uFocalScale;
    uniform float uCenterYShift;
    uniform float uTime;
    uniform float uPointerPresence;

    ${WAVE_FIELD_GLSL}

    varying vec3 vWorldPos;
    varying float vCursorInf;

    void main() {
      vec2 wave = evalWave(aGridPos, uTime);
      vec3 worldPos = vec3(aGridPos.x, wave.x, aGridPos.y);
      vWorldPos = worldPos;
      vCursorInf = wave.y;

      vec3 d = worldPos - uCamPos;

      float cp = cos(uCamAngles.x), sp = sin(uCamAngles.x);
      float cy = cos(uCamAngles.y), sy = sin(uCamAngles.y);
      float cr = cos(uCamAngles.z), sr = sin(uCamAngles.z);

      float x1 = d.x * cy - d.z * sy;
      float z1 = d.x * sy + d.z * cy;

      float y2 = d.y * cp + z1 * sp;
      float z2 = -d.y * sp + z1 * cp;

      float cx = x1 * cr - y2 * sr;
      float cyCam = x1 * sr + y2 * cr;

      float zNear = 0.35;
      float zFar = 52.0;
      float clipX = cx * uFocalScale.x;
      float clipY = cyCam * uFocalScale.y + uCenterYShift * z2;
      float clipZ = (z2 * (zFar + zNear) - 2.0 * zFar * zNear) / (zFar - zNear);

      gl_Position = vec4(clipX, clipY, clipZ, z2);
    }
  `;

  const WAVE_FRAG = `
    precision highp float;

    uniform vec3 uCamPos;

    ${SHARED_GLSL}
    ${WAVE_FIELD_GLSL}

    varying vec3 vWorldPos;
    varying float vCursorInf;

    void main() {
      vec2 uv = gl_FragCoord.xy / uResolution;
      vec3 skyCol = computeAtmosphere(uv);

      // Compute smooth per-pixel surface normal (zero polygon faceting or grid lines)
      vec2 xz = vWorldPos.xz;
      float eps = 0.09;
      float hL = evalWave(xz - vec2(eps, 0.0), uTime).x;
      float hR = evalWave(xz + vec2(eps, 0.0), uTime).x;
      float hD = evalWave(xz - vec2(0.0, eps), uTime).x;
      float hU = evalWave(xz + vec2(0.0, eps), uTime).x;

      vec3 N = normalize(vec3(hL - hR, 2.0 * eps, hD - hU));
      vec3 V = normalize(uCamPos - vWorldPos);

      // Softly orient grazing normals toward viewer to prevent harsh dark clipping
      float rawNdotV = dot(N, V);
      if (rawNdotV < 0.0) {
        N = normalize(N - V * (rawNdotV * 0.85));
      }
      float ndotv = clamp(dot(N, V), 0.0, 1.0);

      // Studio + Aurora rim lighting directions
      vec3 L1 = normalize(vec3(-0.52, 0.34, 0.78)); // Low grazing indigo/violet key light
      vec3 L2 = normalize(vec3(0.62, 0.28, 0.73));  // Low grazing cyan/blue rim light
      vec3 L3 = normalize(vec3(0.0, 0.90, 0.42));   // Subtle tophorizon fill

      float diff1 = pow(max(dot(N, L1), 0.0), 1.6);
      float diff2 = pow(max(dot(N, L2), 0.0), 1.6);
      float diffTop = max(dot(N, L3), 0.0);

      vec3 H1 = normalize(L1 + V);
      vec3 H2 = normalize(L2 + V);

      // Liquid-obsidian / dark-silk specular & anisotropic-feel sheen
      float sheen1 = pow(max(dot(N, H1), 0.0), 8.5);
      float spec1  = pow(max(dot(N, H1), 0.0), 38.0);
      float sheen2 = pow(max(dot(N, H2), 0.0), 10.0);
      float spec2  = pow(max(dot(N, H2), 0.0), 46.0);

      // Tight grazing-angle Fresnel rim sculpts sleek 3D folds while valleys remain dark obsidian
      float fresnel = pow(1.0 - ndotv, 4.1);
      float softFresnel = pow(1.0 - ndotv, 2.4);

      // Crest & slope cues for 3D depth separation between ridges and troughs
      float crest = smoothstep(-0.55, 1.45, vWorldPos.y);
      float valleyAO = smoothstep(-1.85, 0.35, vWorldPos.y);
      float slope = smoothstep(0.04, 0.52, 1.0 - N.y);

      // High-contrast dark-mode brand palette
      vec3 deepTrough  = vec3(0.028, 0.029, 0.036); // Rich near-black obsidian valley
      vec3 darkVelvet  = vec3(0.052, 0.054, 0.115); // Deep midnight indigo body
      vec3 primaryCol  = vec3(0.42, 0.36, 0.96);    // Indigo (#6366f1)
      vec3 violetGlow  = vec3(0.66, 0.33, 0.97);    // Violet (#a855f7)
      vec3 cyanCol     = vec3(0.14, 0.72, 0.96);    // Electric Cyan (#22d3ee / #38bdf8)
      vec3 pearlPeak   = vec3(0.78, 0.90, 1.00);    // Crisp liquid crest glint

      vec3 surf = mix(deepTrough, darkVelvet, valleyAO * (0.35 + diffTop * 0.45));

      // Sculpted slope & crest subsurface illumination (concentrated on 3D folds, dark in flat valleys)
      float foldLight = (0.30 + 0.70 * crest) * (0.35 + 0.65 * slope);
      surf += primaryCol * diff1 * 0.22 * foldLight;
      surf += cyanCol * diff2 * 0.20 * foldLight;

      // Flowing iridescent Fresnel rim along wave ridges
      float iridMix = clamp(0.5 + 0.5 * sin(xz.x * 0.15 - xz.y * 0.12 + uTime * 0.35), 0.0, 1.0);
      vec3 rimPalette = mix(mix(primaryCol, violetGlow, 0.45), cyanCol, iridMix);
      surf += rimPalette * (fresnel * 0.68 + softFresnel * slope * 0.18) * (0.35 + 0.65 * valleyAO);

      // Glossy liquid-silk specular highlights on wave crests
      surf += mix(primaryCol, violetGlow, 0.5) * sheen1 * 0.30 * (0.3 + 0.7 * crest);
      surf += cyanCol * sheen2 * 0.28 * (0.3 + 0.7 * crest);
      surf += mix(cyanCol, pearlPeak, 0.58) * (spec1 * 0.42 + spec2 * 0.48) * (0.35 + 0.65 * crest);

      // Interactive 3D point light hovering above cursor hit point
      if (uPointerPresence > 0.005) {
        vec3 cursorLightPos = vec3(uHitPos.x, vWorldPos.y + 2.6, uHitPos.y);
        vec3 toLight = cursorLightPos - vWorldPos;
        float distSq = dot(toLight, toLight);
        vec3 Lc = toLight * inversesqrt(max(distSq, 0.001));
        vec3 Hc = normalize(Lc + V);
        float atten = exp(-distSq / 32.0) * uPointerPresence;
        float cDiff = max(dot(N, Lc), 0.0);
        float cSpec = pow(max(dot(N, Hc), 0.0), 24.0);
        surf += mix(violetGlow, cyanCol, 0.55) * (cDiff * 0.34 + vCursorInf * 0.18) * atten;
        surf += pearlPeak * cSpec * 0.46 * atten;
      }

      // Gentle readability cushion right behind center CTA buttons so purple/cyan buttons pop cleanly
      vec2 ctaDelta = (uv - vec2(0.5, 0.32)) * vec2(1.55, 2.6);
      float ctaCushion = 1.0 - 0.26 * exp(-dot(ctaDelta, ctaDelta) * 2.2);
      surf = mix(deepTrough, surf, ctaCushion);

      // Seamless horizon & screen-edge blending (no foreground horizontal cutoff bar)
      float xMask = 1.0 - smoothstep(17.5, 29.5, abs(xz.x));
      float bottomScreenMask = smoothstep(0.01, 0.15, uv.y);
      float zFarMask = 1.0 - smoothstep(14.5, 28.5, xz.y);
      float surfaceMask = clamp(xMask * bottomScreenMask * zFarMask, 0.0, 1.0);

      vec3 finalCol = mix(skyCol, surf, surfaceMask);

      // Dither output to eliminate 8-bit gradient banding on dark monitors
      finalCol += ignDither(gl_FragCoord.xy) * (1.2 / 255.0);

      gl_FragColor = vec4(max(finalCol, 0.0), 1.0);
    }
  `;

  function compileShader(
    gl: WebGLRenderingContext,
    type: number,
    source: string,
  ): WebGLShader | null {
    const shader = gl.createShader(type);
    if (!shader) return null;
    gl.shaderSource(shader, source);
    gl.compileShader(shader);
    if (!gl.getShaderParameter(shader, gl.COMPILE_STATUS)) {
      console.error("HeroWave3D shader error:", gl.getShaderInfoLog(shader));
      gl.deleteShader(shader);
      return null;
    }
    return shader;
  }

  function createProgram(
    gl: WebGLRenderingContext,
    vsSource: string,
    fsSource: string,
  ): WebGLProgram | null {
    const vs = compileShader(gl, gl.VERTEX_SHADER, vsSource);
    const fs = compileShader(gl, gl.FRAGMENT_SHADER, fsSource);
    if (!vs || !fs) return null;

    const program = gl.createProgram();
    if (!program) return null;
    gl.attachShader(program, vs);
    gl.attachShader(program, fs);
    gl.linkProgram(program);
    gl.deleteShader(vs);
    gl.deleteShader(fs);

    if (!gl.getProgramParameter(program, gl.LINK_STATUS)) {
      console.error("HeroWave3D link error:", gl.getProgramInfoLog(program));
      gl.deleteProgram(program);
      return null;
    }
    return program;
  }

  onMount(() => {
    if (!canvas) return;

    const gl = (canvas.getContext("webgl2", {
      alpha: false,
      antialias: true,
      depth: true,
      powerPreference: "high-performance",
    }) ||
      canvas.getContext("webgl", {
        alpha: false,
        antialias: true,
        depth: true,
        powerPreference: "high-performance",
      })) as WebGLRenderingContext | null;

    if (!gl) return;

    const bgProg = createProgram(gl, BG_VERT, BG_FRAG);
    const waveProg = createProgram(gl, WAVE_VERT, WAVE_FRAG);
    if (!bgProg || !waveProg) return;

    const prefersReducedMotion = window.matchMedia(
      "(prefers-reduced-motion: reduce)",
    ).matches;

    // Fullscreen triangle buffer for atmosphere pass
    const bgQuadBuf = gl.createBuffer();
    gl.bindBuffer(gl.ARRAY_BUFFER, bgQuadBuf);
    gl.bufferData(
      gl.ARRAY_BUFFER,
      new Float32Array([-1, -1, 3, -1, -1, 3]),
      gl.STATIC_DRAW,
    );

    const worldMinX = -30.0;
    const worldMaxX = 30.0;
    const worldMinZ = -5.8;
    const worldMaxZ = 29.5;

    let gridCols = 0;
    let gridRows = 0;
    let indexCount = 0;
    const gridVertBuf = gl.createBuffer();
    const gridIdxBuf = gl.createBuffer();

    function buildMesh(cols: number, rows: number) {
      if (cols === gridCols && rows === gridRows) return;
      gridCols = cols;
      gridRows = rows;

      const verts = new Float32Array(cols * rows * 2);
      const stepX = (worldMaxX - worldMinX) / (cols - 1);
      const stepZ = (worldMaxZ - worldMinZ) / (rows - 1);

      let ptr = 0;
      for (let r = 0; r < rows; r++) {
        const wz = worldMinZ + r * stepZ;
        for (let c = 0; c < cols; c++) {
          verts[ptr++] = worldMinX + c * stepX;
          verts[ptr++] = wz;
        }
      }

      const quadCount = (cols - 1) * (rows - 1);
      const indices = new Uint16Array(quadCount * 6);
      let iPtr = 0;
      for (let r = 0; r < rows - 1; r++) {
        const row0 = r * cols;
        const row1 = (r + 1) * cols;
        for (let c = 0; c < cols - 1; c++) {
          const i00 = row0 + c;
          const i10 = row0 + c + 1;
          const i01 = row1 + c;
          const i11 = row1 + c + 1;

          indices[iPtr++] = i00;
          indices[iPtr++] = i01;
          indices[iPtr++] = i10;

          indices[iPtr++] = i10;
          indices[iPtr++] = i01;
          indices[iPtr++] = i11;
        }
      }
      indexCount = indices.length;

      gl!.bindBuffer(gl!.ARRAY_BUFFER, gridVertBuf);
      gl!.bufferData(gl!.ARRAY_BUFFER, verts, gl!.STATIC_DRAW);

      gl!.bindBuffer(gl!.ELEMENT_ARRAY_BUFFER, gridIdxBuf);
      gl!.bufferData(gl!.ELEMENT_ARRAY_BUFFER, indices, gl!.STATIC_DRAW);
    }

    // Cache attribute & uniform locations
    const bgLoc = {
      aQuadPos: gl.getAttribLocation(bgProg, "aQuadPos"),
      uResolution: gl.getUniformLocation(bgProg, "uResolution"),
      uTime: gl.getUniformLocation(bgProg, "uTime"),
      uPointerNorm: gl.getUniformLocation(bgProg, "uPointerNorm"),
      uPointerPresence: gl.getUniformLocation(bgProg, "uPointerPresence"),
      uHorizonScreen: gl.getUniformLocation(bgProg, "uHorizonScreen"),
    };

    const waveLoc = {
      aGridPos: gl.getAttribLocation(waveProg, "aGridPos"),
      uResolution: gl.getUniformLocation(waveProg, "uResolution"),
      uTime: gl.getUniformLocation(waveProg, "uTime"),
      uPointerNorm: gl.getUniformLocation(waveProg, "uPointerNorm"),
      uPointerPresence: gl.getUniformLocation(waveProg, "uPointerPresence"),
      uHorizonScreen: gl.getUniformLocation(waveProg, "uHorizonScreen"),
      uCamPos: gl.getUniformLocation(waveProg, "uCamPos"),
      uCamAngles: gl.getUniformLocation(waveProg, "uCamAngles"),
      uFocalScale: gl.getUniformLocation(waveProg, "uFocalScale"),
      uCenterYShift: gl.getUniformLocation(waveProg, "uCenterYShift"),
      uHitPos: gl.getUniformLocation(waveProg, "uHitPos"),
      uRipples: gl.getUniformLocation(waveProg, "uRipples[0]"),
    };

    const rippleUniformData = new Float32Array(MAX_RIPPLES * 4);

    let width = 1;
    let height = 1;
    let dpr = 1;
    let pixelW = 1;
    let pixelH = 1;
    let isVisible = true;
    let rafId = 0;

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

    function updateSize() {
      if (!canvas || !gl) return;
      const rect = canvas.getBoundingClientRect();
      width = Math.max(1, rect.width);
      height = Math.max(1, rect.height);
      dpr = Math.min(window.devicePixelRatio || 1, 2);
      pixelW = Math.max(1, Math.round(width * dpr));
      pixelH = Math.max(1, Math.round(height * dpr));
      canvas.width = pixelW;
      canvas.height = pixelH;
      gl.viewport(0, 0, pixelW, pixelH);

      if (width < 768) {
        buildMesh(136, 92);
      } else {
        buildMesh(220, 140);
      }

      if (!pointerActive) {
        pointerScreenX = width * 0.5;
        pointerScreenY = height * 0.6;
      }
    }

    function spawnRipple(x: number, z: number, amp: number) {
      if (ripples.length >= MAX_RIPPLES) {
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
        spawnRipple(smoothHitX, smoothHitZ, 1.15);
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
      if (!isVisible || !gl) {
        rafId = 0;
        return;
      }

      const dt = Math.min(0.05, Math.max(0.001, (now - lastTime) * 0.001));
      lastTime = now;
      if (!prefersReducedMotion) {
        elapsed += dt;
      }

      // Smoothly damp normalized mouse & presence
      const ease = 1 - Math.exp(-dt * 5.2);
      smoothNormX += (targetNormX - smoothNormX) * ease;
      smoothNormY += (targetNormY - smoothNormY) * ease;
      pointerPresence +=
        ((pointerActive ? 1 : 0) - pointerPresence) * (1 - Math.exp(-dt * 4.2));

      // Interactive 3D camera rig
      const camX = smoothNormX * 3.1;
      const camY = 4.65 - smoothNormY * 1.1;
      const camZ = -6.2;

      const pitch = 0.33 + smoothNormY * 0.075;
      const yaw = smoothNormX * 0.14;
      const roll = -smoothNormX * 0.05;

      const cosPitch = Math.cos(pitch);
      const sinPitch = Math.sin(pitch);
      const cosYaw = Math.cos(yaw);
      const sinYaw = Math.sin(yaw);
      const cosRoll = Math.cos(roll);
      const sinRoll = Math.sin(roll);

      const focal = Math.max(width, height) * 0.78;
      const centerX = width * 0.5;
      const centerYFrac = 0.56;
      const centerY = height * centerYFrac;

      // Raycast mouse screen position onto the y = 0 fluid plane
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
        worldMinX * 0.9,
        Math.min(worldMaxX * 0.9, camX + hitT * worldDirX),
      );
      const rawHitZ = Math.max(
        worldMinZ + 1.0,
        Math.min(worldMaxZ - 2.0, camZ + hitT * worldDirZ),
      );

      const hitEase = 1 - Math.exp(-dt * 8.5);
      smoothHitX += (rawHitX - smoothHitX) * hitEase;
      smoothHitZ += (rawHitZ - smoothHitZ) * hitEase;

      // Spawn gentle trailing liquid wakes when cursor glides swiftly
      if (pointerActive && !prefersReducedMotion) {
        const moveDistSq =
          (smoothHitX - lastRippleSpawnX) * (smoothHitX - lastRippleSpawnX) +
          (smoothHitZ - lastRippleSpawnZ) * (smoothHitZ - lastRippleSpawnZ);
        if (moveDistSq > 6.5) {
          spawnRipple(smoothHitX, smoothHitZ, 0.34);
          lastRippleSpawnX = smoothHitX;
          lastRippleSpawnZ = smoothHitZ;
        }
      }

      // Advance active ripples & pack into uniform array
      for (let i = ripples.length - 1; i >= 0; i--) {
        ripples[i].age += dt;
        if (ripples[i].age > 2.8) {
          ripples.splice(i, 1);
        }
      }

      rippleUniformData.fill(0);
      for (let i = 0; i < ripples.length; i++) {
        const rp = ripples[i];
        const base = i * 4;
        rippleUniformData[base] = rp.x;
        rippleUniformData[base + 1] = rp.z;
        rippleUniformData[base + 2] = rp.age;
        rippleUniformData[base + 3] = rp.amp;
      }

      // Project distant horizon center into UV space (0..1, bottom-up) for atmosphere glow
      const hDx = -camX;
      const hDy = -camY;
      const hDz = worldMaxZ - 4.0 - camZ;
      const hx1 = hDx * cosYaw - hDz * sinYaw;
      const hz1 = hDx * sinYaw + hDz * cosYaw;
      const hy2 = hDy * cosPitch + hz1 * sinPitch;
      const hz2 = Math.max(0.5, -hDy * sinPitch + hz1 * cosPitch);
      const hcx = hx1 * cosRoll - hy2 * sinRoll;
      const hcy = hx1 * sinRoll + hy2 * cosRoll;
      const horizonUvX = (centerX + (hcx * focal) / hz2) / width;
      const horizonUvY = 1.0 - (centerY - (hcy * focal) / hz2) / height;

      gl.clearDepth(1.0);
      gl.clear(gl.DEPTH_BUFFER_BIT);

      // Pass 1: Smooth dithered atmosphere background
      gl.disable(gl.DEPTH_TEST);
      gl.depthMask(false);
      gl.useProgram(bgProg);

      gl.uniform2f(bgLoc.uResolution, pixelW, pixelH);
      gl.uniform1f(bgLoc.uTime, elapsed);
      gl.uniform2f(bgLoc.uPointerNorm, smoothNormX, smoothNormY);
      gl.uniform1f(bgLoc.uPointerPresence, pointerPresence);
      gl.uniform2f(bgLoc.uHorizonScreen, horizonUvX, horizonUvY);

      gl.bindBuffer(gl.ARRAY_BUFFER, bgQuadBuf);
      gl.enableVertexAttribArray(bgLoc.aQuadPos);
      gl.vertexAttribPointer(bgLoc.aQuadPos, 2, gl.FLOAT, false, 0, 0);
      gl.drawArrays(gl.TRIANGLES, 0, 3);

      // Pass 2: High-density 3D liquid-silk wave surface with hardware depth occlusion
      gl.enable(gl.DEPTH_TEST);
      gl.depthFunc(gl.LEQUAL);
      gl.depthMask(true);
      gl.useProgram(waveProg);

      const focalScaleX = (2.0 * focal) / width;
      const focalScaleY = (2.0 * focal) / height;
      const centerYShift = (0.5 - centerYFrac) * 2.0;

      gl.uniform2f(waveLoc.uResolution, pixelW, pixelH);
      gl.uniform1f(waveLoc.uTime, elapsed);
      gl.uniform2f(waveLoc.uPointerNorm, smoothNormX, smoothNormY);
      gl.uniform1f(waveLoc.uPointerPresence, pointerPresence);
      gl.uniform2f(waveLoc.uHorizonScreen, horizonUvX, horizonUvY);
      gl.uniform3f(waveLoc.uCamPos, camX, camY, camZ);
      gl.uniform3f(waveLoc.uCamAngles, pitch, yaw, roll);
      gl.uniform2f(waveLoc.uFocalScale, focalScaleX, focalScaleY);
      gl.uniform1f(waveLoc.uCenterYShift, centerYShift);
      gl.uniform2f(waveLoc.uHitPos, smoothHitX, smoothHitZ);
      gl.uniform4fv(waveLoc.uRipples, rippleUniformData);

      gl.bindBuffer(gl.ARRAY_BUFFER, gridVertBuf);
      gl.enableVertexAttribArray(waveLoc.aGridPos);
      gl.vertexAttribPointer(waveLoc.aGridPos, 2, gl.FLOAT, false, 0, 0);
      gl.bindBuffer(gl.ELEMENT_ARRAY_BUFFER, gridIdxBuf);
      gl.drawElements(gl.TRIANGLES, indexCount, gl.UNSIGNED_SHORT, 0);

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
      gl.deleteBuffer(bgQuadBuf);
      gl.deleteBuffer(gridVertBuf);
      gl.deleteBuffer(gridIdxBuf);
      gl.deleteProgram(bgProg);
      gl.deleteProgram(waveProg);
    };
  });
</script>

<canvas
  bind:this={canvas}
  aria-hidden="true"
  class="absolute inset-0 w-full h-full pointer-events-none z-[1]"
></canvas>
