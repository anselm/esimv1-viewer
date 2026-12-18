<script>
  // The land in bioregions on a globe, with the regional model's runs played over them. Measured: the bioregions
  // (One Earth's framework laid on RESOLVE's ecoregions), the people in each today (WorldPop), the states that share
  // each, the state of nature (RESOLVE's classes), today's life expectancy (states' figures, carried by where people
  // live). Computed by the engine: people, years of life, food and cropland per bioregion from 1900 to 2300, in the
  // runs of projects/anselm/world-in-bioregions, read every fifth year and joined by straight lines between.
  import * as THREE from 'three'
  import { OrbitControls } from 'three/examples/jsm/controls/OrbitControls.js'
  import { places } from './config.js'

  // embed: inside a run's page, where the page's own bar moves the year (`cursor`, Unix seconds) and `run` names the run
  let { embed = false, run: fixedRun = null, cursor = null } = $props()

  const q = new URLSearchParams(location.search)
  const FIRST = 1900, LAST = 2295, TODAY = 2020
  let data = $state(null), index = $state(null), run = $state(null), error = $state(null)
  let runId = $state(fixedRun ?? q.get('run') ?? 'base')
  let year = $state(Math.max(FIRST, Math.min(LAST, Number(q.get('y')) || TODAY)))
  let mode = $state(['health', 'life', 'food', 'land', 'nature', 'states'].includes(q.get('show')) ? q.get('show') : 'health')
  let chosen = $state(Number(q.get('r')) || null)
  let playing = $state(false)
  let cards = $state([]), pins = $state(q.get('pins') !== '0'), card = $state(null)   // the collected cases of what people do to living systems, as pins
  let canvas = $state(null), box = $state(null), width = $state(600), ready = $state(0)
  let three = null
  const height = $derived(Math.max(320, Math.min(width, 620)))

  $effect(() => { if (embed && cursor != null) year = Math.max(FIRST, Math.min(LAST, new Date(cursor * 1000).getUTCFullYear())) })
  $effect(() => { if (embed && fixedRun) runId = fixedRun })
  $effect(() => {
    Promise.all([`${places.world}/bioregions.json`, `${places.world}/places.json`].map((u) => fetch(u).then((r) => r.json())))
      .then(([b, l]) => { data = b; index = l }).catch((e) => { error = e.message })
    fetch(`${places.world}/world.json`).then((r) => (r.ok ? r.json() : null)).then((w) => { cards = w?.cards.filter((c) => !c.global) ?? [] }).catch(() => {})
  })
  $effect(() => {
    const id = runId
    fetch(`${places.world}/places-${id}.json`).then((r) => r.json()).then((r) => { if (id === runId) run = r }).catch((e) => { error = e.message })
  })
  $effect(() => {
    if (embed) return
    const p = new URLSearchParams()
    if (runId !== 'base') p.set('run', runId)
    if (year !== TODAY) p.set('y', year)
    if (mode !== 'health') p.set('show', mode)
    if (chosen) p.set('r', chosen)
    if (!pins) p.set('pins', '0')
    const s = p.toString(); history.replaceState(null, '', location.pathname + (s ? '?' + s : ''))
  })
  $effect(() => {
    if (!playing) return
    const id = setInterval(() => { if (year >= LAST) playing = false; else year += 1 }, 110)
    return () => clearInterval(id)
  })

  const byId = $derived(data ? Object.fromEntries(data.regions.map((r) => [r.id, r])) : {})
  const region = $derived(chosen ? byId[chosen] ?? null : null)
  const col = $derived(run ? Object.fromEntries(run.ids.map((id, k) => [id, k])) : {})
  const timed = $derived(mode === 'health' || mode === 'life' || mode === 'food' || mode === 'land')
  // a bioregion's value in a year: the run's five-year steps joined by straight lines
  function at(what, r, y = year) {
    if (what === 'health' && !run?.health) return null
    if (!run || !r || col[r.id] == null) return null
    const x = Math.max(0, Math.min(run.years.length - 1, (y - run.years[0]) / 5)), k = Math.min(run.years.length - 2, Math.floor(x)), f = x - k
    const a = run[what][k][col[r.id]], b = run[what][k + 1][col[r.id]]
    return a == null || b == null ? null : a + (b - a) * f
  }
  const lifeAt = (r, y = year) => { const n = at('people', r, y); return n != null && n >= 1000 ? at('life', r, y) : null }
  const wi = $derived(Math.max(0, Math.min(399, year - FIRST)))

  const VIRIDIS = [[68, 1, 84], [59, 82, 139], [33, 145, 140], [94, 201, 98], [253, 231, 37]]
  const NATURE = { 1: [26, 127, 90], 2: [127, 191, 123], 3: [230, 196, 92], 4: [192, 96, 58] }
  const NATURE_WORDS = { 1: 'half or more is protected', 2: 'could reach half protected', 3: 'could recover', 4: 'imperiled' }
  const ramp = (stops, t) => { const x = Math.max(0, Math.min(0.9999, t)) * (stops.length - 1), k = Math.floor(x), f = x - k; return stops[k].map((v, j) => Math.round(v + (stops[k + 1][j] - v) * f)) }
  const LIFE_LO = 30, LIFE_HI = 85
  const css = (c) => `rgb(${c[0]},${c[1]},${c[2]})`
  const HEALTH = [[110, 40, 24], [190, 110, 50], [226, 200, 120], [130, 185, 115], [22, 110, 70]]
  // a case in this run at the year shown: its level is how intact the stock it draws on is in its bioregion
  function caseAt(c, y = year) {
    const k = run?.cases?.[c.id]; if (!k) return null
    const x = Math.max(0, Math.min(run.years.length - 1, (y - run.years[0]) / 5)), i = Math.min(run.years.length - 2, Math.floor(x)), f = x - i
    const until = k.from + k.years, stopped = k.lever_at != null && y >= k.lever_at && k.lever_at < until
    return { ...k, level: k.level[i] + (k.level[i + 1] - k.level[i]) * f, state: y < k.from ? 'ahead' : k.loss < 0 ? 'mending' : stopped ? 'stopped' : y < until ? 'running' : 'done' }
  }
  const PIN = { ahead: 0xb9c0c8, running: 0xe2622b, done: 0x7a2418, stopped: 0x2f8f6a, mending: 0x2f8f6a, none: 0x8a9098 }
  const PIN_WORDS = { ahead: 'has not begun', running: 'is under way', done: 'has run its course', stopped: 'was stopped', mending: 'is mending the land' }
  const STOCK_WORDS = { soil: 'soil', water: 'water', forest: 'forest', sea: 'life of its waters', wildlife: 'wildlife', clean: 'freedom from poison' }
  function colourOf(r) {
    if (mode === 'health') { const v = at('health', r); return v == null ? null : ramp(HEALTH, (v - 0.3) / 0.7) }
    if (mode === 'nature') return NATURE[Math.max(1, Math.min(4, Math.round(r.nature)))]
    if (mode === 'food') { const n = at('people', r), v = at('food', r); return n == null || n < 1000 ? null : ramp([[122, 28, 28], [214, 120, 60], [236, 226, 190], [120, 180, 150], [20, 110, 100]], v / 230 / 4) }
    if (mode === 'land') { const v = at('crop', r); return v == null ? null : ramp([[96, 50, 20], [176, 110, 40], [222, 196, 110], [120, 180, 110], [22, 110, 70]], 1 - v / 0.6) }
    if (mode === 'states') { const top = r.countries[0]; return r.people > 0 && top ? ramp([[236, 240, 240], [14, 154, 166], [10, 60, 80]], (1 - top.people / r.people) / 0.75) : null }
    const v = lifeAt(r); return v == null ? null : ramp(VIRIDIS, (v - LIFE_LO) / (LIFE_HI - LIFE_LO))
  }

  function xyz(lat, lon, r = 1) {
    const phi = ((90 - lat) * Math.PI) / 180, theta = ((lon + 180) * Math.PI) / 180
    return new THREE.Vector3(-r * Math.sin(phi) * Math.cos(theta), r * Math.cos(phi), r * Math.sin(phi) * Math.sin(theta))
  }

  $effect(() => {
    if (!box) return
    const ro = new ResizeObserver(() => { width = box.clientWidth })
    ro.observe(box); width = box.clientWidth
    return () => ro.disconnect()
  })

  $effect(() => {
    if (!canvas || !data) return
    const dark = matchMedia('(prefers-color-scheme: dark)').matches
    const renderer = new THREE.WebGLRenderer({ canvas, antialias: true, alpha: true })
    renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 2))
    const scene = new THREE.Scene(), camera = new THREE.PerspectiveCamera(36, 1, 0.05, 50)
    const start = byId[chosen]?.at ?? [20, 60]
    camera.position.copy(xyz(start[0] * 0.7, start[1], 3.4))
    const [W, H] = data.grid
    const lut = new THREE.DataTexture(new Uint8Array(1024 * 4), 1024, 1, THREE.RGBAFormat); lut.magFilter = lut.minFilter = THREE.NearestFilter
    const uniforms = { ids: { value: null }, lut: { value: lut }, texel: { value: new THREE.Vector2(1 / W, 1 / H) }, sel: { value: 0 }, has: { value: 0 },
      sea: { value: new THREE.Color(dark ? 0x12161b : 0xdfe8f0) }, ink: { value: new THREE.Color(dark ? 0xffffff : 0x111111) }, edge: { value: new THREE.Color(dark ? 0xf2fffc : 0x08302d) } }
    const material = new THREE.ShaderMaterial({ uniforms,
      vertexShader: 'varying vec2 vUv; varying float vFace; void main(){ vUv = uv; vec4 p = modelViewMatrix * vec4(position, 1.0); vFace = max(dot(normalize(normalMatrix * normal), normalize(-p.xyz)), 0.0); gl_Position = projectionMatrix * p; }',
      fragmentShader: `uniform sampler2D ids, lut; uniform vec2 texel; uniform float sel, has; uniform vec3 sea, ink, edge; varying vec2 vUv; varying float vFace;
        float idAt(vec2 uv){ vec4 c = texture2D(ids, uv); return floor(c.r * 255.0 + 0.5) + floor(c.g * 255.0 + 0.5) * 256.0; }
        void main(){
          if (has < 0.5) { gl_FragColor = vec4(sea, 1.0); return; }
          float id = idAt(vUv), a = idAt(vUv + vec2(texel.x, 0.0)), b = idAt(vUv + vec2(0.0, texel.y)), c = idAt(vUv - vec2(texel.x, 0.0)), d = idAt(vUv - vec2(0.0, texel.y));
          vec3 col = id < 0.5 ? sea : texture2D(lut, vec2((id + 0.5) / 1024.0, 0.5)).rgb;
          if (id > 0.5 && ((a != id && a > 0.5) || (b != id && b > 0.5) || (c != id && c > 0.5) || (d != id && d > 0.5))) col = mix(col, edge, 0.8);
          if (sel > 0.5) {
            bool me = abs(id - sel) < 0.5;
            bool rim = (abs(a - sel) < 0.5) != me || (abs(b - sel) < 0.5) != me || (abs(c - sel) < 0.5) != me || (abs(d - sel) < 0.5) != me;
            if (rim) col = ink; else if (!me && id > 0.5) col = mix(col, sea, 0.35);
          }
          gl_FragColor = vec4(col * (0.80 + 0.20 * vFace), 1.0);
        }` })
    scene.add(new THREE.Mesh(new THREE.SphereGeometry(1, 128, 96), material))

    // the bioregion of every tenth of a degree: the picture's red and green are the id
    const img = new Image(); let pixels = null
    img.onload = () => {
      if (!three) return
      const tex = new THREE.Texture(img); tex.magFilter = tex.minFilter = THREE.NearestFilter; tex.generateMipmaps = false; tex.colorSpace = THREE.NoColorSpace; tex.needsUpdate = true
      uniforms.ids.value = tex; uniforms.has.value = 1
      const cv = document.createElement('canvas'); cv.width = W; cv.height = H
      const ctx = cv.getContext('2d', { willReadFrequently: true }); ctx.drawImage(img, 0, 0); pixels = ctx
      ready = Date.now()
    }
    img.src = `${places.world}/bioregions.png`

    // the states, as thin lines over the bioregions
    fetch(places.countryOutlines).then((r) => (r.ok ? r.json() : null)).then((rings) => {
      if (!rings || !three) return
      const seg = []
      for (const list of Object.values(rings)) for (const ring of list) for (let k = 0; k + 1 < ring.length; k++) {
        const a = xyz(ring[k][1], ring[k][0], 1.0015), b = xyz(ring[k + 1][1], ring[k + 1][0], 1.0015); seg.push(a.x, a.y, a.z, b.x, b.y, b.z)
      }
      scene.add(new THREE.LineSegments(new THREE.BufferGeometry().setAttribute('position', new THREE.Float32BufferAttribute(seg, 3)), new THREE.LineBasicMaterial({ color: dark ? 0xffffff : 0x000000, transparent: true, opacity: 0.28 })))
    }).catch(() => {})

    const controls = new OrbitControls(camera, canvas)
    controls.enableDamping = true; controls.enablePan = false; controls.minDistance = 1.25; controls.maxDistance = 6; controls.rotateSpeed = 0.6
    controls.autoRotate = !chosen; controls.autoRotateSpeed = 0.3
    const raycaster = new THREE.Raycaster(); let down = null
    const pinGroup = new THREE.Group(); scene.add(pinGroup)
    const nearCard = (ev, r) => {            // the pin under the pointer, if one is within a fingertip and on the near side
      let best = null, bd = 14
      for (const c of pinGroup.visible ? cards : []) {
        const w = xyz(c.at[0], c.at[1], 1.06); if (w.dot(camera.position) < 1) continue
        const v = w.clone().project(camera), d = Math.hypot((v.x + 1) / 2 * r.width - (ev.clientX - r.left), (1 - v.y) / 2 * r.height - (ev.clientY - r.top))
        if (d < bd) { bd = d; best = c }
      }
      return best
    }
    const onDown = (ev) => { controls.autoRotate = false; down = [ev.clientX, ev.clientY] }
    const onUp = (ev) => {
      if (!down || !pixels || Math.hypot(ev.clientX - down[0], ev.clientY - down[1]) > 5) return
      const r = canvas.getBoundingClientRect()
      const pin = nearCard(ev, r); if (pin) { card = pin; chosen = null; return }
      card = null
      raycaster.setFromCamera(new THREE.Vector2(((ev.clientX - r.left) / r.width) * 2 - 1, -((ev.clientY - r.top) / r.height) * 2 + 1), camera)
      const hit = raycaster.intersectObject(scene.children[0])[0]
      if (!hit) { chosen = null; return }
      const px = pixels.getImageData(Math.min(W - 1, Math.floor(hit.uv.x * W)), Math.min(H - 1, Math.floor((1 - hit.uv.y) * H)), 1, 1).data
      chosen = px[0] + px[1] * 256 || null
    }
    canvas.addEventListener('pointerdown', onDown); canvas.addEventListener('pointerup', onUp)
    three = { renderer, camera, controls, lut, uniforms, pinGroup, want: null }
    let raf
    const tick = () => {
      raf = requestAnimationFrame(tick)
      if (three.want) { const to = three.want.clone().multiplyScalar(camera.position.length()); camera.position.lerp(to, 0.08).setLength(to.length()); if (camera.position.distanceTo(to) < 0.01) three.want = null }
      controls.update(); renderer.render(scene, camera)
    }
    tick()
    return () => { cancelAnimationFrame(raf); canvas.removeEventListener('pointerdown', onDown); canvas.removeEventListener('pointerup', onUp); controls.dispose(); renderer.dispose(); three = null }
  })

  $effect(() => {
    void ready
    if (!three) return
    three.renderer.setSize(width, height, false); three.camera.aspect = width / height; three.camera.updateProjectionMatrix()
  })
  $effect(() => {                         // the pins: a stalk and a head per case, grey for history and orange for what is still going on
    void ready; const list = cards, on = pins; void run; void year
    if (!three) return
    const g = three.pinGroup; g.clear(); g.visible = on
    const seg = []
    for (const c of list) {
      const a = xyz(c.at[0], c.at[1], 1.0), b = xyz(c.at[0], c.at[1], 1.06); seg.push(a.x, a.y, a.z, b.x, b.y, b.z)
      const head = new THREE.Mesh(new THREE.SphereGeometry(0.011, 10, 8), new THREE.MeshBasicMaterial({ color: c.id === card?.id ? 0xffffff : PIN[caseAt(c)?.state ?? 'none'] })); head.position.copy(b); g.add(head)
    }
    g.add(new THREE.LineSegments(new THREE.BufferGeometry().setAttribute('position', new THREE.Float32BufferAttribute(seg, 3)), new THREE.LineBasicMaterial({ color: 0xe2622b, transparent: true, opacity: 0.8 })))
  })
  $effect(() => {                         // the colours of the year, one per bioregion
    void ready; void year; void mode; void run
    if (!three || !data) return
    const dark = matchMedia('(prefers-color-scheme: dark)').matches, none = dark ? [58, 62, 68] : [200, 204, 208], px = three.lut.image.data
    for (const r of data.regions) { const c = colourOf(r) ?? none; px.set([c[0], c[1], c[2], 255], r.id * 4) }
    three.lut.needsUpdate = true
  })
  $effect(() => {
    void ready
    if (!three) return
    three.uniforms.sel.value = chosen ?? 0
    if (region) { three.want = xyz(region.at[0], region.at[1]).normalize(); three.controls.autoRotate = false }
  })

  const big = (n) => (n >= 1e9 ? (n / 1e9).toFixed(2) + ' billion' : n >= 1e6 ? (n / 1e6).toFixed(n >= 1e7 ? 0 : 1) + ' million' : n >= 1e3 ? Math.round(n / 1e3) + ' thousand' : String(Math.round(n)))
  const said = $derived(run ? run.said.filter((s) => s[0] <= year).slice(-3).reverse() : [])
  const ranked = $derived.by(() => {
    if (!data || !run) return []
    return data.regions.filter((r) => at('people', r, TODAY) > 2e7).map((r) => ({ r, now: lifeAt(r), today: lifeAt(r, TODAY), people: at('people', r) })).filter((x) => x.now != null && x.today != null).sort((a, b) => (a.now - a.today) - (b.now - b.today))
  })
  const spark = $derived.by(() => {
    if (!region || !run || lifeAt(region, TODAY) == null) return null
    const X = (y) => ((y - FIRST) / (LAST - FIRST)) * 280, top = Math.max(...run.years.map((y) => at('people', region, y) ?? 0), 1)
    const line = (f) => run.years.map((y, k) => `${k ? 'L' : 'M'}${X(y).toFixed(1)},${f(y).toFixed(1)}`).join('')
    return { life: line((y) => 70 - (((at('life', region, y) ?? 20) - 20) / 70) * 70), people: line((y) => 70 - ((at('people', region, y) ?? 0) / top) * 66), x: X(year), today: X(TODAY) }
  })
  const pc = (v) => (v == null ? 'no figure' : Math.round(v * 100) + '%')
