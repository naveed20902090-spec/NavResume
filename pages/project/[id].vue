<template>
  <main class="frame">
    <FooterNav
      placement="top"
      :current="currentIndex"
      :total="total"
      :year="String(new Date().getFullYear())"
      :showBack="true"
      @back="navigateTo('/')"
      @listing="navigateTo('/')"
      @jump="jumpTo"
    />

    <HeaderNav
      @home="navigateTo('/')"
      @work="navigateTo('/work')"
      @services="navigateTo('/services')"
      @about="navigateTo('/about')"
      @contact="navigateTo('/contact')"
    />

    <section class="body">
      <div class="k dim2" data-reveal>{{ project.badge.toUpperCase() }} • {{ project.category.toUpperCase() }}</div>
      <div class="k title" data-reveal>( {{ project.title.toUpperCase() }} )</div>

      <div class="topBar" data-reveal>
        <div class="k dim2">( {{ currentIndex + 1 }} / {{ total }} )</div>
        <div class="topControls">
          <button class="k dim2 ctl" @click="onUserToggleAudio">( • {{ audioLabel.toUpperCase() }} )</button>
        </div>
      </div>
      <ScrambledText class="p lead" data-reveal :text="project.desc" :radius="40" :duration="1" :speed="1" scramble-chars="xX" />

      <div class="factStrip" data-reveal>
        <span v-for="fact in projectFacts" :key="fact" class="k dim2 factChip">{{ fact }}</span>
      </div>

      <div class="player" data-reveal>
        <button class="switch left" @click="goPrev" :aria-label="'Previous project'">( ‹ )</button>
        <button class="switch right" @click="goNext" :aria-label="'Next project'">( › )</button>

        <div class="ratio" :class="{ portrait: project.format === 'vertical' }">
          <div v-if="playerRequested" class="playerMount">
            <div ref="playerEl" class="iframe" :class="{ active: playerReady }" aria-label="YouTube player"></div>
          </div>

          <div v-if="!playerReady" class="videoPoster">
            <img :src="project.media.src" :alt="project.media.alt" loading="lazy" decoding="async" fetchpriority="low" />
            <div class="posterShade" aria-hidden="true"></div>
            <div class="posterAction">
              <button class="loadVideo" type="button" :disabled="playerLoading" @click="mountPlayer">
                {{ playerLoading ? '( LOADING PLAYER )' : playerError ? '( RETRY VIDEO )' : '( LOAD VIDEO )' }}
              </button>
              <p v-if="playerError" class="playerHint error" role="alert">Could not load the video. Check your connection and try again.</p>
              <p v-else class="playerHint">The video player loads only when selected</p>
            </div>
          </div>
        </div>
      </div>

      <div class="plaqueRow" data-reveal>
        <div class="plaque">
          <div class="k">MADE FOR</div>
          <div class="p">{{ project.madeFor }}</div>
        </div>
        <div class="plaque">
          <div class="k">APPS USED</div>
          <ul v-if="project.appsUsed.length" class="ul">
            <li v-for="a in project.appsUsed" :key="a" class="p li">{{ a }}</li>
          </ul>
          <p v-else class="p">Not specified for this excerpt.</p>
        </div>
        <div class="plaque">
          <div class="k">DELIVERABLES</div>
          <ul class="ul">
            <li v-for="d in project.deliverables" :key="d" class="p li">{{ d }}</li>
          </ul>
        </div>
      </div>

      <div v-if="!project.isSnippet" class="sell" data-reveal>
        <div class="panel">
          <div class="k">WHAT YOU GET</div>
          <ul class="ul">
            <li v-for="x in whatYouGet" :key="x" class="p li">{{ x }}</li>
          </ul>
        </div>
        <div class="panel">
          <div class="k">TIMELINE</div>
          <ul class="ul">
            <li v-for="x in timeline" :key="x" class="p li">{{ x }}</li>
          </ul>
        </div>
      </div>

      <div v-if="project.caseStudy" class="case" data-reveal>
        <div class="panel">
          <div class="k">GOAL</div>
          <p class="p">{{ project.caseStudy.goal }}</p>
        </div>
        <div class="panel">
          <div class="k">APPROACH</div>
          <p class="p">{{ project.caseStudy.approach }}</p>
        </div>
        <div class="panel">
          <div class="k">EDITING DECISIONS</div>
          <ul class="ul">
            <li v-for="d in project.caseStudy.editingDecisions" :key="d" class="p li">{{ d }}</li>
          </ul>
        </div>
        <div class="panel">
          <div class="k">WHAT IMPROVED</div>
          <ul class="ul">
            <li v-for="x in project.caseStudy.improved" :key="x" class="p li">{{ x }}</li>
          </ul>
        </div>
      </div>

      <div v-if="project.isSnippet" class="panel snippetNote" data-reveal>
        <div class="k">SNIPPET NOTE</div>
        <p class="p">This portfolio entry is a short-form excerpt from a client project. It is not the full-length video.</p>
      </div>

      <div class="tags" data-reveal>
        <span v-for="t in project.tags" :key="t" class="k dim2 tag">{{ t }}</span>
      </div>

      <div class="cta" data-reveal>
        <a class="k link" :href="project.link" target="_blank" rel="noreferrer">( VIEW PROJECT )</a>
        <button class="k dim2 link" @click="navigateTo('/')">( BACK TO WORK )</button>
      </div>
    </section>

    <FooterNav
      :current="currentIndex"
      :total="total"
      :year="String(new Date().getFullYear())"
      :showBack="true"
      @back="navigateTo('/')"
      @listing="navigateTo('/')"
      @jump="jumpTo"
    />
  </main>