</script>

{#if !embed}
<h1 class="text-xl font-medium">The land in bioregions</h1>
<p class="mt-1 max-w-3xl text-sm muted">The coloured patches are {data?.regions.length ?? ''} bioregions: stretches of land that share a climate and a kind of living cover. The strong lines are their edges and the faint lines are states. People live and farm in the first; industry, health services and the trade in food belong to the second. Move the year from 1900 to 2300 to watch one run of a model of both, and tap a patch for its numbers. Everything after 2020 is the model running on from its assumptions, not a forecast.</p>
{/if}

{#if error}<p class="mt-6 text-sm text-leak">{error}</p>{/if}

<div class="mt-4 grid gap-6 lg:grid-cols-[minmax(0,3fr)_minmax(0,2fr)]">
  <div>
    <div bind:this={box} class="relative select-none overflow-hidden">
      <canvas bind:this={canvas} style="width:100%;height:{height}px;touch-action:none" aria-label="A globe of the land in bioregions, with the outlines of states"></canvas>
    </div>

    <div class="mt-2 flex flex-wrap items-center gap-1.5 text-xs">
      <span class="label mr-1">colour by</span>
      {#each [['health', 'health of the land'], ['land', 'land left unfarmed'], ['life', 'years of life'], ['food', 'food'], ['nature', 'state of nature today'], ['states', 'states that share it']] as [id, words]}
        <button class="rounded-[3px] border px-2 py-0.5 {mode === id ? 'border-brand text-brand' : 'border-neutral-300 hover:border-brand dark:border-neutral-700'}" onclick={() => (mode = id)}>{words}</button>
      {/each}
      {#if cards.length}<label class="ml-2 flex items-center gap-1"><input type="checkbox" bind:checked={pins} class="accent-[var(--color-brand)]" /> pins: {cards.length} things people do to living systems</label>
        {#if pins && run?.cases}<span class="flex flex-wrap items-center gap-x-2 muted">{#each [['ahead', 'not begun'], ['running', 'under way'], ['done', 'run its course'], ['stopped', 'stopped or mending'], ['none', 'not played by the model']] as [k, w]}<span class="flex items-center gap-1"><span class="block h-2 w-2 rounded-full" style="background:#{PIN[k].toString(16).padStart(6, '0')}"></span>{w}</span>{/each}</span>{/if}{/if}
    </div>
    <div class="mt-2 flex flex-wrap items-center gap-x-3 gap-y-1 text-xs">
      {#if mode === 'health'}
        <span class="flex items-center gap-1"><span class="muted">spent</span><span class="block h-2 w-40 rounded-[2px]" style="background:linear-gradient(to right,{HEALTH.map(css).join(',')})"></span><span class="muted">intact: its soil, water, forest, waters' life, wildlife, freedom from poison and unfarmed land, as this run has them</span></span>
      {:else if mode === 'life'}
        <span class="flex items-center gap-1"><span class="muted">a life of</span><span class="mono">{LIFE_LO}</span><span class="block h-2 w-40 rounded-[2px]" style="background:linear-gradient(to right,{VIRIDIS.map(css).join(',')})"></span><span class="mono">{LIFE_HI} years</span></span>
      {:else if mode === 'food'}
        <span class="flex items-center gap-1"><span class="muted">none</span><span class="block h-2 w-40 rounded-[2px]" style="background:linear-gradient(to right,rgb(122,28,28),rgb(214,120,60) 25%,rgb(236,226,190) 50%,rgb(120,180,150) 75%,rgb(20,110,100))"></span><span class="muted">four times what a person needs; the need is a quarter of the way along</span></span>
      {:else if mode === 'land'}
        <span class="flex items-center gap-1"><span class="muted">three fifths of the land under crops</span><span class="block h-2 w-40 rounded-[2px]" style="background:linear-gradient(to right,rgb(96,50,20),rgb(176,110,40),rgb(222,196,110),rgb(120,180,110),rgb(22,110,70))"></span><span class="muted">no crops. Cropland is the only harm to a bioregion this model has</span></span>
      {:else if mode === 'nature'}
        {#each [1, 2, 3, 4] as k}<span class="flex items-center gap-1"><span class="block h-2 w-3 rounded-[2px]" style="background:{css(NATURE[k])}"></span>{NATURE_WORDS[k]}</span>{/each}
      {:else}
        <span class="flex items-center gap-1"><span class="muted">one state holds nearly everyone</span><span class="block h-2 w-32 rounded-[2px]" style="background:linear-gradient(to right,rgb(236,240,240),rgb(14,154,166),rgb(10,60,80))"></span><span class="muted">no state holds more than a quarter</span></span>
      {/if}
      {#if timed}<span class="flex items-center gap-1"><span class="block h-2 w-3 rounded-[2px] bg-neutral-300 dark:bg-neutral-600"></span><span class="muted">nobody, or no figure</span></span>{/if}
    </div>

    {#if timed && !embed}
      <div class="mt-3 flex flex-wrap items-center gap-x-3 gap-y-2 text-sm">
        <button class="rounded-[3px] border border-neutral-300 px-2 py-0.5 hover:border-brand hover:text-brand dark:border-neutral-700" onclick={() => { if (year >= LAST) year = FIRST; playing = !playing }}>{playing ? 'pause' : 'play'}</button>
        <span class="mono text-lg">{year}</span>
        <input class="min-w-40 flex-1 accent-[var(--color-brand)]" type="range" min={FIRST} max={LAST} bind:value={year} aria-label="year" />
      </div>
      <div class="mt-2 flex flex-wrap gap-1.5 text-xs">
        {#each index?.runs ?? [] as r}
          <button class="rounded-[3px] border px-2 py-0.5 text-left {r.id === runId ? 'border-brand text-brand' : 'border-neutral-300 hover:border-brand dark:border-neutral-700'}" onclick={() => (runId = r.id)}>{r.title}</button>
        {/each}
      </div>
    {/if}
    {#if timed}
      {#if run && !embed}
        <p class="mt-2 text-sm">
          <span class="muted">In {year}, in the run</span> <a class="text-brand hover:underline" href={run.run}>{run.id}</a><span class="muted">, the world has</span>
          <span class="mono">{big(run.world.people[wi])}</span> <span class="muted">people living</span> <span class="mono">{Math.round(run.world.life[wi])}</span> <span class="muted">years,</span>
          <span class="mono">{big(run.world.short[wi])}</span> <span class="muted">of them where there is less food than a person needs, and</span>
          <span class="mono">{Math.round(run.world.resources[wi] * 100)}%</span> <span class="muted">of its resources left.</span>
        </p>
        {#each said as s, k}<p class="mt-1 text-sm {k ? 'muted' : ''}">{s[1]}</p>{/each}
      {:else if embed}<p class="mt-2 text-xs muted">The year shown is {year}, moved by the bar above. Drag the globe to turn it and tap a bioregion for its numbers.</p>
      {/if}
    {/if}
  </div>

  <div class="min-w-0">
    {#if card}
      <div class="label">{card.region} · {card.where}{card.past ? ' · history' : ''}</div>
      <h2 class="text-lg font-medium">{card.title}</h2>
      <p class="mt-1 text-sm">{card.action}.</p>
      <p class="mt-2 text-sm muted">What follows: {card.chain.join(', then ')}.</p>
      <p class="mt-2 text-sm"><span class="label">a lever</span> {card.lever}</p>
      {#if caseAt(card)}
        {@const k = caseAt(card)}
        <div class="mt-3 border-t border-neutral-200 pt-2 dark:border-neutral-800">
          <div class="label">In this run, in {year}</div>
          <p class="mt-1 text-sm">It {PIN_WORDS[k.state]}. The model plays it from {k.from} for {k.years} years, {k.loss < 0 ? 'restoring' : 'taking'} {Math.round(Math.abs(k.loss) * 100)}% of the {STOCK_WORDS[k.stock]} of <button class="text-brand hover:underline" onclick={() => { chosen = k.bioregion; card = null }}>{byId[k.bioregion]?.name}</button>{k.lever_at != null ? `, with its lever pulled in ${k.lever_at}` : ''}.</p>
          <p class="mt-1"><span class="mono text-2xl">{Math.round(k.level * 100)}%</span> <span class="text-xs muted">of that bioregion's {STOCK_WORDS[k.stock]} is intact in {year}</span></p>
          <svg viewBox="0 0 280 44" class="mt-1 block w-full max-w-sm" role="img" aria-label="The stock over the run">
            <path d={run.years.map((y, j) => `${j ? 'L' : 'M'}${(280 * (y - FIRST) / (LAST - FIRST)).toFixed(1)},${(42 - 40 * run.cases[card.id].level[j]).toFixed(1)}`).join('')} fill="none" stroke="var(--color-brand)" stroke-width="1.5" />
            <line x1={280 * (year - FIRST) / (LAST - FIRST)} x2={280 * (year - FIRST) / (LAST - FIRST)} y1="0" y2="44" stroke="var(--color-brand)" stroke-opacity="0.6" />
          </svg>
          <p class="text-xs muted">1900 to 2295, intact at the top. {k.stock === 'soil' || k.stock === 'water' ? 'Lost soil and water lower the harvest of the cropland there, so this case reaches the people the bioregion feeds.' : 'In this model only soil and water reach people, through the harvest; this stock changes the health of the land and nothing else.'} The start, the duration and the size are guesses made from memory.</p>
        </div>
      {:else if run?.cases}
        <p class="mt-3 text-sm muted">The model does not play this case. It is driven by warming, which this model lacks, or it lies far from any bioregion.</p>
      {/if}
      <p class="mt-2 text-xs muted">The case itself is written from memory and unchecked. <a class="text-brand hover:underline" href="/world?card={card.id}">Its people and its chain of consequences, played over the years</a>.</p>
      <button class="mt-2 text-xs text-brand hover:underline" onclick={() => (card = null)}>← all bioregions</button>
    {:else if region}
      <div class="label">{region.code ? region.code + ' · ' : ''}{region.subrealm ?? region.realm} · {region.biome}</div>
      <h2 class="text-lg font-medium">{region.name}</h2>
      <p class="text-sm muted">{big(region.area_km2)} square kilometres, {region.ecoregions} ecoregion{region.ecoregions === 1 ? '' : 's'}{region.ecoregions > 1 ? `, the largest ${region.largest.slice(0, 2).join(' and ')}` : ''}. Counted here in 2020: {big(region.people)} people.</p>

      {#if run && at('people', region) != null}
        {#if run.health}
          <p class="mt-3"><span class="mono text-2xl">{Math.round(at('health', region) * 100)}%</span> <span class="text-xs muted">health of the land in {year}, in this run</span></p>
          {#each cards.filter((c) => run.cases?.[c.id]?.bioregion === region.id) as c}
            <button class="mr-1 mt-1 rounded-[3px] border border-neutral-300 px-1.5 text-xs hover:border-brand hover:text-brand dark:border-neutral-700" onclick={() => (card = c)}><span class="mr-1 inline-block h-2 w-2 rounded-full" style="background:#{PIN[caseAt(c).state].toString(16).padStart(6, '0')}"></span>{c.title}</button>
          {/each}
        {/if}
        <div class="mt-3 grid grid-cols-2 gap-x-3 gap-y-2">
          <div><span class="mono block text-2xl">{big(at('people', region))}</span><span class="block text-xs muted">people here in {year}, in this run</span></div>
          <div><span class="mono block text-2xl">{lifeAt(region) == null ? '–' : Math.round(lifeAt(region))}</span><span class="block text-xs muted">years of life{region.life != null ? ` (its states report ${Math.round(region.life)} today)` : ''}</span></div>
          <div><span class="mono block text-2xl">{lifeAt(region) == null ? '–' : pc(at('food', region) / 230)}</span><span class="block text-xs muted">of the food a person needs, after trade</span></div>
          <div><span class="mono block text-2xl">{pc(at('crop', region))}</span><span class="block text-xs muted">of its land under crops{at('left', region) != null ? `; ${pc(at('left', region))} of its farmable land not yet converted` : ''}</span></div>
        </div>
        {#if spark}
          <svg viewBox="0 0 280 74" class="mt-2 block w-full max-w-sm" role="img" aria-label="People and years of life in this bioregion from 1900 to 2295 in this run">
            <line x1={spark.today} x2={spark.today} y1="0" y2="70" stroke="currentColor" stroke-opacity="0.25" stroke-dasharray="2 3" />
            <path d={spark.people} fill="none" stroke="currentColor" stroke-opacity="0.45" stroke-width="1" />
            <path d={spark.life} fill="none" stroke="var(--color-brand)" stroke-width="1.5" />
            <line x1={spark.x} x2={spark.x} y1="0" y2="70" stroke="var(--color-brand)" stroke-opacity="0.6" />
          </svg>
          <p class="text-xs muted">1900 to 2295: years of life in colour, people in grey (each to its own scale). The dashed line is 2020.</p>
        {/if}
      {/if}

      <div class="mt-4 label">The states that share it, by people</div>
      <div class="mt-1 space-y-1">
        {#each region.countries.filter((c) => c.people > 0) as c}
          <div class="grid grid-cols-[minmax(0,9rem)_1fr_auto] items-center gap-2 text-sm">
            <span class="truncate">{c.name}</span>
            <span class="block h-1.5 rounded-[2px] bg-neutral-200 dark:bg-neutral-800"><span class="block h-1.5 rounded-[2px] bg-brand" style="width:{Math.max(1, (c.people / region.people) * 100)}%"></span></span>
            <span class="mono text-xs tabular-nums">{Math.round((c.people / region.people) * 100)}%</span>
          </div>
        {/each}
      </div>
      <p class="mt-3 text-sm"><span class="label">nature today</span> <span class="ml-1 inline-block h-2 w-3 rounded-[2px] align-middle" style="background:{css(NATURE[Math.max(1, Math.min(4, Math.round(region.nature)))])}"></span> {NATURE_WORDS[Math.max(1, Math.min(4, Math.round(region.nature)))]} <span class="muted">(the ecoregion map's own class, averaged by area: {region.nature.toFixed(1)} on a scale from 1, half protected, to 4, imperiled)</span></p>
      <p class="mt-2 text-xs muted">In this model the people of one state share its food, its health services and its death rate wherever in the state they live. So this bioregion's years of life are the average over the states above, and its land is worked by all of them.</p>
      {#if region.url}<p class="mt-1 text-xs"><a class="text-brand hover:underline" href={region.url} rel="noopener">One Earth's page for this bioregion</a></p>{/if}
      <button class="mt-2 text-xs text-brand hover:underline" onclick={() => (chosen = null)}>← all bioregions</button>
    {:else if data}
      {#if mode === 'health' && run?.health}
        <div class="label">The land in worst health in {year}, in this run</div>
        <p class="mt-1 text-xs muted">Each row is a bioregion and how intact its living systems are, out of 100. A bioregion is only as damaged as the cases the model plays there and the land it farms, so one with no pin is not known to be well.</p>
        <div class="mt-2 space-y-1">
          {#each data.regions.map((r) => ({ r, h: at('health', r) })).filter((x) => x.h != null).sort((a, b) => a.h - b.h).slice(0, 12) as row}
            <button class="grid w-full grid-cols-[1fr_auto] items-baseline gap-2 text-left text-sm hover:text-brand" onclick={() => (chosen = row.r.id)}>
              <span class="truncate">{row.r.name}</span><span class="mono tabular-nums">{Math.round(row.h * 100)}</span>
            </button>
          {/each}
        </div>
      {:else if timed && ranked.length}
        <div class="label">How long people live, 2020 and {year}, in this run</div>
        <p class="mt-1 text-xs muted">Each row is a bioregion: the people living there in {year}, then the years an average person lives, in 2020 and in {year}. Shown are the seven large bioregions (over 20 million people in 2020) where that falls most and the three where it falls least.</p>
        <div class="mt-2 grid grid-cols-[1fr_auto_auto] gap-2 text-[11px] muted"><span>bioregion</span><span>people in {year}</span><span class="w-28 text-right">years of life: 2020 → {year}</span></div>
        <div class="mt-1 space-y-1">
          {#each [...ranked.slice(0, 7), ...ranked.slice(-3)] as row, k}
            {#if k === 7}<div class="h-2"></div>{/if}
            <button class="grid w-full grid-cols-[1fr_auto_auto] items-baseline gap-2 text-left text-sm hover:text-brand" onclick={() => (chosen = row.r.id)}>
              <span class="truncate">{row.r.name}</span>
              <span class="mono text-xs muted tabular-nums">{big(row.people)}</span>
              <span class="mono w-28 text-right tabular-nums">{Math.round(row.today)} → {Math.round(row.now)} yrs</span>
            </button>
          {/each}
        </div>
      {:else}
        <div class="label">The most crowded bioregions in 2020</div>
        <div class="mt-2 space-y-1">
          {#each [...data.regions].sort((a, b) => b.people - a.people).slice(0, 10) as r}
            <button class="grid w-full grid-cols-[1fr_auto] items-baseline gap-2 text-left text-sm hover:text-brand" onclick={() => (chosen = r.id)}>
              <span class="truncate">{r.name}</span><span class="mono text-xs tabular-nums">{big(r.people)} · {r.countries.filter((c) => c.people > 0.05 * r.people).length} state{r.countries.filter((c) => c.people > 0.05 * r.people).length === 1 ? '' : 's'}</span>
            </button>
          {/each}
        </div>
      {/if}
      {#if !embed}
      <p class="mt-4 text-xs muted">What is measured. The bioregions are One Earth's framework, laid on the RESOLVE ecoregion map. The people of 2020 are WorldPop's count. The state of nature is the ecoregion map's own class. Each state's people, cropland and income in 1900 and its record since are from Our World in Data (HYDE, the Maddison Project, the UN).</p>
      <p class="mt-2 text-xs muted">What is computed. The years, people, food and cropland over time come from the simulator's run <a class="text-brand hover:underline" href="/anselm/world-in-bioregions">The world in bioregions and states</a>: the forms of the 1972 world model, applied to each state, with farmland kept by bioregion and food traded across borders. Its constants were fitted to the record up to 2020.{#if index?.check_2020}{" "}In 2020 the base run has {big(index.check_2020.people_world_model)} people where {big(index.check_2020.people_world_record)} were counted, and its years of life are {index.check_2020.life_rms} years off for the average person, state by state.{/if}</p>
      <p class="mt-2 text-xs muted">What it cannot show. Nobody migrates. Only food is traded. There is no climate, no money and no government that can fail. Where the cropland of 1900 lay inside a state is a proxy, not a map. The record fits several assumptions about resources almost equally well, and they part after 2020: try the other runs.</p>
      <p class="mt-2 text-xs muted">Sources: {data.source}</p>
      {/if}
    {/if}
  </div>
</div>