</template>

<script setup lang="ts">
import { computed, onBeforeUnmount, ref, watch, nextTick } from 'vue'
import { projects } from '~/composables/useProjects'
import { useAudio } from '~/composables/useAudio'

const route = useRoute()
const id = computed(() => String(route.params.id || ''))
const project = computed(() => projects.find(p => p.id === id.value) || projects[0])

const total = computed(() => projects.length)
const currentIndex = computed(() => Math.max(0, projects.findIndex(p => p.id === project.value.id)))

const isGaming = computed(() => /montage|gaming/i.test(project.value.category) || /montage|gaming/i.test(project.value.badge))
const isArchitecture = computed(() => /architect/i.test(project.value.category) || /design film/i.test(project.value.badge))

const whatYouGet = computed(() => {
  if (isArchitecture.value) {
    return [
      'Intentional pacing + detail-first reveals (museum-style restraint)',
      'Sound design layers (ambience + accents) synced to movement',
      'Minimal titles and clean structure for credibility',
      'Platform-ready exports (YouTube / website version)'
    ]
  }
  if (isGaming.value) {
    return [
      'Music-led structure with controlled escalation (not random clips)',
      'Impact sound design (hits, risers, whooshes) with a clean mix',
      'Purposeful FX/motion only where it improves readability',
      'Exports ready for YouTube (and social cutdowns if needed)'
    ]
  }
  return [
    'Clean structure and pacing built for retention',
    'Sound polish and mix tuned for real-world playback',
    'Versioned exports for approvals and quick revisions'
  ]
})

const timeline = computed(() => {
  return [
    'Alignment: references + intensity level (10–15 min)',
    'First cut: structure + timing',
    'Sound + polish: mix, accents, cleanup',
    'Delivery: versioned exports + notes'
  ]
})

const projectFacts = computed(() => {
  if (project.value.isSnippet) {
    return [project.value.madeFor.toUpperCase(), 'SHORT-FORM EXCERPT', 'VERTICAL VIDEO']
  }
  const tone = isArchitecture.value ? 'CINEMATIC SPACE STORYTELLING' : isGaming.value ? 'HIGH-RETENTION MONTAGE PACING' : 'STRUCTURE + POLISH'
  return [project.value.madeFor.toUpperCase(), `${project.value.appsUsed.length} TOOL STACK`, tone]
})

// Audio controls (surface a mute toggle at the top of the project page)
const { enabled, label: audioLabel, toggle, setEnabled } = useAudio()
const userToggledAudio = ref(false)
function onUserToggleAudio(){
  userToggledAudio.value = true
  toggle()
}

// Prev/Next navigation while staying inside the project page
function goPrev(){
  const i = (currentIndex.value - 1 + total.value) % total.value
  jumpTo(i)
}
function goNext(){
  const i = (currentIndex.value + 1) % total.value
  jumpTo(i)
}

// YouTube embed with play-state detection (to auto-mute BGM while video plays)
const playerEl = ref<HTMLElement | null>(null)
const playerRequested = ref(false)
const playerReady = ref(false)
const playerLoading = ref(false)
const playerError = ref(false)
let ytPlayer: any = null
let ytLoadPromise: Promise<void> | null = null
let autoMuted = false
let restoreAfter = false

function loadYouTubeAPI(): Promise<void> {
  if (!process.client) return Promise.resolve()
  const w = window as any
  if (w.YT && w.YT.Player) return Promise.resolve()
  if (ytLoadPromise) return ytLoadPromise

  ytLoadPromise = new Promise((resolve, reject) => {
    const prev = w.onYouTubeIframeAPIReady
    const script = document.createElement('script')
    w.onYouTubeIframeAPIReady = () => {
      try { prev?.() } catch {}
      resolve()
    }
    script.src = 'https://www.youtube.com/iframe_api'
    script.async = true
    script.onerror = () => {
      w.onYouTubeIframeAPIReady = prev
      ytLoadPromise = null
      reject(new Error('YouTube player API failed to load'))
    }
    document.head.appendChild(script)
  })
  return ytLoadPromise
}

function destroyPlayer(){
  try{ ytPlayer?.destroy?.() } catch {}
  ytPlayer = null
}

function onVideoState(state: number){
  // 1 = playing, 2 = paused, 0 = ended (YT.PlayerState)
  if (state === 1){
    // Auto-mute BGM only if it was on
    if (enabled.value){
      restoreAfter = true
      autoMuted = true
      userToggledAudio.value = false
      setEnabled(false)
    }
  } else if (state === 2 || state === 0){
    if (autoMuted && restoreAfter && !userToggledAudio.value){
      setEnabled(true)
    }
    autoMuted = false
    restoreAfter = false
  }
}

async function mountPlayer(){
  if (!process.client || playerLoading.value || playerReady.value) return

  playerError.value = false
  playerLoading.value = true
  playerRequested.value = true

  try {
    await nextTick()
    await loadYouTubeAPI()

    const w = window as any
    if (!playerEl.value || !w.YT || !w.YT.Player) throw new Error('YouTube player is unavailable')

    ytPlayer = new w.YT.Player(playerEl.value, {
      host: 'https://www.youtube-nocookie.com',
      videoId: project.value.youtubeId,
      playerVars: {
        rel: 0,
        playsinline: 1,
        origin: window.location.origin,
      },
      events: {
        onReady: () => {
          playerReady.value = true
          playerLoading.value = false
        },
        onStateChange: (e: any) => onVideoState(e.data),
        onError: () => {
          destroyPlayer()
          playerRequested.value = false
          playerReady.value = false
          playerLoading.value = false
          playerError.value = true
        },
      },
    })
  } catch {
    destroyPlayer()
    playerRequested.value = false
    playerReady.value = false
    playerLoading.value = false
    playerError.value = true
  }
}

watch(() => project.value.youtubeId, () => {
  destroyPlayer()
  playerRequested.value = false
  playerReady.value = false
  playerLoading.value = false
  playerError.value = false
})

onBeforeUnmount(() => {
  destroyPlayer()
})

function jumpTo(i:number){
  const p = projects[i]
  if (!p) return
  navigateTo(`/project/${p.id}`)
}
</script>

<style scoped>
.body{
  flex:1;
  overflow-x: hidden;
  padding-top: 6vh;
  padding-bottom: 6vh;
  max-width: 980px;
  margin: 0 auto;
}
.title{
  margin-top: 10px;
  margin-bottom: 8px;
}
.lead{
  margin: 0 0 18px;
  color: color-mix(in srgb, var(--fg) 78%, transparent);
  text-transform:none;
  letter-spacing: 0.01em;
  line-height: 1.65;
  font-size: calc(var(--fs) * 1.02);
}
.factStrip{
  margin: 0 0 18px;
  display:flex;
  flex-wrap:wrap;
  gap: 10px;
}
.factChip{
  border: 1px solid color-mix(in srgb, var(--fg) 10%, transparent);
  background: color-mix(in srgb, var(--bg) 88%, transparent);
  padding: 8px 10px;
}

.topBar{
  margin-top: 10px;
  margin-bottom: 8px;
  display:flex;
  align-items:center;
  justify-content:space-between;
  gap: 12px;
}
.topControls{ display:flex; align-items:center; gap: 10px; }
.ctl{
  border: 1px solid var(--line);
  background: color-mix(in srgb, var(--bg) 85%, transparent);
  padding: 8px 10px;
  cursor:pointer;
  transition: opacity .18s ease, border-color .18s ease;
}
.ctl:hover{ border-color: color-mix(in srgb, var(--fg) 24%, var(--bg)); opacity: .72; }
.player{
  position:relative;
  border: 1px solid var(--line);
  background: linear-gradient(180deg, color-mix(in srgb, var(--fg) 3.5%, transparent), color-mix(in srgb, var(--bg) 94%, transparent));
  padding: 12px;
  overflow: visible;
  box-shadow:
    0 0 0 1px color-mix(in srgb, var(--fg) 4%, transparent) inset,
    0 18px 60px color-mix(in srgb, var(--fg) 4%, transparent);
}
.ratio{
  position:relative;
  width:100%;
  aspect-ratio: 16/9;
  overflow:hidden;
}
.ratio.portrait{
  width:min(100%, 420px);
  aspect-ratio:9/16;
  margin-inline:auto;
}
.playerMount{
  position:absolute;
  inset:0;
  z-index:2;
}
.iframe{
  position:absolute;
  inset:0;
  width:100%;
  height:100%;
  opacity:0;
  pointer-events:none;
  transition:opacity .18s ease;
}
.iframe.active{
  opacity:1;
  pointer-events:auto;
}
.videoPoster{
  position:absolute;
  inset:0;
  z-index:3;
  display:grid;
  place-items:center;
  overflow:hidden;
  background:var(--bg);
}
.videoPoster img{
  position:absolute;
  inset:0;
  width:100%;
  height:100%;
  object-fit:cover;
  opacity:.72;
  filter:grayscale(.55) brightness(.72);
}
.posterShade{
  position:absolute;
  inset:0;
  background:linear-gradient(180deg,rgba(0,0,0,.08),rgba(0,0,0,.54));
}
.posterAction{
  position:relative;
  z-index:1;
  display:flex;
  flex-direction:column;
  align-items:center;
  gap:10px;
  max-width:90%;
  padding:16px;
  text-align:center;
}
.loadVideo{
  border:1px solid rgba(255,255,255,.42);
  background:rgba(0,0,0,.72);
  color:#fff;
  padding:12px 16px;
  cursor:pointer;
}
.loadVideo:disabled{ opacity:.65; cursor:wait; }
.playerHint{
  margin:0;
  color:rgba(255,255,255,.78);
  font-size:calc(var(--fs) * .76);
  line-height:1.5;
  letter-spacing:.05em;
  text-transform:uppercase;
}
.playerHint.error{ color:#fff; }
.ratio :deep(iframe){
  position:absolute;
  inset:0;
  width:100% !important;
  height:100% !important;
}

.switch{
  position:absolute;
  top: 50%;
  transform: translateY(-50%);
  border: 1px solid var(--line);
  background: color-mix(in srgb, var(--bg) 86%, transparent);
  backdrop-filter: blur(6px);
  padding: 10px 12px;
  cursor:pointer;
  opacity: .62;
  transition: opacity .18s ease, border-color .18s ease;
}
.switch:hover{ opacity: .90; border-color: color-mix(in srgb, var(--fg) 26%, var(--bg)); }
.switch.left{ left: -54px; }
.switch.right{ right: -54px; }

@media (max-width: 860px){
  .topBar{ flex-direction: column; align-items:flex-start; }
  .switch{ display:none; }
  .player{ padding:8px; }
  .ratio.portrait{ width:min(100%, 340px); }
}

.plaqueRow{
  margin-top: 16px;
  display:grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 14px;
}
.plaque{
  border: 1px solid var(--line);
  background: color-mix(in srgb, var(--bg) 82%, transparent);
  padding: 14px;
}

.sell{
  margin-top: 16px;
  display:grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 14px;
}

.case{
  margin-top: 16px;
  display:grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 14px;
}
.panel{
  border: 1px solid var(--line);
  background: color-mix(in srgb, var(--bg) 82%, transparent);
  padding: 16px;
}
.p{
  margin: 10px 0 0;
  text-transform:none;
  letter-spacing: 0.01em;
  line-height: 1.65;
  color: color-mix(in srgb, var(--fg) 78%, transparent);
  font-size: calc(var(--fs) * 1.02);
}
.ul{ margin: 10px 0 0; padding-left: 16px; }
.li{ margin-top: 8px; }

.tags{
  margin-top: 14px;
  display:flex;
  flex-wrap:wrap;
  gap: 10px;
  justify-content:flex-end;
}
.tag{
  border: 1px solid var(--line);
  padding: 6px 8px;
}
.cta{
  margin-top: 18px;
  display:flex;
  gap: 12px;
  justify-content:flex-end;
  flex-wrap:wrap;
}

@media (max-width: 860px){
  .plaqueRow{ grid-template-columns: 1fr; }
  .sell{ grid-template-columns: 1fr; }
  .case{ grid-template-columns: 1fr; }
}
</style>
