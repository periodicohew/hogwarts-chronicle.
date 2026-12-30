# hogwarts-chronicle.
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>THE HOGWARTS CHRONICLE — The Official Hogwarts Student Press</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,500;0,600;0,700;1,500;1,600&family=Libre+Baskerville:ital,wght@0,400;0,700;1,400&family=Montserrat:wght@400;500;600;700&family=Playfair+Display:ital,wght@0,500;0,600;0,700;1,500&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            ink: '#171716',
            burgundy: '#54252D',
            gold: '#B69A65',
            parchment: '#E8DFC9',
            ivory: '#F5F0E6',
            stone: '#77736B',
          },
          fontFamily: {
            display: ['"Cormorant Garamond"', 'Georgia', 'serif'],
            sub: ['"Playfair Display"', 'Georgia', 'serif'],
            body: ['"Libre Baskerville"', 'Georgia', 'serif'],
            ui: ['Montserrat', 'system-ui', 'sans-serif'],
          },
        },
      },
    };
  </script>
  <style>
    :root {
      --hc-ink: #171716;
      --hc-burgundy: #54252D;
      --hc-gold: #B69A65;
      --hc-parchment: #E8DFC9;
      --hc-ivory: #F5F0E6;
      --hc-stone: #77736B;
    }

    body.paper-bg {
      background-color: var(--hc-parchment);
      background-image:
        radial-gradient(circle at 18% 12%, rgba(182, 154, 101, 0.14), transparent 36%),
        radial-gradient(circle at 82% 8%, rgba(84, 37, 45, 0.08), transparent 38%),
        repeating-linear-gradient(0deg, rgba(23, 23, 22, 0.015) 0px, rgba(23, 23, 22, 0.015) 1px, transparent 1px, transparent 4px);
    }

    .aged-frame {
      border: 1px solid rgba(182, 154, 101, 0.55);
      box-shadow: inset 0 0 0 1px rgba(23, 23, 22, 0.22), 0 10px 28px rgba(23, 23, 22, 0.12);
    }

    .seal-badge {
      background: radial-gradient(circle at 35% 30%, #7a3743, var(--hc-burgundy) 72%, #36151b);
      box-shadow: 0 4px 12px rgba(23, 23, 22, 0.35), inset 0 0 0 1px rgba(182, 154, 101, 0.5);
    }

    .rich-editor:empty:before {
      content: attr(data-placeholder);
      color: #77736B;
      font-style: italic;
    }

    @keyframes tickerScroll {
      0% { transform: translateX(0%); }
      100% { transform: translateX(-50%); }
    }
    .animate-ticker {
      display: inline-flex;
      white-space: nowrap;
      animation: tickerScroll 26s linear infinite;
    }

    @keyframes owlFlightPath {
      0% { transform: translate3d(-34vw, 24px, 0) rotate(-6deg) scale(0.92); opacity: 0; }
      15% { opacity: 1; }
      50% { transform: translate3d(0vw, -16px, 0) rotate(1deg) scale(1.04); opacity: 1; }
      85% { opacity: 1; }
      100% { transform: translate3d(34vw, -26px, 0) rotate(5deg) scale(0.95); opacity: 0; }
    }

    @keyframes wingFlapLeft {
      0%, 100% { transform: rotate(0deg) scaleY(1); }
      50% { transform: rotate(-28deg) scaleY(0.84); }
    }

    @keyframes wingFlapRight {
      0%, 100% { transform: rotate(0deg) scaleY(1); }
      50% { transform: rotate(28deg) scaleY(0.84); }
    }

    @keyframes letterSwing {
      0%, 100% { transform: rotate(-7deg) translateY(0px); }
      50% { transform: rotate(8deg) translateY(3px); }
    }

    @keyframes sparkleTwinkle {
      0%, 100% { opacity: 0; transform: translate3d(0, 6px, 0) scale(0.45) rotate(0deg); }
      45% { opacity: 0.95; transform: translate3d(var(--drift-x, 0px), -10px, 0) scale(1.15) rotate(45deg); }
      80% { opacity: 0.35; }
    }

    @keyframes mastheadGlint {
      0%, 100% { opacity: 0.25; transform: scale(0.85); }
      50% { opacity: 1; transform: scale(1.25); }
    }

    .owl-entrance-overlay {
      background:
        radial-gradient(circle at 50% 45%, rgba(182, 154, 101, 0.18), transparent 60%),
        linear-gradient(180deg, rgba(23, 23, 22, 0.96) 0%, rgba(84, 37, 45, 0.92) 52%, rgba(23, 23, 22, 0.97) 100%);
      transition: opacity 0.6s ease, visibility 0.6s ease;
    }

    .owl-entrance-overlay.is-dismissed {
      opacity: 0;
      visibility: hidden;
      pointer-events: none;
    }

    .owl-flight-group {
      animation: owlFlightPath 3.3s cubic-bezier(0.22, 0.85, 0.36, 1) forwards;
      will-change: transform, opacity;
    }

    .owl-wing-left {
      transform-box: fill-box;
      transform-origin: right center;
      animation: wingFlapLeft 0.44s ease-in-out infinite;
    }

    .owl-wing-right {
      transform-box: fill-box;
      transform-origin: left center;
      animation: wingFlapRight 0.44s ease-in-out infinite;
    }

    .owl-letter {
      transform-box: fill-box;
      transform-origin: top center;
      animation: letterSwing 0.88s ease-in-out infinite;
    }

    .entrance-sparkle {
      position: absolute;
      pointer-events: none;
      animation: sparkleTwinkle var(--dur, 2.8s) ease-in-out var(--delay, 0s) infinite;
      filter: drop-shadow(0 0 6px rgba(182, 154, 101, 0.75));
    }

    .masthead-sparkle {
      animation: mastheadGlint 2.6s ease-in-out infinite;
    }

    @media (prefers-reduced-motion: reduce) {
      .owl-flight-group, .owl-wing-left, .owl-wing-right, .owl-letter, .entrance-sparkle, .masthead-sparkle, .animate-ticker {
        animation: none !important;
      }
      .owl-flight-group { opacity: 1; transform: none; }
    }
  </style>
</head>
<body class="paper-bg text-ink font-body min-h-screen flex flex-col selection:bg-burgundy selection:text-ivory">
  <!-- Animated Owl Entrance Overlay -->
  <div id="owl-entrance-overlay" class="owl-entrance-overlay fixed inset-0 z-50 flex flex-col items-center justify-center px-6 overflow-hidden" role="dialog" aria-label="Entrada animada de The Hogwarts Chronicle">
    <div id="entrance-sparkles-layer" class="absolute inset-0 pointer-events-none" aria-hidden="true"></div>
    <div class="relative z-10 w-full max-w-3xl text-center space-y-4">
      <p class="font-ui text-[11px] uppercase tracking-[0.35em] text-gold/90">Despacho de la Lechucería · Edición Oficial</p>
      <div class="relative h-44 sm:h-52 flex items-center justify-center overflow-visible">
        <div class="owl-flight-group flex items-center justify-center">
          <svg width="220" height="148" viewBox="0 0 220 148" fill="none" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
            <path class="owl-wing-left" d="M92 66C66 36 30 34 10 56C29 63 45 78 58 94C71 92 83 84 92 66Z" fill="#E8DFC9" stroke="#B69A65" stroke-width="2.2" stroke-linejoin="round"/>
            <path class="owl-wing-right" d="M128 66C154 36 190 34 210 56C191 63 175 78 162 94C149 92 137 84 128 66Z" fill="#E8DFC9" stroke="#B69A65" stroke-width="2.2" stroke-linejoin="round"/>
            <path d="M88 46C88 34 98 26 110 26C122 26 132 34 132 46V94C132 110 122 120 110 120C98 120 88 110 88 94V46Z" fill="#171716" stroke="#B69A65" stroke-width="2.4"/>
            <path d="M98 76L110 88L122 76M98 92L110 104L122 92" stroke="#B69A65" stroke-width="1.6" stroke-linecap="round"/>
            <circle cx="101" cy="52" r="7" fill="#F5F0E6" stroke="#B69A65" stroke-width="1.8"/>
            <circle cx="119" cy="52" r="7" fill="#F5F0E6" stroke="#B69A65" stroke-width="1.8"/>
            <circle cx="101" cy="52" r="3" fill="#171716"/>
            <circle cx="119" cy="52" r="3" fill="#171716"/>
            <path d="M106 58L114 58L110 67L106 58Z" fill="#B69A65"/>
            <g class="owl-letter">
              <rect x="97" y="114" width="26" height="18" rx="1.5" fill="#F5F0E6" stroke="#B69A65" stroke-width="1.8"/>
              <path d="M98 115L110 124L122 115" stroke="#54252D" stroke-width="1.5"/>
              <circle cx="110" cy="126" r="3.2" fill="#54252D"/>
            </g>
          </svg>
        </div>
      </div>
      <h2 class="font-display text-4xl sm:text-5xl font-bold tracking-wide text-ivory">THE HOGWARTS CHRONICLE</h2>
      <p class="font-sub italic text-gold text-base sm:text-lg">“Every story deserves to be told.”</p>
      <div class="pt-2 flex flex-wrap items-center justify-center gap-3 font-ui text-xs uppercase tracking-widest">
        <button type="button" onclick="dismissOwlEntrance()" class="px-5 py-2.5 bg-burgundy hover:bg-[#6a2f39] text-ivory border border-gold/80 rounded-sm font-semibold transition">Entrar al periódico</button>
        <button type="button" onclick="dismissOwlEntrance()" class="px-4 py-2.5 bg-ink/80 hover:bg-ink text-parchment border border-gold/40 rounded-sm transition">Omitir</button>
      </div>
    </div>
  </div>

  <!-- Top Utility Bar -->
  <div class="bg-ink text-parchment border-b border-gold/40 text-xs font-ui">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 py-2 flex flex-wrap items-center justify-between gap-2">
      <div class="flex items-center gap-3">
        <span class="inline-flex items-center justify-center w-6 h-6 rounded-full seal-badge text-gold font-display font-bold text-sm">HC</span>
        <span id="topbar-edition" class="tracking-wider uppercase text-gold">Edición N.º 01 · Año Escolar</span>
        <span class="hidden sm:inline text-stone">|</span>
        <span id="live-date-label" class="hidden sm:inline text-parchment/85"></span>
      </div>
      <div class="flex items-center gap-2">
        <span id="lockdown-pill" class="hidden px-2 py-0.5 rounded bg-burgundy text-ivory text-[10px] uppercase tracking-widest border border-gold/60">Bloqueo Activo</span>
        <span id="session-status-pill" class="px-2.5 py-0.5 rounded bg-ivory/10 text-parchment/90">Visitante</span>
        <button id="btn-new-pub-top" type="button" onclick="openArticleEditor(null)" class="hidden px-3 py-1 rounded bg-burgundy hover:bg-[#6a2f39] text-ivory border border-gold/60 font-semibold transition">
          + NUEVA PUBLICACIÓN
        </button>
        <button id="auth-topbar-btn" type="button" onclick="navigateTo('login')" class="px-3 py-1 rounded border border-gold/50 hover:bg-gold/15 transition">
          Iniciar sesión
        </button>
        <button type="button" onclick="replayOwlEntrance()" title="Repetir entrada de la lechuza" class="px-2.5 py-1 rounded border border-gold/40 hover:bg-gold/15 text-gold transition">
          🦉
        </button>
      </div>
    </div>
  </div>

  <!-- Editorial Masthead -->
  <header class="border-b-2 border-ink bg-parchment/90 relative overflow-hidden">
    <span class="masthead-sparkle hidden sm:inline-block absolute left-8 top-6 text-gold text-lg select-none" aria-hidden="true">✦</span>
    <span class="masthead-sparkle hidden sm:inline-block absolute right-8 top-8 text-gold text-sm select-none" style="animation-delay:1.1s" aria-hidden="true">✧</span>
    <div class="max-w-7xl mx-auto px-4 sm:px-6 py-6 text-center">
      <div class="flex items-center justify-center gap-3 text-[11px] font-ui uppercase tracking-[0.28em] text-stone mb-2">
        <span>✦</span>
        <span id="masthead-subtitle">The Official Hogwarts Student Press</span>
        <span>✦</span>
      </div>
      <div class="flex items-center justify-center gap-3">
        <img id="masthead-logo-img" src="" alt="Logotipo" class="hidden w-12 h-12 object-contain rounded aged-frame" />
        <h1 id="masthead-title" class="font-display text-4xl sm:text-6xl font-bold tracking-wide text-ink uppercase">
          THE HOGWARTS CHRONICLE
        </h1>
      </div>
      <p id="masthead-motto" class="font-sub italic text-burgundy text-base sm:text-lg mt-1.5">
        “Every story deserves to be told.”
      </p>
      <div class="mt-4 flex flex-wrap items-center justify-center gap-3">
        <input id="global-search-input" type="search" oninput="state.searchQuery = this.value; renderSection();" placeholder="Buscar en publicaciones publicadas..." class="w-full sm:w-80 px-3.5 py-1.5 text-xs font-ui bg-ivory border border-gold/60 rounded focus:outline-none focus:border-burgundy" />
        <button id="btn-new-pub-hero" type="button" onclick="openArticleEditor(null)" class="hidden px-4 py-1.5 text-xs font-ui uppercase tracking-wider bg-ink text-gold border border-gold rounded hover:bg-burgundy hover:text-ivory transition font-semibold">
          NUEVA PUBLICACIÓN
        </button>
      </div>
    </div>

    <!-- Ticker -->
    <div class="bg-ink text-gold border-t border-gold/40 py-1.5 overflow-hidden text-xs font-ui tracking-wider">
      <div id="news-ticker" class="animate-ticker">
        <span class="mx-8">✦ DESPACHO OFICIAL · SIN NOTICIAS PUBLICADAS AÚN · EL EQUIPO EDITORIAL PREPARA LA PRIMERA EDICIÓN</span>
        <span class="mx-8">✦ DESPACHO OFICIAL · SIN NOTICIAS PUBLICADAS AÚN · EL EQUIPO EDITORIAL PREPARA LA PRIMERA EDICIÓN</span>
      </div>
    </div>

    <!-- Navigation (13 sections) -->
    <nav aria-label="Navegación principal" class="bg-ivory/95 border-t border-gold/30">
      <div id="main-nav" class="max-w-7xl mx-auto px-3 sm:px-6 py-2 flex items-center gap-1.5 overflow-x-auto text-xs font-ui"></div>
    </nav>
  </header>

  <!-- Toast Banner -->
  <div id="toast-banner" class="hidden fixed bottom-5 right-5 z-50 max-w-sm bg-ink text-ivory border border-gold px-4 py-3 rounded shadow-xl text-xs font-ui"></div>

  <!-- Main Workspace -->
  <main id="app-main" class="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 py-8"></main>

  <!-- Footer -->
  <footer class="bg-ink text-parchment border-t-4 border-burgundy mt-14">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 py-10 grid grid-cols-1 md:grid-cols-3 gap-8 text-xs font-ui">
      <div>
        <div class="flex items-center gap-2.5 mb-2">
          <span class="w-8 h-8 rounded-full seal-badge text-gold font-display font-bold flex items-center justify-center text-base">HC</span>
          <div>
            <p id="footer-name" class="font-display text-lg text-ivory font-bold tracking-wide">THE HOGWARTS CHRONICLE</p>
            <p class="text-gold/90 text-[11px]">The Official Hogwarts Student Press</p>
          </div>
        </div>
        <p id="footer-contact" class="text-parchment/75 mt-2">Lechucería Central, Torre Norte · prensa@hogwarts-chronicle.edu</p>
      </div>
      <div>
        <p class="uppercase tracking-widest text-gold font-semibold mb-2">Secciones</p>
        <div class="grid grid-cols-2 gap-1.5 text-parchment/80">
          <button type="button" onclick="navigateTo('home')" class="text-left hover:text-gold">Inicio</button>
          <button type="button" onclick="navigateTo('news')" class="text-left hover:text-gold">Noticias</button>
          <button type="button" onclick="navigateTo('houses')" class="text-left hover:text-gold">Las cuatro casas</button>
          <button type="button" onclick="navigateTo('investigations')" class="text-left hover:text-gold">Investigaciones</button>
          <button type="button" onclick="navigateTo('interviews')" class="text-left hover:text-gold">Entrevistas</button>
          <button type="button" onclick="navigateTo('archives')" class="text-left hover:text-gold">Hemeroteca</button>
          <button type="button" onclick="navigateTo('owlpost')" class="text-left hover:text-gold">Buzón de lectores</button>
          <button type="button" onclick="navigateTo('admin')" class="text-left hover:text-gold">Administración</button>
        </div>
      </div>
      <div class="md:text-right flex flex-col justify-between">
        <p id="footer-year" class="text-gold uppercase tracking-widest">Año Escolar 2026–2027</p>
        <p class="font-sub italic text-parchment/90 text-sm mt-3">
          “Behind every headline, there is a story. Behind every story, there is a truth.”
        </p>
      </div>
    </div>
  </footer>

  <!-- Modal Container -->
  <div id="modal-backdrop" class="hidden fixed inset-0 z-50 bg-ink/75 backdrop-blur-[1px] flex items-center justify-center p-4 overflow-y-auto">
    <div id="modal-card" class="bg-ivory text-ink border-2 border-gold rounded max-w-4xl w-full max-h-[90vh] overflow-y-auto shadow-2xl"></div>
  </div>

  <script>
    // =========================================================================
    // 1. DATABASE ADAPTER (localStorage-backed, zero preloaded editorial content)
    // =========================================================================
    const DB_KEYS = {
      config: 'hc_v2_config',
      categories: 'hc_v2_categories',
      articles: 'hc_v2_articles',
      investigations: 'hc_v2_investigations',
      interviews: 'hc_v2_interviews',
      galleries: 'hc_v2_galleries',
      team: 'hc_v2_team',
      events: 'hc_v2_events',
      requests: 'hc_v2_access_requests',
      owlpost: 'hc_v2_owlpost',
      users: 'hc_v2_users',
      audit: 'hc_v2_audit_log',
      session: 'hc_v2_session',
    };

    const ROLES = {
      OWNER: 'ADMINISTRADOR',
      DIRECTOR: 'DIRECTOR EDITORIAL',
      EDITOR: 'EDITOR',
      REPORTER: 'PERIODISTA',
      PHOTOGRAPHER: 'FOTÓGRAFO',
      READER: 'LECTOR',
    };

    const HOUSES = ['Gryffindor', 'Slytherin', 'Ravenclaw', 'Hufflepuff'];

    const DEFAULT_CATEGORIES = [
      { id: 'cat-1', name: 'Actualidad de Hogwarts', description: 'Crónicas generales del castillo y sus alrededores.', order: 1 },
      { id: 'cat-2', name: 'Noticias estudiantiles', description: 'Vida cotidiana, clubes y novedades del alumnado.', order: 2 },
      { id: 'cat-3', name: 'Quidditch', description: 'Crónicas, alineaciones y torneos inter-casas.', order: 3 },
      { id: 'cat-4', name: 'Eventos', description: 'Banquetes, ceremonias y visitas oficiales.', order: 4 },
      { id: 'cat-5', name: 'Las cuatro casas', description: 'Publicaciones vinculadas a Gryffindor, Slytherin, Ravenclaw o Hufflepuff.', order: 5 },
      { id: 'cat-6', name: 'Misterios', description: 'Fenómenos sin resolver y pasadizos.', order: 6 },
      { id: 'cat-7', name: 'Investigaciones', description: 'Expedientes y reportajes de profundidad.', order: 7 },
      { id: 'cat-8', name: 'Entrevistas', description: 'Conversaciones con estudiantes, profesores y visitantes.', order: 8 },
      { id: 'cat-9', name: 'Opinión', description: 'Columnas, ensayos y cartas al editor.', order: 9 },
      { id: 'cat-10', name: 'Cultura mágica', description: 'Arte, libros, pociones y tradiciones.', order: 10 },
      { id: 'cat-11', name: 'Comunicados', description: 'Avisos oficiales de la dirección y el club.', order: 11 },
    ];

    const DEFAULT_CONFIG = {
      name: 'THE HOGWARTS CHRONICLE',
      subtitle: 'The Official Hogwarts Student Press',
      motto: '“Every story deserves to be told.”',
      edition: 'Edición N.º 01',
      schoolYear: 'Año Escolar 2026–2027',
      contact: 'Lechucería Central, Torre Norte · prensa@hogwarts-chronicle.edu',
      heroImage: '',
      logoImage: '',
      accentColor: '#54252D',
      goldColor: '#B69A65',
      lockdown: false,
    };

    const DB = {
      read(key, fallback) {
        try {
          const raw = localStorage.getItem(key);
          return raw ? JSON.parse(raw) : structuredClone(fallback);
        } catch {
          return structuredClone(fallback);
        }
      },
      write(key, value) {
        localStorage.setItem(key, JSON.stringify(value));
      },
    };

    if (!localStorage.getItem(DB_KEYS.config)) DB.write(DB_KEYS.config, DEFAULT_CONFIG);
    if (!localStorage.getItem(DB_KEYS.categories)) DB.write(DB_KEYS.categories, DEFAULT_CATEGORIES);
    for (const k of [DB_KEYS.articles, DB_KEYS.investigations, DB_KEYS.interviews, DB_KEYS.galleries, DB_KEYS.team, DB_KEYS.events, DB_KEYS.requests, DB_KEYS.owlpost, DB_KEYS.audit]) {
      if (!localStorage.getItem(k)) DB.write(k, []);
    }

    async function hashPassword(password, salt) {
      const enc = new TextEncoder();
      const buf = await crypto.subtle.digest('SHA-256', enc.encode(`${salt}:${password}`));
      return Array.from(new Uint8Array(buf)).map((b) => b.toString(16).padStart(2, '0')).join('');
    }

    function randomHex(bytes = 12) {
      const arr = new Uint8Array(bytes);
      crypto.getRandomValues(arr);
      return Array.from(arr).map((b) => b.toString(16).padStart(2, '0')).join('');
    }

    async function ensureOwnerSeed() {
      const users = DB.read(DB_KEYS.users, []);
      if (users.some((u) => u.isOwner)) return;
      const salt = randomHex(12);
      const passwordHash = await hashPassword('OwnerChronicle2026!', salt);
      const pinHash = await hashPassword('7777', salt);
      users.push({
        id: 'owner-01',
        name: 'Propietario del Chronicle',
        email: 'owner@hogwarts.edu',
        role: ROLES.OWNER,
        house: 'Hogwarts',
        status: 'ACTIVE',
        isOwner: true,
        salt,
        passwordHash,
        pinHash,
        createdAt: new Date().toISOString(),
      });
      DB.write(DB_KEYS.users, users);
    }

    // =========================================================================
    // 2. STATE & PERMISSIONS
    // =========================================================================
    const state = {
      section: 'home',
      adminTab: 'summary',
      authTab: 'login',
      searchQuery: '',
      newsCategory: 'ALL',
      houseFilter: 'ALL',
      opinionSub: 'ALL',
      calendarView: 'month',
    };

    function getSession() {
      const s = DB.read(DB_KEYS.session, null);
      if (!s || !s.userId || !s.token) return null;
      const users = DB.read(DB_KEYS.users, []);
      const user = users.find((u) => u.id === s.userId);
      if (!user || user.status !== 'ACTIVE' || user.sessionToken !== s.token) return null;
      const cfg = DB.read(DB_KEYS.config, DEFAULT_CONFIG);
      if (cfg.lockdown && !user.isOwner) return null;
      return user;
    }

    function logAudit(action, target, details = '') {
      const session = getSession();
      const logs = DB.read(DB_KEYS.audit, []);
      logs.unshift({
        id: 'aud-' + Date.now() + '-' + Math.random().toString(36).slice(2, 6),
        at: new Date().toISOString(),
        actor: session ? `${session.name} (${session.role})` : 'Sistema/Visitante',
        action,
        target,
        details,
      });
      DB.write(DB_KEYS.audit, logs.slice(0, 250));
    }

    function canAccessAdmin(user) {
      return !!user && user.status === 'ACTIVE' && user.role !== ROLES.READER;
    }

    function canPublish(user) {
      return !!user && [ROLES.OWNER, ROLES.DIRECTOR, ROLES.EDITOR].includes(user.role);
    }

    function canManageGalleries(user) {
      return !!user && [ROLES.OWNER, ROLES.DIRECTOR, ROLES.EDITOR, ROLES.PHOTOGRAPHER].includes(user.role);
    }

    function canManageUsers(user) {
      return !!user && [ROLES.OWNER, ROLES.DIRECTOR].includes(user.role);
    }

    function showToast(msg, tone = 'ok') {
      const el = document.getElementById('toast-banner');
      el.textContent = msg;
      el.className = `fixed bottom-5 right-5 z-50 max-w-sm px-4 py-3 rounded shadow-xl text-xs font-ui border ${
        tone === 'err' ? 'bg-burgundy text-ivory border-gold' : 'bg-ink text-ivory border-gold'
      }`;
      clearTimeout(showToast._t);
      showToast._t = setTimeout(() => el.classList.add('hidden'), 3600);
    }

    function escapeHtml(str = '') {
      return String(str)
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;');
    }

    function stripHtml(html = '') {
      const div = document.createElement('div');
      div.innerHTML = html;
      return (div.textContent || div.innerText || '').trim();
    }

    function formatDate(iso) {
      if (!iso) return '—';
      const d = new Date(iso);
      return isNaN(d) ? iso : d.toLocaleDateString('es-ES', { year: 'numeric', month: 'short', day: 'numeric' });
    }

    // =========================================================================
    // 3. OWL ENTRANCE & SPARKLES
    // =========================================================================
    function buildEntranceSparkles() {
      const layer = document.getElementById('entrance-sparkles-layer');
      if (!layer) return;
      const glyphs = ['✦', '✧', '·', '✶'];
      let html = '';
      for (let i = 0; i < 24; i++) {
        const left = (i * 4.3 + (i % 3) * 2) % 98;
        const top = (i * 7.9 + 11) % 88;
        const dur = (2.2 + (i % 5) * 0.45).toFixed(2) + 's';
        const delay = ((i % 7) * 0.28).toFixed(2) + 's';
        const drift = ((i % 2 === 0 ? 1 : -1) * (8 + (i % 4) * 5)) + 'px';
        const size = 12 + (i % 4) * 4;
        html += `<span class="entrance-sparkle text-gold" style="left:${left}%;top:${top}%;--dur:${dur};--delay:${delay};--drift-x:${drift};font-size:${size}px">${glyphs[i % glyphs.length]}</span>`;
      }
      layer.innerHTML = html;
    }

    function dismissOwlEntrance() {
      const overlay = document.getElementById('owl-entrance-overlay');
      if (!overlay) return;
      overlay.classList.add('is-dismissed');
      sessionStorage.setItem('hc_owl_seen', '1');
    }

    function replayOwlEntrance() {
      const overlay = document.getElementById('owl-entrance-overlay');
      if (!overlay) return;
      const group = overlay.querySelector('.owl-flight-group');
      if (group) {
        group.style.animation = 'none';
        void group.offsetWidth;
        group.style.animation = '';
      }
      overlay.classList.remove('is-dismissed');
      clearTimeout(replayOwlEntrance._t);
      replayOwlEntrance._t = setTimeout(dismissOwlEntrance, 3600);
    }

    // =========================================================================
    // 4. CHROME, NAVIGATION & SCHEDULED PROMOTION
    // =========================================================================
    const NAV_ITEMS = [
      { id: 'home', label: 'Inicio' },
      { id: 'news', label: 'Noticias' },
      { id: 'houses', label: 'Las cuatro casas' },
      { id: 'investigations', label: 'Investigaciones' },
      { id: 'interviews', label: 'Entrevistas' },
      { id: 'opinion', label: 'Opinión y editoriales' },
      { id: 'photojournalism', label: 'Fotoperiodismo' },
      { id: 'team', label: 'Equipo editorial' },
      { id: 'events', label: 'Eventos' },
      { id: 'archives', label: 'Hemeroteca' },
      { id: 'owlpost', label: 'Buzón de lectores' },
      { id: 'login', label: 'Iniciar sesión' },
      { id: 'admin', label: 'Panel de administración', adminOnly: true },
    ];

    function applyConfigTheme() {
      const cfg = DB.read(DB_KEYS.config, DEFAULT_CONFIG);
      document.documentElement.style.setProperty('--hc-burgundy', cfg.accentColor || '#54252D');
      document.documentElement.style.setProperty('--hc-gold', cfg.goldColor || '#B69A65');
      document.getElementById('masthead-title').textContent = cfg.name || DEFAULT_CONFIG.name;
      document.getElementById('masthead-subtitle').textContent = cfg.subtitle || DEFAULT_CONFIG.subtitle;
      document.getElementById('masthead-motto').textContent = cfg.motto || DEFAULT_CONFIG.motto;
      document.getElementById('topbar-edition').textContent = `${cfg.edition || 'Edición N.º 01'} · ${cfg.schoolYear || ''}`;
      document.getElementById('footer-name').textContent = cfg.name || DEFAULT_CONFIG.name;
      document.getElementById('footer-contact').textContent = cfg.contact || DEFAULT_CONFIG.contact;
      document.getElementById('footer-year').textContent = cfg.schoolYear || DEFAULT_CONFIG.schoolYear;

      const logo = document.getElementById('masthead-logo-img');
      if (cfg.logoImage) {
        logo.src = cfg.logoImage;
        logo.classList.remove('hidden');
      } else {
        logo.classList.add('hidden');
      }

      const published = DB.read(DB_KEYS.articles, []).filter((a) => a.status === 'Publicado');
      const ticker = document.getElementById('news-ticker');
      if (published.length === 0) {
        const msg = '✦ DESPACHO OFICIAL · SIN NOTICIAS PUBLICADAS AÚN · EL EQUIPO EDITORIAL PREPARA LA PRIMERA EDICIÓN';
        ticker.innerHTML = `<span class="mx-8">${msg}</span><span class="mx-8">${msg}</span>`;
      } else {
        const items = published.slice(0, 6).map((a) => `✦ ${escapeHtml(a.title)} (${escapeHtml(a.category)})`).join('');
        ticker.innerHTML = `<span class="mx-8">${items}</span><span class="mx-8">${items}</span>`;
      }
    }

    function updateTopChrome() {
      const user = getSession();
      const cfg = DB.read(DB_KEYS.config, DEFAULT_CONFIG);
      const pill = document.getElementById('session-status-pill');
      const authBtn = document.getElementById('auth-topbar-btn');
      const newTop = document.getElementById('btn-new-pub-top');
      const newHero = document.getElementById('btn-new-pub-hero');
      const lockPill = document.getElementById('lockdown-pill');

      lockPill.classList.toggle('hidden', !cfg.lockdown);

      if (user) {
        pill.textContent = `${user.name} · ${user.role}`;
        authBtn.textContent = 'Cerrar sesión';
        authBtn.onclick = logoutUser;
        const allowed = canAccessAdmin(user);
        newTop.classList.toggle('hidden', !allowed);
        newHero.classList.toggle('hidden', !allowed);
      } else {
        pill.textContent = 'Visitante';
        authBtn.textContent = 'Iniciar sesión';
        authBtn.onclick = () => navigateTo('login');
        newTop.classList.add('hidden');
        newHero.classList.add('hidden');
      }
    }

    function renderNav() {
      const user = getSession();
      const nav = document.getElementById('main-nav');
      nav.innerHTML = NAV_ITEMS.filter((item) => !item.adminOnly || canAccessAdmin(user))
        .map((item) => {
          const active = state.section === item.id;
          return `<button type="button" onclick="navigateTo('${item.id}')" class="px-3 py-1.5 rounded whitespace-nowrap transition ${
            active ? 'bg-burgundy text-ivory font-semibold border border-gold/60' : 'text-ink hover:bg-parchment'
          }">${item.label}</button>`;
        })
        .join('');
    }

    function navigateTo(section) {
      const user = getSession();
      if (section === 'admin' && !canAccessAdmin(user)) {
        state.section = 'login';
        showToast('Acceso restringido: inicia sesión con una cuenta autorizada.', 'err');
      } else {
        state.section = section;
      }
      renderNav();
      renderSection();
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    function runScheduledPublishCheck() {
      const now = Date.now();
      const articles = DB.read(DB_KEYS.articles, []);
      let changed = false;
      for (const a of articles) {
        if (a.status === 'Programado' && a.scheduledAt && new Date(a.scheduledAt).getTime() <= now) {
          a.status = 'Publicado';
          a.publishedAt = new Date().toISOString();
          changed = true;
          logAudit('AUTO_PUBLISH', a.title, 'Publicación programada promovida automáticamente.');
        }
      }
      if (changed) DB.write(DB_KEYS.articles, articles);
    }

    function emptyStateCard(title, subtitle, ctaText, ctaAction) {
      return `
        <div class="aged-frame bg-ivory/80 rounded p-10 text-center max-w-2xl mx-auto my-6">
          <div class="w-12 h-12 mx-auto mb-3 rounded-full seal-badge text-gold font-display text-2xl flex items-center justify-center">✦</div>
          <h3 class="font-display text-2xl sm:text-3xl font-bold text-ink tracking-wide">${escapeHtml(title)}</h3>
          <p class="font-sub italic text-stone mt-2">${escapeHtml(subtitle)}</p>
          ${ctaText ? `<button type="button" onclick="${ctaAction}" class="mt-5 px-5 py-2 bg-burgundy text-ivory text-xs font-ui uppercase tracking-wider rounded border border-gold/60 hover:bg-[#6a2f39]">${escapeHtml(ctaText)}</button>` : ''}
        </div>
      `;
    }

    // =========================================================================
    // 5. PUBLIC SECTIONS RENDERER
    // =========================================================================
    function renderSection() {
      applyConfigTheme();
      updateTopChrome();
      renderNav();
      const main = document.getElementById('app-main');
      const map = {
        home: renderHome,
        news: renderNews,
        houses: renderHouses,
        investigations: renderInvestigations,
        interviews: renderInterviews,
        opinion: renderOpinion,
        photojournalism: renderPhotojournalism,
        team: renderTeam,
        events: renderEvents,
        archives: renderArchives,
        owlpost: renderOwlPost,
        login: renderLogin,
        admin: renderAdmin,
      };
      main.innerHTML = (map[state.section] || renderHome)();
    }

    function getPublishedArticles() {
      const q = (state.searchQuery || '').trim().toLowerCase();
      return DB.read(DB_KEYS.articles, [])
        .filter((a) => a.status === 'Publicado')
        .filter((a) => {
          if (!q) return true;
          const hay = `${a.title} ${a.subtitle || ''} ${a.category || ''} ${a.author || ''} ${a.house || ''} ${stripHtml(a.body || '')}`.toLowerCase();
          return hay.includes(q);
        })
        .sort((a, b) => new Date(b.publishedAt || b.createdAt || 0) - new Date(a.publishedAt || a.createdAt || 0));
    }

    function articleCard(a) {
      const excerpt = stripHtml(a.body || '').slice(0, 175);
      return `
        <article class="aged-frame bg-ivory rounded overflow-hidden flex flex-col">
          ${a.coverImage ? `<img src="${escapeHtml(a.coverImage)}" alt="${escapeHtml(a.title)}" class="w-full h-48 object-cover border-b border-gold/40" onerror="this.style.display='none'" />` : ''}
          <div class="p-5 flex-1 flex flex-col">
            <div class="flex flex-wrap items-center gap-2 text-[10px] font-ui uppercase tracking-widest text-burgundy mb-2">
              <span>${escapeHtml(a.category || 'General')}</span>
              ${a.house ? `<span class="px-2 py-0.5 bg-parchment rounded text-ink">${escapeHtml(a.house)}</span>` : ''}
              ${a.featured ? `<span class="px-2 py-0.5 bg-ink text-gold rounded">Destacado</span>` : ''}
            </div>
            <h3 class="font-display text-2xl font-bold text-ink leading-snug">${escapeHtml(a.title)}</h3>
            ${a.subtitle ? `<p class="font-sub italic text-stone text-sm mt-1">${escapeHtml(a.subtitle)}</p>` : ''}
            <p class="text-sm text-ink/85 mt-3 flex-1 leading-relaxed">${escapeHtml(excerpt)}${excerpt.length >= 175 ? '…' : ''}</p>
            <div class="mt-4 pt-3 border-t border-gold/30 flex items-center justify-between text-[11px] font-ui text-stone">
              <span>Por ${escapeHtml(a.author || 'Redacción')} · ${formatDate(a.publishedAt || a.createdAt)}</span>
              <button type="button" onclick="openArticleReader('${a.id}')" class="text-burgundy font-semibold hover:underline">Leer crónica →</button>
            </div>
          </div>
        </article>
      `;
    }

    function sectionHeader(title, subtitle) {
      return `
        <div class="border-b-2 border-ink pb-4 mb-6 flex flex-wrap items-end justify-between gap-4">
          <div>
            <p class="font-ui text-[10px] uppercase tracking-[0.28em] text-burgundy">The Hogwarts Chronicle</p>
            <h2 class="font-display text-3xl sm:text-5xl font-bold text-ink tracking-wide">${escapeHtml(title)}</h2>
            ${subtitle ? `<p class="font-sub italic text-stone mt-1">${escapeHtml(subtitle)}</p>` : ''}
          </div>
        </div>
      `;
    }

    function renderHome() {
      const cfg = DB.read(DB_KEYS.config, DEFAULT_CONFIG);
      const published = getPublishedArticles();
      const featured = published.find((a) => a.featured) || published[0];
      const secondary = published.filter((a) => !featured || a.id !== featured.id).slice(0, 6);
      const investigations = DB.read(DB_KEYS.investigations, []).filter((i) => i.status === 'Publicado');
      const events = DB.read(DB_KEYS.events, []);
      const galleries = DB.read(DB_KEYS.galleries, []);

      return `
        ${cfg.heroImage ? `
          <div class="aged-frame rounded overflow-hidden mb-8 relative">
            <img src="${escapeHtml(cfg.heroImage)}" alt="Portada del castillo" class="w-full h-64 sm:h-80 object-cover" onerror="this.style.display='none'" />
            <div class="absolute inset-0 bg-gradient-to-t from-ink/80 via-ink/20 to-transparent flex items-end p-6">
              <div>
                <p class="font-ui text-[10px] uppercase tracking-[0.3em] text-gold">${escapeHtml(cfg.edition)}</p>
                <p class="font-display text-2xl sm:text-4xl text-ivory font-bold">${escapeHtml(cfg.name)}</p>
              </div>
            </div>
          </div>
        ` : ''}

        ${featured ? `
          <section class="mb-10 aged-frame bg-ivory rounded p-6 sm:p-8 grid grid-cols-1 lg:grid-cols-12 gap-6 items-center">
            <div class="lg:col-span-7 space-y-3">
              <div class="flex items-center gap-2 text-[10px] font-ui uppercase tracking-widest text-burgundy">
                <span class="px-2 py-0.5 bg-ink text-gold rounded">Portada Principal</span>
                <span>${escapeHtml(featured.category)}</span>
              </div>
              <h2 class="font-display text-3xl sm:text-5xl font-bold text-ink leading-tight">${escapeHtml(featured.title)}</h2>
              ${featured.subtitle ? `<p class="font-sub italic text-stone text-lg">${escapeHtml(featured.subtitle)}</p>` : ''}
              <p class="text-sm text-ink/85 leading-relaxed">${escapeHtml(stripHtml(featured.body || '').slice(0, 340))}…</p>
              <div class="pt-2 flex flex-wrap items-center gap-4 text-xs font-ui text-stone">
                <span>Por ${escapeHtml(featured.author || 'Redacción')}</span>
                <span>·</span>
                <span>${formatDate(featured.publishedAt || featured.createdAt)}</span>
                <button type="button" onclick="openArticleReader('${featured.id}')" class="px-4 py-2 bg-burgundy text-ivory rounded border border-gold/60 hover:bg-[#6a2f39] uppercase tracking-wider font-semibold">Leer edición completa</button>
              </div>
            </div>
            <div class="lg:col-span-5">
              ${featured.coverImage
                ? `<img src="${escapeHtml(featured.coverImage)}" alt="${escapeHtml(featured.title)}" class="w-full h-64 object-cover rounded aged-frame" onerror="this.style.display='none'" />`
                : `<div class="h-64 rounded bg-parchment aged-frame flex flex-col items-center justify-center p-6 text-center">
                    <span class="w-12 h-12 rounded-full seal-badge text-gold font-display text-2xl flex items-center justify-center mb-2">HC</span>
                    <p class="font-display text-xl font-bold text-ink">Edición en Curso</p>
                    <p class="font-sub italic text-stone text-xs mt-1">${escapeHtml(cfg.motto)}</p>
                  </div>`
              }
            </div>
          </section>
        ` : emptyStateCard(
          'Aún no hay publicaciones en portada',
          'La redacción no ha publicado crónicas todavía. Inicia sesión como personal editorial para redactar y publicar la primera edición.',
          canAccessAdmin(getSession()) ? 'Crear primera publicación' : 'Iniciar sesión editorial',
          canAccessAdmin(getSession()) ? 'openArticleEditor(null)' : "navigateTo('login')"
        )}

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-8">
          <div class="lg:col-span-8 space-y-6">
            <div class="flex items-center justify-between border-b border-gold/50 pb-2">
              <h3 class="font-display text-2xl font-bold text-ink">Últimos Despachos</h3>
              <button type="button" onclick="navigateTo('news')" class="text-xs font-ui text-burgundy hover:underline">Ver todas →</button>
            </div>
            ${secondary.length
              ? `<div class="grid grid-cols-1 md:grid-cols-2 gap-6">${secondary.map(articleCard).join('')}</div>`
              : `<p class="text-sm font-sub italic text-stone bg-ivory/70 p-6 rounded aged-frame">Sin despachos secundarios publicados en este momento.</p>`
            }
          </div>

          <aside class="lg:col-span-4 space-y-6">
            <div class="aged-frame bg-ivory rounded p-5">
              <h3 class="font-display text-xl font-bold text-ink border-b border-gold/40 pb-2 mb-3">Expedientes e Investigaciones</h3>
              ${investigations.length
                ? `<ul class="space-y-3">${investigations.slice(0, 4).map((inv) => `
                    <li class="text-xs border-b border-gold/20 pb-2">
                      <p class="font-ui uppercase text-[10px] text-burgundy">${escapeHtml(inv.code || 'EXP')} · ${escapeHtml(inv.status)}</p>
                      <p class="font-display text-lg font-bold text-ink">${escapeHtml(inv.title)}</p>
                    </li>
                  `).join('')}</ul>`
                : `<p class="text-xs font-sub italic text-stone">Sin investigaciones publicadas.</p>`
              }
            </div>

            <div class="aged-frame bg-ivory rounded p-5">
              <h3 class="font-display text-xl font-bold text-ink border-b border-gold/40 pb-2 mb-3">Agenda del Castillo</h3>
              ${events.length
                ? `<ul class="space-y-2.5">${events.slice(0, 4).map((ev) => `
                    <li class="text-xs flex items-start justify-between gap-2 border-b border-gold/20 pb-2">
                      <div>
                        <p class="font-semibold text-ink">${escapeHtml(ev.title)}</p>
                        <p class="text-stone">${escapeHtml(ev.location || 'Hogwarts')}</p>
                      </div>
                      <span class="font-ui text-[10px] text-burgundy whitespace-nowrap">${formatDate(ev.date)}</span>
                    </li>
                  `).join('')}</ul>`
                : `<p class="text-xs font-sub italic text-stone">No hay eventos programados.</p>`
              }
            </div>

            <div class="aged-frame bg-ink text-parchment rounded p-5">
              <h3 class="font-display text-xl font-bold text-gold mb-2">Buzón de Lectores</h3>
              <p class="text-xs text-parchment/80 leading-relaxed mb-3">Envía una carta, pista o solicitud de corrección a la mesa editorial.</p>
              <button type="button" onclick="navigateTo('owlpost')" class="w-full py-2 bg-burgundy text-ivory border border-gold/60 rounded text-xs font-ui uppercase tracking-wider hover:bg-[#6a2f39]">Abrir Buzón</button>
            </div>
          </aside>
        </div>

        ${galleries.length ? `
          <section class="mt-12">
            <h3 class="font-display text-2xl font-bold text-ink border-b border-gold/50 pb-2 mb-4">Galerías Fotográficas</h3>
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
              ${galleries.slice(0, 3).map((g) => `
                <div class="aged-frame bg-ivory rounded overflow-hidden">
                  ${g.photos && g.photos[0] ? `<img src="${escapeHtml(g.photos[0].url)}" alt="${escapeHtml(g.title)}" class="w-full h-44 object-cover" onerror="this.style.display='none'" />` : ''}
                  <div class="p-4">
                    <p class="font-display text-xl font-bold text-ink">${escapeHtml(g.title)}</p>
                    <p class="text-xs text-stone mt-1">${escapeHtml(g.description || '')}</p>
                  </div>
                </div>
              `).join('')}
            </div>
          </section>
        ` : ''}
      `;
    }

    function renderNews() {
      const categories = DB.read(DB_KEYS.categories, DEFAULT_CATEGORIES);
      const list = getPublishedArticles().filter((a) => state.newsCategory === 'ALL' || a.category === state.newsCategory);
      return `
        ${sectionHeader('Noticias', 'Despachos, crónicas estudiantiles y comunicados oficiales publicados.')}
        <div class="flex flex-wrap gap-2 mb-6 font-ui text-xs">
          <button type="button" onclick="state.newsCategory='ALL';renderSection();" class="px-3 py-1.5 rounded border ${state.newsCategory === 'ALL' ? 'bg-burgundy text-ivory border-gold' : 'bg-ivory text-ink border-gold/40'}">Todas</button>
          ${categories.map((c) => `
            <button type="button" onclick="state.newsCategory='${escapeHtml(c.name)}';renderSection();" class="px-3 py-1.5 rounded border ${state.newsCategory === c.name ? 'bg-burgundy text-ivory border-gold' : 'bg-ivory text-ink border-gold/40'}">${escapeHtml(c.name)}</button>
          `).join('')}
        </div>
        ${list.length
          ? `<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">${list.map(articleCard).join('')}</div>`
          : emptyStateCard('No hay noticias en este filtro', 'Publica una crónica desde el panel editorial o cambia la categoría seleccionada.', canAccessAdmin(getSession()) ? 'Nueva publicación' : '', 'openArticleEditor(null)')
        }
      `;
    }

    function renderHouses() {
      const list = getPublishedArticles().filter((a) => state.houseFilter === 'ALL' || a.house === state.houseFilter);
      const palette = {
        Gryffindor: 'border-burgundy bg-burgundy/10 text-burgundy',
        Slytherin: 'border-emerald-900 bg-emerald-950/10 text-emerald-950',
        Ravenclaw: 'border-sky-900 bg-sky-950/10 text-sky-950',
        Hufflepuff: 'border-amber-700 bg-amber-500/10 text-amber-900',
      };
      return `
        ${sectionHeader('Las cuatro casas', 'Crónicas, torneos y novedades vinculadas a cada casa de Hogwarts.')}
        <div class="grid grid-cols-2 sm:grid-cols-5 gap-3 mb-6 font-ui text-xs">
          <button type="button" onclick="state.houseFilter='ALL';renderSection();" class="p-3 rounded aged-frame font-semibold ${state.houseFilter === 'ALL' ? 'bg-ink text-gold' : 'bg-ivory text-ink'}">Todas las casas</button>
          ${HOUSES.map((h) => `
            <button type="button" onclick="state.houseFilter='${h}';renderSection();" class="p-3 rounded border font-semibold ${palette[h]} ${state.houseFilter === h ? 'ring-2 ring-gold' : ''}">${h}</button>
          `).join('')}
        </div>
        ${list.length
          ? `<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">${list.map(articleCard).join('')}</div>`
          : emptyStateCard('Sin crónicas para esta casa', 'Aún no se han publicado artículos etiquetados con esta casa.', '', '')
        }
      `;
    }

    function renderInvestigations() {
      const list = DB.read(DB_KEYS.investigations, []).filter((i) => i.status === 'Publicado');
      return `
        ${sectionHeader('Investigaciones', 'Expedientes de profundidad, fuentes verificadas y reportajes especiales.')}
        ${list.length ? `
          <div class="space-y-6">
            ${list.map((inv) => `
              <article class="aged-frame bg-ivory rounded p-6">
                <div class="flex flex-wrap items-center justify-between gap-2 text-xs font-ui text-burgundy mb-2">
                  <span class="uppercase tracking-widest font-bold">${escapeHtml(inv.code || 'EXPEDIENTE')}</span>
                  <span>Autor: ${escapeHtml(inv.author || 'Equipo de Investigación')} · ${formatDate(inv.createdAt)}</span>
                </div>
                <h3 class="font-display text-3xl font-bold text-ink">${escapeHtml(inv.title)}</h3>
                <p class="text-sm text-ink/85 mt-3 leading-relaxed">${escapeHtml(inv.summary || '')}</p>
                ${inv.clues ? `<div class="mt-4 p-4 bg-parchment/80 rounded border border-gold/40 text-xs"><p class="font-ui uppercase tracking-wider text-burgundy font-semibold mb-1">Notas y pistas documentadas</p><p>${escapeHtml(inv.clues)}</p></div>` : ''}
              </article>
            `).join('')}
          </div>
        ` : emptyStateCard('No hay investigaciones publicadas', 'Los expedientes redactados por el equipo aparecerán aquí al publicarse.', '', '')}
      `;
    }

    function renderInterviews() {
      const list = DB.read(DB_KEYS.interviews, []).filter((i) => i.status === 'Publicado');
      return `
        ${sectionHeader('Entrevistas', 'Diálogos con estudiantes, profesores y visitantes del castillo.')}
        ${list.length ? `
          <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
            ${list.map((it) => `
              <article class="aged-frame bg-ivory rounded p-6">
                <p class="font-ui text-[10px] uppercase tracking-widest text-burgundy">${escapeHtml(it.roleTitle || 'Entrevistado')}</p>
                <h3 class="font-display text-2xl font-bold text-ink mt-1">${escapeHtml(it.interviewee)}</h3>
                ${it.quote ? `<blockquote class="font-sub italic text-stone border-l-2 border-gold pl-3 my-3">“${escapeHtml(it.quote)}”</blockquote>` : ''}
                <p class="text-sm text-ink/85 leading-relaxed">${escapeHtml(it.summary || '')}</p>
                <p class="text-[11px] font-ui text-stone mt-4">Entrevistador: ${escapeHtml(it.interviewer || 'Redacción')} · ${formatDate(it.createdAt)}</p>
              </article>
            `).join('')}
          </div>
        ` : emptyStateCard('No hay entrevistas publicadas', 'Aún no se han publicado conversaciones en esta sección.', '', '')}
      `;
    }

    function renderOpinion() {
      const list = getPublishedArticles().filter((a) => a.category === 'Opinión' || a.category === 'Comunicados');
      const filtered = list.filter((a) => state.opinionSub === 'ALL' || a.category === state.opinionSub);
      return `
        ${sectionHeader('Opinión y editoriales', 'Columnas estudiantiles, ensayos y comunicados oficiales.')}
        <div class="flex gap-2 mb-6 font-ui text-xs">
          ${['ALL', 'Opinión', 'Comunicados'].map((sub) => `
            <button type="button" onclick="state.opinionSub='${sub}';renderSection();" class="px-3 py-1.5 rounded border ${state.opinionSub === sub ? 'bg-burgundy text-ivory border-gold' : 'bg-ivory text-ink border-gold/40'}">${sub === 'ALL' ? 'Todo' : sub}</button>
          `).join('')}
        </div>
        ${filtered.length
          ? `<div class="grid grid-cols-1 md:grid-cols-2 gap-6">${filtered.map(articleCard).join('')}</div>`
          : emptyStateCard('Sin columnas ni comunicados', 'Publica un artículo en las categorías Opinión o Comunicados para mostrarlo aquí.', '', '')
        }
      `;
    }

    function renderPhotojournalism() {
      const galleries = DB.read(DB_KEYS.galleries, []);
      return `
        ${sectionHeader('Fotoperiodismo', 'Crónica visual de Hogwarts, sus patios y sus protagonistas.')}
        ${galleries.length ? `
          <div class="space-y-8">
            ${galleries.map((g) => `
              <section class="aged-frame bg-ivory rounded p-6">
                <div class="flex flex-wrap items-baseline justify-between gap-2 mb-3">
                  <h3 class="font-display text-2xl font-bold text-ink">${escapeHtml(g.title)}</h3>
                  <span class="text-xs font-ui text-stone">${escapeHtml(g.photographer || 'Fotografía Estudiantil')} · ${formatDate(g.createdAt)}</span>
                </div>
                <p class="text-sm text-stone mb-4">${escapeHtml(g.description || '')}</p>
                <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4">
                  ${(g.photos || []).map((p) => `
                    <figure class="bg-parchment/60 rounded overflow-hidden border border-gold/40">
                      <img src="${escapeHtml(p.url)}" alt="${escapeHtml(p.caption || g.title)}" class="w-full h-52 object-cover" onerror="this.style.display='none'" />
                      ${p.caption ? `<figcaption class="p-2.5 text-xs font-sub italic text-ink">${escapeHtml(p.caption)}</figcaption>` : ''}
                    </figure>
                  `).join('')}
                </div>
              </section>
            `).join('')}
          </div>
        ` : emptyStateCard('Sin galerías fotográficas', 'El equipo de fotoperiodismo aún no ha publicado álbumes.', '', '')}
      `;
    }

    function renderTeam() {
      const team = DB.read(DB_KEYS.team, []);
      return `
        ${sectionHeader('Equipo editorial', 'Miembros activos de la redacción estudiantil.')}
        ${team.length ? `
          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            ${team.map((m) => `
              <div class="aged-frame bg-ivory rounded p-6 text-center">
                ${m.photo ? `<img src="${escapeHtml(m.photo)}" alt="${escapeHtml(m.name)}" class="w-24 h-24 rounded-full object-cover mx-auto mb-3 border-2 border-gold" onerror="this.style.display='none'" />` : `<div class="w-20 h-20 rounded-full seal-badge text-gold font-display text-2xl flex items-center justify-center mx-auto mb-3">${escapeHtml((m.name || 'HC').slice(0, 2).toUpperCase())}</div>`}
                <h3 class="font-display text-2xl font-bold text-ink">${escapeHtml(m.name)}</h3>
                <p class="font-ui text-xs uppercase tracking-widest text-burgundy mt-1">${escapeHtml(m.roleTitle || 'Redacción')}</p>
                <p class="text-xs text-stone mt-1">${escapeHtml(m.house || 'Hogwarts')}</p>
                ${m.bio ? `<p class="text-sm text-ink/85 mt-3">${escapeHtml(m.bio)}</p>` : ''}
              </div>
            `).join('')}
          </div>
        ` : emptyStateCard('Equipo editorial por configurar', 'Agrega integrantes desde el panel de administración.', '', '')}
      `;
    }

    function renderEvents() {
      const events = DB.read(DB_KEYS.events, []).sort((a, b) => new Date(a.date) - new Date(b.date));
      return `
        ${sectionHeader('Eventos', 'Calendario escolar, ceremonias, partidos y convocatorias.')}
        <div class="flex gap-2 mb-6 font-ui text-xs">
          <button type="button" onclick="state.calendarView='month';renderSection();" class="px-3 py-1.5 rounded border ${state.calendarView === 'month' ? 'bg-burgundy text-ivory border-gold' : 'bg-ivory text-ink border-gold/40'}">Agenda</button>
          <button type="button" onclick="state.calendarView='list';renderSection();" class="px-3 py-1.5 rounded border ${state.calendarView === 'list' ? 'bg-burgundy text-ivory border-gold' : 'bg-ivory text-ink border-gold/40'}">Listado</button>
        </div>
        ${events.length ? `
          <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
            ${events.map((ev) => `
              <div class="aged-frame bg-ivory rounded p-5 flex items-start gap-4">
                <div class="w-16 shrink-0 bg-ink text-gold rounded p-2 text-center font-ui">
                  <p class="text-[10px] uppercase">${new Date(ev.date).toLocaleDateString('es-ES', { month: 'short' })}</p>
                  <p class="text-xl font-bold leading-tight">${new Date(ev.date).getDate() || '—'}</p>
                </div>
                <div>
                  <h3 class="font-display text-2xl font-bold text-ink">${escapeHtml(ev.title)}</h3>
                  <p class="text-xs font-ui text-burgundy">${escapeHtml(ev.location || 'Hogwarts')}</p>
                  <p class="text-sm text-ink/85 mt-2">${escapeHtml(ev.description || '')}</p>
                </div>
              </div>
            `).join('')}
          </div>
        ` : emptyStateCard('No hay eventos registrados', 'La agenda escolar se actualizará cuando se añadan eventos en administración.', '', '')}
      `;
    }

    function renderArchives() {
      const published = getPublishedArticles();
      const grouped = {};
      for (const a of published) {
        const key = a.edition || DB.read(DB_KEYS.config, DEFAULT_CONFIG).edition || 'Edición N.º 01';
        (grouped[key] = grouped[key] || []).push(a);
      }
      const keys = Object.keys(grouped);
      return `
        ${sectionHeader('Hemeroteca', 'Archivo cronológico de ediciones y crónicas publicadas.')}
        ${keys.length ? `
          <div class="space-y-8">
            ${keys.map((ed) => `
              <section class="aged-frame bg-ivory rounded p-6">
                <h3 class="font-display text-2xl font-bold text-burgundy border-b border-gold/40 pb-2 mb-4">${escapeHtml(ed)}</h3>
                <div class="divide-y divide-gold/25">
                  ${grouped[ed].map((a) => `
                    <div class="py-3 flex flex-wrap items-center justify-between gap-2">
                      <div>
                        <button type="button" onclick="openArticleReader('${a.id}')" class="font-display text-xl font-bold text-ink hover:text-burgundy text-left">${escapeHtml(a.title)}</button>
                        <p class="text-xs font-ui text-stone">${escapeHtml(a.category)} · ${escapeHtml(a.author || 'Redacción')}</p>
                      </div>
                      <span class="text-xs font-ui text-stone">${formatDate(a.publishedAt || a.createdAt)}</span>
                    </div>
                  `).join('')}
                </div>
              </section>
            `).join('')}
          </div>
        ` : emptyStateCard('Hemeroteca vacía', 'Aún no existen ediciones archivadas con artículos publicados.', '', '')}
      `;
    }

    function renderOwlPost() {
      const publicLetters = DB.read(DB_KEYS.owlpost, []).filter((m) => m.publicApproved);
      return `
        ${sectionHeader('Buzón de lectores', 'Envía cartas, sugerencias, pistas o solicitudes de corrección a la mesa editorial.')}
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-8">
          <form onsubmit="submitOwlPost(event)" class="lg:col-span-6 aged-frame bg-ivory rounded p-6 space-y-4">
            <h3 class="font-display text-2xl font-bold text-ink">Despachar una lechuza</h3>
            <div>
              <label class="block text-xs font-ui uppercase text-stone mb-1">Nombre o seudónimo</label>
              <input name="sender" required class="w-full px-3 py-2 text-sm bg-parchment/50 border border-gold/60 rounded" />
            </div>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              <div>
                <label class="block text-xs font-ui uppercase text-stone mb-1">Casa</label>
                <select name="house" class="w-full px-3 py-2 text-sm bg-parchment/50 border border-gold/60 rounded">
                  <option value="Hogwarts">Hogwarts</option>
                  ${HOUSES.map((h) => `<option value="${h}">${h}</option>`).join('')}
                </select>
              </div>
              <div>
                <label class="block text-xs font-ui uppercase text-stone mb-1">Tipo de envío</label>
                <select name="type" class="w-full px-3 py-2 text-sm bg-parchment/50 border border-gold/60 rounded">
                  <option value="Carta al editor">Carta al editor</option>
                  <option value="Pista o rumor">Pista o rumor</option>
                  <option value="Corrección">Corrección</option>
                </select>
              </div>
            </div>
            <div>
              <label class="block text-xs font-ui uppercase text-stone mb-1">Mensaje</label>
              <textarea name="message" rows="5" required class="w-full px-3 py-2 text-sm bg-parchment/50 border border-gold/60 rounded"></textarea>
            </div>
            <button type="submit" class="px-5 py-2.5 bg-burgundy text-ivory border border-gold/60 rounded text-xs font-ui uppercase tracking-wider font-semibold hover:bg-[#6a2f39]">Enviar al despacho</button>
          </form>

          <div class="lg:col-span-6 space-y-4">
            <h3 class="font-display text-2xl font-bold text-ink">Cartas aprobadas por redacción</h3>
            ${publicLetters.length ? publicLetters.map((m) => `
              <div class="aged-frame bg-ivory rounded p-5">
                <div class="flex items-center justify-between text-[11px] font-ui text-burgundy mb-1">
                  <span>${escapeHtml(m.type)} · ${escapeHtml(m.house)}</span>
                  <span>${formatDate(m.createdAt)}</span>
                </div>
                <p class="font-display text-xl font-bold text-ink">${escapeHtml(m.sender)}</p>
                <p class="text-sm text-ink/85 mt-2">${escapeHtml(m.message)}</p>
              </div>
            `).join('') : `<p class="text-sm font-sub italic text-stone bg-ivory/70 p-6 rounded aged-frame">No hay cartas públicas aprobadas todavía.</p>`}
          </div>
        </div>
      `;
    }

    function submitOwlPost(e) {
      e.preventDefault();
      const fd = new FormData(e.target);
      const list = DB.read(DB_KEYS.owlpost, []);
      list.unshift({
        id: 'owl-' + Date.now(),
        sender: fd.get('sender').trim(),
        house: fd.get('house'),
        type: fd.get('type'),
        message: fd.get('message').trim(),
        status: 'Pendiente',
        publicApproved: false,
        createdAt: new Date().toISOString(),
      });
      DB.write(DB_KEYS.owlpost, list);
      logAudit('OWLPOST_SUBMIT', fd.get('sender'), fd.get('type'));
      e.target.reset();
      showToast('Tu carta ha sido enviada al buzón editorial.');
    }

    // =========================================================================
    // 6. AUTHENTICATION & ACCESS REQUESTS
    // =========================================================================
    function renderLogin() {
      const cfg = DB.read(DB_KEYS.config, DEFAULT_CONFIG);
      const user = getSession();
      return `
        <div class="max-w-2xl mx-auto">
          ${sectionHeader('Acceso Editorial y Lectores', 'Autenticación segura con contraseña cifrada o PIN de propietario.')}
          ${cfg.lockdown ? `<div class="mb-5 p-4 rounded bg-burgundy text-ivory border border-gold text-xs font-ui">BLOQUEO DE EMERGENCIA ACTIVO: solo el propietario del Chronicle puede iniciar sesión.</div>` : ''}
          ${user ? `
            <div class="aged-frame bg-ivory rounded p-6 mb-6 flex flex-wrap items-center justify-between gap-4">
              <div>
                <p class="text-xs font-ui uppercase text-burgundy">Sesión activa</p>
                <p class="font-display text-2xl font-bold text-ink">${escapeHtml(user.name)} (${escapeHtml(user.role)})</p>
              </div>
              <div class="flex gap-2">
                ${canAccessAdmin(user) ? `<button type="button" onclick="navigateTo('admin')" class="px-4 py-2 bg-ink text-gold rounded text-xs font-ui uppercase">Ir a Administración</button>` : ''}
                <button type="button" onclick="logoutUser()" class="px-4 py-2 bg-burgundy text-ivory rounded text-xs font-ui uppercase">Cerrar sesión</button>
              </div>
            </div>
          ` : ''}

          <div class="flex gap-2 mb-4 font-ui text-xs">
            <button type="button" onclick="state.authTab='login';renderSection();" class="px-4 py-2 rounded border ${state.authTab === 'login' ? 'bg-burgundy text-ivory border-gold' : 'bg-ivory text-ink border-gold/40'}">Iniciar sesión</button>
            <button type="button" onclick="state.authTab='request';renderSection();" class="px-4 py-2 rounded border ${state.authTab === 'request' ? 'bg-burgundy text-ivory border-gold' : 'bg-ivory text-ink border-gold/40'}">Solicitar acceso</button>
          </div>

          ${state.authTab === 'login' ? `
            <form onsubmit="handleLogin(event)" class="aged-frame bg-ivory rounded p-6 space-y-4">
              <div>
                <label class="block text-xs font-ui uppercase text-stone mb-1">Correo electrónico</label>
                <input name="email" type="email" required placeholder="usuario@hogwarts.edu" class="w-full px-3 py-2 text-sm bg-parchment/50 border border-gold/60 rounded" />
              </div>
              <div>
                <label class="block text-xs font-ui uppercase text-stone mb-1">Contraseña</label>
                <input name="password" type="password" required class="w-full px-3 py-2 text-sm bg-parchment/50 border border-gold/60 rounded" />
              </div>
              <div>
                <label class="block text-xs font-ui uppercase text-stone mb-1">PIN de propietario (opcional)</label>
                <input name="pin" type="password" maxlength="8" placeholder="Solo si eres el propietario" class="w-full px-3 py-2 text-sm bg-parchment/50 border border-gold/60 rounded" />
              </div>
              <button type="submit" class="w-full py-2.5 bg-burgundy text-ivory border border-gold/60 rounded text-xs font-ui uppercase tracking-wider font-semibold hover:bg-[#6a2f39]">Entrar</button>
            </form>
          ` : `
            <form onsubmit="handleAccessRequest(event)" class="aged-frame bg-ivory rounded p-6 space-y-4">
              <div>
                <label class="block text-xs font-ui uppercase text-stone mb-1">Nombre completo</label>
                <input name="name" required class="w-full px-3 py-2 text-sm bg-parchment/50 border border-gold/60 rounded" />
              </div>
              <div>
                <label class="block text-xs font-ui uppercase text-stone mb-1">Correo electrónico</label>
                <input name="email" type="email" required class="w-full px-3 py-2 text-sm bg-parchment/50 border border-gold/60 rounded" />
              </div>
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                <div>
                  <label class="block text-xs font-ui uppercase text-stone mb-1">Casa</label>
                  <select name="house" class="w-full px-3 py-2 text-sm bg-parchment/50 border border-gold/60 rounded">
                    ${HOUSES.map((h) => `<option value="${h}">${h}</option>`).join('')}
                  </select>
                </div>
                <div>
                  <label class="block text-xs font-ui uppercase text-stone mb-1">Rol solicitado</label>
                  <select name="role" class="w-full px-3 py-2 text-sm bg-parchment/50 border border-gold/60 rounded">
                    <option value="${ROLES.REPORTER}">${ROLES.REPORTER}</option>
                    <option value="${ROLES.PHOTOGRAPHER}">${ROLES.PHOTOGRAPHER}</option>
                    <option value="${ROLES.EDITOR}">${ROLES.EDITOR}</option>
                    <option value="${ROLES.READER}">${ROLES.READER}</option>
                  </select>
                </div>
              </div>
              <div>
                <label class="block text-xs font-ui uppercase text-stone mb-1">Motivación</label>
                <textarea name="reason" rows="3" required class="w-full px-3 py-2 text-sm bg-parchment/50 border border-gold/60 rounded"></textarea>
              </div>
              <button type="submit" class="w-full py-2.5 bg-ink text-gold border border-gold rounded text-xs font-ui uppercase tracking-wider font-semibold">Enviar solicitud</button>
            </form>
          `}
        </div>
      `;
    }

    async function handleLogin(e) {
      e.preventDefault();
      const fd = new FormData(e.target);
      const email = fd.get('email').trim().toLowerCase();
      const password = fd.get('password');
      const pin = (fd.get('pin') || '').trim();
      const cfg = DB.read(DB_KEYS.config, DEFAULT_CONFIG);
      const users = DB.read(DB_KEYS.users, []);
      const user = users.find((u) => u.email.toLowerCase() === email);

      if (!user) return showToast('Credenciales inválidas.', 'err');
      if (cfg.lockdown && !user.isOwner) return showToast('Bloqueo activo: acceso restringido al propietario.', 'err');
      if (user.status !== 'ACTIVE') return showToast('Cuenta suspendida o inactiva.', 'err');

      const hash = await hashPassword(password, user.salt);
      if (hash !== user.passwordHash) return showToast('Contraseña incorrecta.', 'err');

      if (user.isOwner && user.pinHash) {
        if (!pin) return showToast('El propietario debe ingresar su PIN.', 'err');
        const pinH = await hashPassword(pin, user.salt);
        if (pinH !== user.pinHash) return showToast('PIN de propietario incorrecto.', 'err');
      }

      const token = randomHex(16);
      user.sessionToken = token;
      DB.write(DB_KEYS.users, users);
      DB.write(DB_KEYS.session, { userId: user.id, token, at: new Date().toISOString() });
      logAudit('LOGIN', user.email, 'Inicio de sesión exitoso.');
      showToast(`Bienvenido, ${user.name}.`);
      navigateTo(canAccessAdmin(user) ? 'admin' : 'home');
    }

    function logoutUser() {
      const s = DB.read(DB_KEYS.session, null);
      if (s?.userId) {
        const users = DB.read(DB_KEYS.users, []);
        const u = users.find((x) => x.id === s.userId);
        if (u) {
          delete u.sessionToken;
          DB.write(DB_KEYS.users, users);
          logAudit('LOGOUT', u.email, 'Sesión cerrada.');
        }
      }
      localStorage.removeItem(DB_KEYS.session);
      showToast('Sesión cerrada.');
      navigateTo('home');
    }

    function handleAccessRequest(e) {
      e.preventDefault();
      const fd = new FormData(e.target);
      const reqs = DB.read(DB_KEYS.requests, []);
      reqs.unshift({
        id: 'req-' + Date.now(),
        name: fd.get('name').trim(),
        email: fd.get('email').trim().toLowerCase(),
        house: fd.get('house'),
        role: fd.get('role'),
        reason: fd.get('reason').trim(),
        status: 'PENDING',
        createdAt: new Date().toISOString(),
      });
      DB.write(DB_KEYS.requests, reqs);
      logAudit('ACCESS_REQUEST', fd.get('email'), `Rol: ${fd.get('role')}`);
      e.target.reset();
      showToast('Solicitud enviada. Un administrador la revisará.');
    }

    // =========================================================================
    // 7. MODALS: ARTICLE READER & RICH EDITOR
    // =========================================================================
    function openModal(html) {
      document.getElementById('modal-card').innerHTML = html;
      document.getElementById('modal-backdrop').classList.remove('hidden');
    }

    function closeModal() {
      document.getElementById('modal-backdrop').classList.add('hidden');
      document.getElementById('modal-card').innerHTML = '';
    }

    function openArticleReader(id) {
      const a = DB.read(DB_KEYS.articles, []).find((x) => x.id === id);
      if (!a) return;
      openModal(`
        <div class="p-6 sm:p-8">
          <div class="flex items-start justify-between gap-4 border-b border-gold/40 pb-4 mb-5">
            <div>
              <p class="font-ui text-[10px] uppercase tracking-widest text-burgundy">${escapeHtml(a.category)} · ${escapeHtml(a.house || 'Hogwarts')}</p>
              <h2 class="font-display text-3xl sm:text-4xl font-bold text-ink mt-1">${escapeHtml(a.title)}</h2>
              ${a.subtitle ? `<p class="font-sub italic text-stone mt-1">${escapeHtml(a.subtitle)}</p>` : ''}
              <p class="text-xs font-ui text-stone mt-2">Por ${escapeHtml(a.author || 'Redacción')} · ${formatDate(a.publishedAt || a.createdAt)}</p>
            </div>
            <button type="button" onclick="closeModal()" class="px-3 py-1 bg-ink text-gold rounded text-xs font-ui">Cerrar ✕</button>
          </div>
          ${a.coverImage ? `<img src="${escapeHtml(a.coverImage)}" alt="${escapeHtml(a.title)}" class="w-full max-h-96 object-cover rounded aged-frame mb-6" onerror="this.style.display='none'" />` : ''}
          <div class="prose max-w-none text-sm leading-relaxed text-ink space-y-3">${a.body || ''}</div>
        </div>
      `);
    }

    function execEditorCmd(cmd, value = null) {
      document.execCommand(cmd, false, value);
    }

    function openArticleEditor(id) {
      const user = getSession();
      if (!canAccessAdmin(user)) return showToast('No tienes permisos para redactar.', 'err');
      const categories = DB.read(DB_KEYS.categories, DEFAULT_CATEGORIES);
      const cfg = DB.read(DB_KEYS.config, DEFAULT_CONFIG);
      const existing = id ? DB.read(DB_KEYS.articles, []).find((a) => a.id === id) : null;

      openModal(`
        <form onsubmit="saveArticle(event, ${existing ? `'${existing.id}'` : 'null'})" class="p-6 sm:p-8 space-y-4">
          <div class="flex items-center justify-between border-b border-gold/40 pb-3">
            <h2 class="font-display text-3xl font-bold text-ink">${existing ? 'Editar publicación' : 'Nueva publicación'}</h2>
            <button type="button" onclick="closeModal()" class="px-3 py-1 bg-ink text-gold rounded text-xs font-ui">✕</button>
          </div>
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
            <div>
              <label class="block text-xs font-ui uppercase text-stone mb-1">Título</label>
              <input name="title" required value="${escapeHtml(existing?.title || '')}" class="w-full px-3 py-2 text-sm bg-parchment/50 border border-gold/60 rounded" />
            </div>
            <div>
              <label class="block text-xs font-ui uppercase text-stone mb-1">Subtítulo</label>
              <input name="subtitle" value="${escapeHtml(existing?.subtitle || '')}" class="w-full px-3 py-2 text-sm bg-parchment/50 border border-gold/60 rounded" />
            </div>
          </div>
          <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
            <div>
              <label class="block text-xs font-ui uppercase text-stone mb-1">Categoría</label>
              <select name="category" class="w-full px-3 py-2 text-sm bg-parchment/50 border border-gold/60 rounded">
                ${categories.map((c) => `<option value="${escapeHtml(c.name)}" ${existing?.category === c.name ? 'selected' : ''}>${escapeHtml(c.name)}</option>`).join('')}
              </select>
            </div>
            <div>
              <label class="block text-xs font-ui uppercase text-stone mb-1">Casa</label>
              <select name="house" class="w-full px-3 py-2 text-sm bg-parchment/50 border border-gold/60 rounded">
                <option value="">General / Todas</option>
                ${HOUSES.map((h) => `<option value="${h}" ${existing?.house === h ? 'selected' : ''}>${h}</option>`).join('')}
              </select>
            </div>
            <div>
              <label class="block text-xs font-ui uppercase text-stone mb-1">Estado</label>
              <select name="status" class="w-full px-3 py-2 text-sm bg-parchment/50 border border-gold/60 rounded">
                <option value="Borrador" ${existing?.status === 'Borrador' ? 'selected' : ''}>Borrador</option>
                <option value="En revisión" ${existing?.status === 'En revisión' ? 'selected' : ''}>En revisión</option>
                <option value="Programado" ${existing?.status === 'Programado' ? 'selected' : ''}>Programado</option>
                ${canPublish(user) ? `<option value="Publicado" ${existing?.status === 'Publicado' ? 'selected' : ''}>Publicado</option>` : ''}
                <option value="Archivado" ${existing?.status === 'Archivado' ? 'selected' : ''}>Archivado</option>
              </select>
            </div>
          </div>
          <div class="grid grid-cols-1 sm:grid-cols-3 gap-4 items-end">
            <div>
              <label class="block text-xs font-ui uppercase text-stone mb-1">Edición</label>
              <input name="edition" value="${escapeHtml(existing?.edition || cfg.edition)}" class="w-full px-3 py-2 text-sm bg-parchment/50 border border-gold/60 rounded" />
            </div>
            <div>
              <label class="block text-xs font-ui uppercase text-stone mb-1">Fecha programada</label>
              <input name="scheduledAt" type="datetime-local" value="${existing?.scheduledAt ? existing.scheduledAt.slice(0, 16) : ''}" class="w-full px-3 py-2 text-sm bg-parchment/50 border border-gold/60 rounded" />
            </div>
            <label class="flex items-center gap-2 text-xs font-ui pb-2">
              <input name="featured" type="checkbox" ${existing?.featured ? 'checked' : ''} />
              Destacar en portada
            </label>
          </div>
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 items-end">
            <div>
              <label class="block text-xs font-ui uppercase text-stone mb-1">Imagen de portada (URL)</label>
              <input id="art-cover-url" name="coverImage" value="${escapeHtml(existing?.coverImage || '')}" placeholder="https://..." class="w-full px-3 py-2 text-sm bg-parchment/50 border border-gold/60 rounded" />
            </div>
            <div>
              <label class="block text-xs font-ui uppercase text-stone mb-1">O subir archivo local</label>
              <input type="file" accept="image/*" onchange="handleFileToDataUrl(this, (url) => document.getElementById('art-cover-url').value = url)" class="text-xs font-ui" />
            </div>
          </div>
          <div>
            <label class="block text-xs font-ui uppercase text-stone mb-1">Cuerpo de la crónica</label>
            <div class="flex flex-wrap gap-1 mb-1.5 font-ui text-xs">
              <button type="button" onclick="execEditorCmd('bold')" class="px-2.5 py-1 bg-parchment border border-gold/50 rounded font-bold">B</button>
              <button type="button" onclick="execEditorCmd('italic')" class="px-2.5 py-1 bg-parchment border border-gold/50 rounded italic">I</button>
              <button type="button" onclick="execEditorCmd('insertUnorderedList')" class="px-2.5 py-1 bg-parchment border border-gold/50 rounded">• Lista</button>
              <button type="button" onclick="execEditorCmd('formatBlock','blockquote')" class="px-2.5 py-1 bg-parchment border border-gold/50 rounded">Cita</button>
            </div>
            <div id="art-rich-body" contenteditable="true" data-placeholder="Escribe aquí el cuerpo de la noticia..." class="rich-editor min-h-[180px] p-3 bg-parchment/40 border border-gold/60 rounded text-sm focus:outline-none">${existing?.body || ''}</div>
          </div>
          <div class="flex justify-end gap-2 pt-2">
            <button type="button" onclick="closeModal()" class="px-4 py-2 bg-parchment border border-gold/50 rounded text-xs font-ui">Cancelar</button>
            <button type="submit" class="px-5 py-2 bg-burgundy text-ivory border border-gold rounded text-xs font-ui uppercase font-semibold">Guardar publicación</button>
          </div>
        </form>
      `);
    }

    function saveArticle(e, existingId) {
      e.preventDefault();
      const user = getSession();
      if (!canAccessAdmin(user)) return;
      const fd = new FormData(e.target);
      const articles = DB.read(DB_KEYS.articles, []);
      const body = document.getElementById('art-rich-body').innerHTML.trim();
      let status = fd.get('status');
      if (status === 'Publicado' && !canPublish(user)) {
        status = 'En revisión';
        showToast('Tu rol envía la publicación a revisión editorial.', 'err');
      }
      const payload = {
        title: fd.get('title').trim(),
        subtitle: fd.get('subtitle').trim(),
        category: fd.get('category'),
        house: fd.get('house'),
        status,
        edition: fd.get('edition').trim(),
        scheduledAt: fd.get('scheduledAt') || '',
        featured: !!fd.get('featured'),
        coverImage: fd.get('coverImage').trim(),
        body,
        author: user.name,
      };
      if (existingId) {
        const idx = articles.findIndex((a) => a.id === existingId);
        if (idx >= 0) {
          articles[idx] = {
            ...articles[idx],
            ...payload,
            publishedAt: status === 'Publicado' ? (articles[idx].publishedAt || new Date().toISOString()) : articles[idx].publishedAt,
            updatedAt: new Date().toISOString(),
          };
          logAudit('ARTICLE_UPDATE', payload.title, `Estado: ${status}`);
        }
      } else {
        articles.unshift({
          id: 'art-' + Date.now(),
          ...payload,
          createdAt: new Date().toISOString(),
          publishedAt: status === 'Publicado' ? new Date().toISOString() : '',
        });
        logAudit('ARTICLE_CREATE', payload.title, `Estado: ${status}`);
      }
      DB.write(DB_KEYS.articles, articles);
      closeModal();
      showToast('Publicación guardada.');
      renderSection();
    }

    function handleFileToDataUrl(input, cb) {
      const file = input.files?.[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = () => cb(reader.result);
      reader.readAsDataURL(file);
    }

    // =========================================================================
    // 8. ADMINISTRATION PANEL (12 TABS)
    // =========================================================================
    const ADMIN_TABS = [
      { id: 'summary', label: 'Resumen' },
      { id: 'articles', label: 'Publicaciones' },
      { id: 'categories', label: 'Categorías' },
      { id: 'investigations', label: 'Investigaciones' },
      { id: 'interviews', label: 'Entrevistas' },
      { id: 'galleries', label: 'Galerías' },
      { id: 'team', label: 'Equipo' },
      { id: 'events', label: 'Eventos' },
      { id: 'owlpost', label: 'Buzón' },
      { id: 'requests', label: 'Solicitudes' },
      { id: 'users', label: 'Usuarios y roles' },
      { id: 'config', label: 'Configuración y auditoría' },
    ];

    function renderAdmin() {
      const user = getSession();
      if (!canAccessAdmin(user)) return renderLogin();
      return `
        ${sectionHeader('Panel de administración', `Sesión: ${user.name} · ${user.role}`)}
        <div class="flex flex-wrap gap-1.5 mb-6 font-ui text-xs">
          ${ADMIN_TABS.map((t) => `
            <button type="button" onclick="state.adminTab='${t.id}';renderSection();" class="px-3 py-1.5 rounded border ${state.adminTab === t.id ? 'bg-ink text-gold border-gold font-semibold' : 'bg-ivory text-ink border-gold/40'}">${t.label}</button>
          `).join('')}
        </div>
        <div class="aged-frame bg-ivory rounded p-6">${renderAdminTab(user)}</div>
      `;
    }

    function renderAdminTab(user) {
      switch (state.adminTab) {
        case 'summary': {
          const arts = DB.read(DB_KEYS.articles, []);
          const reqs = DB.read(DB_KEYS.requests, []).filter((r) => r.status === 'PENDING');
          const owls = DB.read(DB_KEYS.owlpost, []).filter((m) => m.status === 'Pendiente');
          return `
            <div class="grid grid-cols-2 sm:grid-cols-4 gap-4">
              <div class="p-4 bg-parchment/70 rounded border border-gold/40"><p class="text-xs font-ui text-stone">Publicados</p><p class="font-display text-3xl font-bold">${arts.filter((a) => a.status === 'Publicado').length}</p></div>
              <div class="p-4 bg-parchment/70 rounded border border-gold/40"><p class="text-xs font-ui text-stone">Borradores / Revisión</p><p class="font-display text-3xl font-bold">${arts.filter((a) => ['Borrador', 'En revisión'].includes(a.status)).length}</p></div>
              <div class="p-4 bg-parchment/70 rounded border border-gold/40"><p class="text-xs font-ui text-stone">Solicitudes pendientes</p><p class="font-display text-3xl font-bold">${reqs.length}</p></div>
              <div class="p-4 bg-parchment/70 rounded border border-gold/40"><p class="text-xs font-ui text-stone">Cartas en buzón</p><p class="font-display text-3xl font-bold">${owls.length}</p></div>
            </div>
          `;
        }
        case 'articles': {
          const arts = DB.read(DB_KEYS.articles, []);
          return `
            <div class="flex justify-between items-center mb-4">
              <h3 class="font-display text-2xl font-bold">Gestión de publicaciones</h3>
              <button type="button" onclick="openArticleEditor(null)" class="px-4 py-2 bg-burgundy text-ivory rounded text-xs font-ui uppercase">+ Nueva</button>
            </div>
            <div class="overflow-x-auto">
              <table class="w-full text-xs font-ui text-left">
                <thead class="border-b border-gold/50 text-stone uppercase"><tr><th class="py-2">Título</th><th>Categoría</th><th>Estado</th><th class="text-right">Acciones</th></tr></thead>
                <tbody class="divide-y divide-gold/25">
                  ${arts.map((a) => `
                    <tr>
                      <td class="py-2.5 font-semibold">${escapeHtml(a.title)}</td>
                      <td>${escapeHtml(a.category)}</td>
                      <td>${escapeHtml(a.status)}</td>
                      <td class="text-right space-x-2">
                        <button type="button" onclick="openArticleEditor('${a.id}')" class="text-burgundy underline">Editar</button>
                        ${canPublish(user) ? `<button type="button" onclick="deleteArticle('${a.id}')" class="text-red-800 underline">Eliminar</button>` : ''}
                      </td>
                    </tr>
                  `).join('')}
                </tbody>
              </table>
            </div>
          `;
        }
        case 'categories': {
          const cats = DB.read(DB_KEYS.categories, DEFAULT_CATEGORIES);
          return `
            <form onsubmit="addCategory(event)" class="flex flex-wrap gap-2 mb-5">
              <input name="name" required placeholder="Nueva categoría" class="px-3 py-2 text-xs bg-parchment/60 border border-gold/60 rounded" />
              <input name="description" placeholder="Descripción" class="flex-1 px-3 py-2 text-xs bg-parchment/60 border border-gold/60 rounded" />
              <button type="submit" class="px-4 py-2 bg-burgundy text-ivory rounded text-xs font-ui uppercase">Agregar</button>
            </form>
            <ul class="divide-y divide-gold/25 text-sm">
              ${cats.map((c) => `<li class="py-2 flex justify-between"><span><strong>${escapeHtml(c.name)}</strong> — <span class="text-stone text-xs">${escapeHtml(c.description || '')}</span></span></li>`).join('')}
            </ul>
          `;
        }
        case 'investigations': {
          const list = DB.read(DB_KEYS.investigations, []);
          return `
            <form onsubmit="saveInvestigation(event)" class="grid grid-cols-1 sm:grid-cols-2 gap-3 mb-6 p-4 bg-parchment/50 rounded border border-gold/40">
              <input name="code" placeholder="Código (ej. EXP-01)" class="px-3 py-2 text-xs bg-ivory border border-gold/60 rounded" />
              <input name="title" required placeholder="Título de investigación" class="px-3 py-2 text-xs bg-ivory border border-gold/60 rounded" />
              <select name="status" class="px-3 py-2 text-xs bg-ivory border border-gold/60 rounded"><option value="Borrador">Borrador</option><option value="Publicado">Publicado</option></select>
              <input name="clues" placeholder="Pistas o notas" class="px-3 py-2 text-xs bg-ivory border border-gold/60 rounded" />
              <textarea name="summary" rows="2" required placeholder="Resumen" class="sm:col-span-2 px-3 py-2 text-xs bg-ivory border border-gold/60 rounded"></textarea>
              <button type="submit" class="sm:col-span-2 py-2 bg-burgundy text-ivory rounded text-xs font-ui uppercase">Guardar investigación</button>
            </form>
            <div class="space-y-2 text-xs font-ui">${list.map((i) => `<div class="p-3 bg-parchment/40 rounded flex justify-between"><span><strong>${escapeHtml(i.title)}</strong> (${escapeHtml(i.status)})</span><button type="button" onclick="deleteItem('${DB_KEYS.investigations}','${i.id}')" class="text-red-800 underline">Eliminar</button></div>`).join('')}</div>
          `;
        }
        case 'interviews': {
          const list = DB.read(DB_KEYS.interviews, []);
          return `
            <form onsubmit="saveInterview(event)" class="grid grid-cols-1 sm:grid-cols-2 gap-3 mb-6 p-4 bg-parchment/50 rounded border border-gold/40">
              <input name="interviewee" required placeholder="Entrevistado" class="px-3 py-2 text-xs bg-ivory border border-gold/60 rounded" />
              <input name="roleTitle" placeholder="Cargo o casa" class="px-3 py-2 text-xs bg-ivory border border-gold/60 rounded" />
              <input name="quote" placeholder="Cita destacada" class="px-3 py-2 text-xs bg-ivory border border-gold/60 rounded" />
              <select name="status" class="px-3 py-2 text-xs bg-ivory border border-gold/60 rounded"><option value="Borrador">Borrador</option><option value="Publicado">Publicado</option></select>
              <textarea name="summary" rows="2" required placeholder="Resumen de la entrevista" class="sm:col-span-2 px-3 py-2 text-xs bg-ivory border border-gold/60 rounded"></textarea>
              <button type="submit" class="sm:col-span-2 py-2 bg-burgundy text-ivory rounded text-xs font-ui uppercase">Guardar entrevista</button>
            </form>
            <div class="space-y-2 text-xs font-ui">${list.map((i) => `<div class="p-3 bg-parchment/40 rounded flex justify-between"><span><strong>${escapeHtml(i.interviewee)}</strong> (${escapeHtml(i.status)})</span><button type="button" onclick="deleteItem('${DB_KEYS.interviews}','${i.id}')" class="text-red-800 underline">Eliminar</button></div>`).join('')}</div>
          `;
        }
        case 'galleries': {
          if (!canManageGalleries(user)) return '<p class="text-xs font-ui text-stone">Sin permisos para gestionar galerías.</p>';
          const list = DB.read(DB_KEYS.galleries, []);
          return `
            <form onsubmit="saveGallery(event)" class="grid grid-cols-1 sm:grid-cols-2 gap-3 mb-6 p-4 bg-parchment/50 rounded border border-gold/40">
              <input name="title" required placeholder="Título de galería" class="px-3 py-2 text-xs bg-ivory border border-gold/60 rounded" />
              <input name="photoUrl" required placeholder="URL de fotografía" class="px-3 py-2 text-xs bg-ivory border border-gold/60 rounded" />
              <input name="caption" placeholder="Pie de foto" class="px-3 py-2 text-xs bg-ivory border border-gold/60 rounded" />
              <input name="description" placeholder="Descripción" class="px-3 py-2 text-xs bg-ivory border border-gold/60 rounded" />
              <button type="submit" class="sm:col-span-2 py-2 bg-burgundy text-ivory rounded text-xs font-ui uppercase">Publicar galería</button>
            </form>
            <div class="space-y-2 text-xs font-ui">${list.map((g) => `<div class="p-3 bg-parchment/40 rounded flex justify-between"><span><strong>${escapeHtml(g.title)}</strong></span><button type="button" onclick="deleteItem('${DB_KEYS.galleries}','${g.id}')" class="text-red-800 underline">Eliminar</button></div>`).join('')}</div>
          `;
        }
        case 'team': {
          const list = DB.read(DB_KEYS.team, []);
          return `
            <form onsubmit="saveTeamMember(event)" class="grid grid-cols-1 sm:grid-cols-3 gap-3 mb-6 p-4 bg-parchment/50 rounded border border-gold/40">
              <input name="name" required placeholder="Nombre" class="px-3 py-2 text-xs bg-ivory border border-gold/60 rounded" />
              <input name="roleTitle" required placeholder="Cargo editorial" class="px-3 py-2 text-xs bg-ivory border border-gold/60 rounded" />
              <select name="house" class="px-3 py-2 text-xs bg-ivory border border-gold/60 rounded"><option value="Hogwarts">Hogwarts</option>${HOUSES.map((h) => `<option value="${h}">${h}</option>`).join('')}</select>
              <input name="bio" placeholder="Biografía breve" class="sm:col-span-3 px-3 py-2 text-xs bg-ivory border border-gold/60 rounded" />
              <button type="submit" class="sm:col-span-3 py-2 bg-burgundy text-ivory rounded text-xs font-ui uppercase">Agregar integrante</button>
            </form>
            <div class="space-y-2 text-xs font-ui">${list.map((m) => `<div class="p-3 bg-parchment/40 rounded flex justify-between"><span><strong>${escapeHtml(m.name)}</strong> · ${escapeHtml(m.roleTitle)}</span><button type="button" onclick="deleteItem('${DB_KEYS.team}','${m.id}')" class="text-red-800 underline">Eliminar</button></div>`).join('')}</div>
          `;
        }
        case 'events': {
          const list = DB.read(DB_KEYS.events, []);
          return `
            <form onsubmit="saveEvent(event)" class="grid grid-cols-1 sm:grid-cols-3 gap-3 mb-6 p-4 bg-parchment/50 rounded border border-gold/40">
              <input name="title" required placeholder="Título del evento" class="px-3 py-2 text-xs bg-ivory border border-gold/60 rounded" />
              <input name="date" type="date" required class="px-3 py-2 text-xs bg-ivory border border-gold/60 rounded" />
              <input name="location" placeholder="Ubicación" class="px-3 py-2 text-xs bg-ivory border border-gold/60 rounded" />
              <input name="description" placeholder="Descripción" class="sm:col-span-3 px-3 py-2 text-xs bg-ivory border border-gold/60 rounded" />
              <button type="submit" class="sm:col-span-3 py-2 bg-burgundy text-ivory rounded text-xs font-ui uppercase">Agregar evento</button>
            </form>
            <div class="space-y-2 text-xs font-ui">${list.map((ev) => `<div class="p-3 bg-parchment/40 rounded flex justify-between"><span><strong>${escapeHtml(ev.title)}</strong> (${formatDate(ev.date)})</span><button type="button" onclick="deleteItem('${DB_KEYS.events}','${ev.id}')" class="text-red-800 underline">Eliminar</button></div>`).join('')}</div>
          `;
        }
        case 'owlpost': {
          const list = DB.read(DB_KEYS.owlpost, []);
          return list.length ? `<div class="space-y-3">${list.map((m) => `
            <div class="p-4 bg-parchment/50 rounded border border-gold/40 text-xs font-ui flex flex-wrap justify-between gap-3">
              <div><p class="font-bold text-ink">${escapeHtml(m.sender)} · ${escapeHtml(m.type)}</p><p class="text-ink/85 mt-1">${escapeHtml(m.message)}</p></div>
              <div class="flex gap-2 items-center">
                <button type="button" onclick="toggleOwlPublic('${m.id}')" class="px-2.5 py-1 rounded bg-burgundy text-ivory">${m.publicApproved ? 'Ocultar' : 'Aprobar pública'}</button>
                <button type="button" onclick="deleteItem('${DB_KEYS.owlpost}','${m.id}')" class="text-red-800 underline">Borrar</button>
              </div>
            </div>
          `).join('')}</div>` : '<p class="text-xs font-ui text-stone">Sin cartas en el buzón.</p>';
        }
        case 'requests': {
          if (!canManageUsers(user)) return '<p class="text-xs font-ui text-stone">Solo ADMINISTRADOR o DIRECTOR EDITORIAL.</p>';
          const list = DB.read(DB_KEYS.requests, []);
          return list.length ? `<div class="space-y-3">${list.map((r) => `
            <div class="p-4 bg-parchment/50 rounded border border-gold/40 text-xs font-ui flex flex-wrap justify-between gap-3">
              <div><p class="font-bold">${escapeHtml(r.name)} (${escapeHtml(r.email)}) · ${escapeHtml(r.role)} · ${escapeHtml(r.status)}</p><p class="text-stone mt-1">${escapeHtml(r.reason)}</p></div>
              ${r.status === 'PENDING' ? `<div class="flex gap-2"><button type="button" onclick="approveRequest('${r.id}')" class="px-3 py-1 bg-ink text-gold rounded">Aprobar</button><button type="button" onclick="rejectRequest('${r.id}')" class="px-3 py-1 bg-burgundy text-ivory rounded">Rechazar</button></div>` : ''}
            </div>
          `).join('')}</div>` : '<p class="text-xs font-ui text-stone">Sin solicitudes de acceso.</p>';
        }
        case 'users': {
          if (!canManageUsers(user)) return '<p class="text-xs font-ui text-stone">Solo ADMINISTRADOR o DIRECTOR EDITORIAL.</p>';
          const users = DB.read(DB_KEYS.users, []);
          return `
            <div class="overflow-x-auto text-xs font-ui">
              <table class="w-full text-left">
                <thead class="border-b border-gold/50 text-stone uppercase"><tr><th class="py-2">Nombre</th><th>Correo</th><th>Rol</th><th>Estado</th></tr></thead>
                <tbody class="divide-y divide-gold/25">
                  ${users.map((u) => `
                    <tr>
                      <td class="py-2 font-semibold">${escapeHtml(u.name)}</td>
                      <td>${escapeHtml(u.email)}</td>
                      <td>${escapeHtml(u.role)}</td>
                      <td>${escapeHtml(u.status)}</td>
                    </tr>
                  `).join('')}
                </tbody>
              </table>
            </div>
          `;
        }
        case 'config': {
          const cfg = DB.read(DB_KEYS.config, DEFAULT_CONFIG);
          const logs = DB.read(DB_KEYS.audit, []);
          return `
            ${renderConfigBackupControls(user)}
            <form onsubmit="saveConfig(event)" class="grid grid-cols-1 sm:grid-cols-2 gap-3 mb-8 text-xs font-ui">
              <input name="name" value="${escapeHtml(cfg.name)}" placeholder="Nombre del periódico" class="px-3 py-2 bg-parchment/50 border border-gold/60 rounded" />
              <input name="edition" value="${escapeHtml(cfg.edition)}" placeholder="Edición" class="px-3 py-2 bg-parchment/50 border border-gold/60 rounded" />
              <input name="schoolYear" value="${escapeHtml(cfg.schoolYear)}" placeholder="Año escolar" class="px-3 py-2 bg-parchment/50 border border-gold/60 rounded" />
              <input name="contact" value="${escapeHtml(cfg.contact)}" placeholder="Contacto" class="px-3 py-2 bg-parchment/50 border border-gold/60 rounded" />
              <input name="accentColor" type="color" value="${cfg.accentColor || '#54252D'}" class="h-9 bg-parchment/50 border border-gold/60 rounded" />
              <input name="goldColor" type="color" value="${cfg.goldColor || '#B69A65'}" class="h-9 bg-parchment/50 border border-gold/60 rounded" />
              ${user.isOwner ? `<label class="sm:col-span-2 flex items-center gap-2"><input name="lockdown" type="checkbox" ${cfg.lockdown ? 'checked' : ''} /> Activar bloqueo de emergencia (solo propietario)</label>` : ''}
              <button type="submit" class="sm:col-span-2 py-2 bg-ink text-gold rounded uppercase font-semibold">Guardar configuración</button>
            </form>
            <h4 class="font-display text-xl font-bold mb-2">Bitácora de auditoría</h4>
            <div class="max-h-60 overflow-y-auto space-y-1.5 text-[11px] font-ui">
              ${logs.map((l) => `<div class="p-2 bg-parchment/40 rounded"><strong>${escapeHtml(l.action)}</strong> · ${escapeHtml(l.target)} · <span class="text-stone">${escapeHtml(l.actor)} · ${formatDate(l.at)}</span></div>`).join('')}
            </div>
          `;
        }
        default:
          return '';
      }
    }

    function deleteArticle(id) {
      const arts = DB.read(DB_KEYS.articles, []).filter((a) => a.id !== id);
      DB.write(DB_KEYS.articles, arts);
      logAudit('ARTICLE_DELETE', id, 'Eliminada.');
      showToast('Publicación eliminada.');
      renderSection();
    }

    function deleteItem(key, id) {
      const list = DB.read(key, []).filter((x) => x.id !== id);
      DB.write(key, list);
      logAudit('ITEM_DELETE', key, id);
      showToast('Registro eliminado.');
      renderSection();
    }

    function addCategory(e) {
      e.preventDefault();
      const fd = new FormData(e.target);
      const cats = DB.read(DB_KEYS.categories, DEFAULT_CATEGORIES);
      cats.push({ id: 'cat-' + Date.now(), name: fd.get('name').trim(), description: fd.get('description').trim(), order: cats.length + 1 });
      DB.write(DB_KEYS.categories, cats);
      showToast('Categoría agregada.');
      renderSection();
    }

    function saveInvestigation(e) {
      e.preventDefault();
      const user = getSession();
      const fd = new FormData(e.target);
      const list = DB.read(DB_KEYS.investigations, []);
      list.unshift({ id: 'inv-' + Date.now(), code: fd.get('code').trim(), title: fd.get('title').trim(), status: fd.get('status'), clues: fd.get('clues').trim(), summary: fd.get('summary').trim(), author: user.name, createdAt: new Date().toISOString() });
      DB.write(DB_KEYS.investigations, list);
      showToast('Investigación guardada.');
      renderSection();
    }

    function saveInterview(e) {
      e.preventDefault();
      const user = getSession();
      const fd = new FormData(e.target);
      const list = DB.read(DB_KEYS.interviews, []);
      list.unshift({ id: 'int-' + Date.now(), interviewee: fd.get('interviewee').trim(), roleTitle: fd.get('roleTitle').trim(), quote: fd.get('quote').trim(), status: fd.get('status'), summary: fd.get('summary').trim(), interviewer: user.name, createdAt: new Date().toISOString() });
      DB.write(DB_KEYS.interviews, list);
      showToast('Entrevista guardada.');
      renderSection();
    }

    function saveGallery(e) {
      e.preventDefault();
      const user = getSession();
      const fd = new FormData(e.target);
      const list = DB.read(DB_KEYS.galleries, []);
      list.unshift({ id: 'gal-' + Date.now(), title: fd.get('title').trim(), description: fd.get('description').trim(), photographer: user.name, photos: [{ url: fd.get('photoUrl').trim(), caption: fd.get('caption').trim() }], createdAt: new Date().toISOString() });
      DB.write(DB_KEYS.galleries, list);
      showToast('Galería publicada.');
      renderSection();
    }

    function saveTeamMember(e) {
      e.preventDefault();
      const fd = new FormData(e.target);
      const list = DB.read(DB_KEYS.team, []);
      list.unshift({ id: 'tm-' + Date.now(), name: fd.get('name').trim(), roleTitle: fd.get('roleTitle').trim(), house: fd.get('house'), bio: fd.get('bio').trim() });
      DB.write(DB_KEYS.team, list);
      showToast('Integrante agregado.');
      renderSection();
    }

    function saveEvent(e) {
      e.preventDefault();
      const fd = new FormData(e.target);
      const list = DB.read(DB_KEYS.events, []);
      list.unshift({ id: 'ev-' + Date.now(), title: fd.get('title').trim(), date: fd.get('date'), location: fd.get('location').trim(), description: fd.get('description').trim() });
      DB.write(DB_KEYS.events, list);
      showToast('Evento guardado.');
      renderSection();
    }

    function toggleOwlPublic(id) {
      const list = DB.read(DB_KEYS.owlpost, []);
      const item = list.find((m) => m.id === id);
      if (!item) return;
      item.publicApproved = !item.publicApproved;
      item.status = item.publicApproved ? 'Aprobada' : 'Pendiente';
      DB.write(DB_KEYS.owlpost, list);
      showToast('Estado del buzón actualizado.');
      renderSection();
    }

    async function approveRequest(id) {
      const reqs = DB.read(DB_KEYS.requests, []);
      const req = reqs.find((r) => r.id === id);
      if (!req) return;
      req.status = 'APPROVED';
      DB.write(DB_KEYS.requests, reqs);

      const users = DB.read(DB_KEYS.users, []);
      if (!users.some((u) => u.email.toLowerCase() === req.email.toLowerCase())) {
        const salt = randomHex(12);
        const passwordHash = await hashPassword('Hogwarts2026!', salt);
        users.push({ id: 'usr-' + Date.now(), name: req.name, email: req.email, role: req.role, house: req.house, status: 'ACTIVE', isOwner: false, salt, passwordHash, createdAt: new Date().toISOString() });
        DB.write(DB_KEYS.users, users);
      }
      logAudit('REQUEST_APPROVE', req.email, req.role);
      showToast('Solicitud aprobada. Contraseña inicial: Hogwarts2026!');
      renderSection();
    }

    function rejectRequest(id) {
      const reqs = DB.read(DB_KEYS.requests, []);
      const req = reqs.find((r) => r.id === id);
      if (!req) return;
      req.status = 'REJECTED';
      DB.write(DB_KEYS.requests, reqs);
      logAudit('REQUEST_REJECT', req.email, '');
      showToast('Solicitud rechazada.');
      renderSection();
    }

    function saveConfig(e) {
      e.preventDefault();
      const user = getSession();
      const fd = new FormData(e.target);
      const prev = DB.read(DB_KEYS.config, DEFAULT_CONFIG);
      const next = {
        ...prev,
        name: fd.get('name').trim() || DEFAULT_CONFIG.name,
        edition: fd.get('edition').trim() || DEFAULT_CONFIG.edition,
        schoolYear: fd.get('schoolYear').trim() || DEFAULT_CONFIG.schoolYear,
        contact: fd.get('contact').trim() || DEFAULT_CONFIG.contact,
        accentColor: fd.get('accentColor') || prev.accentColor,
        goldColor: fd.get('goldColor') || prev.goldColor,
        lockdown: user.isOwner ? !!fd.get('lockdown') : prev.lockdown,
      };
      DB.write(DB_KEYS.config, next);
      logAudit('CONFIG_UPDATE', next.name, `Lockdown: ${next.lockdown}`);
      showToast('Configuración guardada.');
      renderSection();
    }

    function buildBackupPayload() {
      const data = {};
      for (const [k, storageKey] of Object.entries(DB_KEYS)) {
        if (k === 'session' || k === 'users') continue;
        data[k] = DB.read(storageKey, k === 'config' ? DEFAULT_CONFIG : k === 'categories' ? DEFAULT_CATEGORIES : []);
      }
      return {
        app: 'THE_HOGWARTS_CHRONICLE',
        exportedAt: new Date().toISOString(),
        data,
      };
    }

    function exportBackupJson() {
      try {
        const payload = buildBackupPayload();
        const json = JSON.stringify(payload, null, 2);
        const blob = new Blob([json], { type: 'application/json;charset=utf-8' });
        const url = URL.createObjectURL(blob);
        const a = document.createElement('a');
        const stamp = new Date().toISOString().slice(0, 10);
        a.href = url;
        a.download = `hogwarts-chronicle-respaldo-${stamp}.json`;
        document.body.appendChild(a);
        a.click();
        a.remove();
        setTimeout(() => URL.revokeObjectURL(url), 1500);
        logAudit('BACKUP_EXPORT', 'JSON', 'Respaldo descargado.');
        showToast('Respaldo JSON exportado.');
      } catch {
        showToast('No se pudo descargar el archivo en este navegador.', 'err');
      }
    }

    function copyBackupJson() {
      try {
        const json = JSON.stringify(buildBackupPayload(), null, 2);
        const ta = document.createElement('textarea');
        ta.value = json;
        ta.setAttribute('readonly', '');
        ta.style.position = 'fixed';
        ta.style.opacity = '0';
        document.body.appendChild(ta);
        ta.select();
        document.execCommand('copy');
        ta.remove();
        showToast('JSON copiado al portapapeles.');
      } catch {
        showToast('No se pudo copiar el JSON.', 'err');
      }
    }

    function importBackupJson(input) {
      const file = input.files?.[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = () => {
        try {
          const parsed = JSON.parse(String(reader.result || '{}'));
          const src = parsed.data || parsed;
          for (const [k, storageKey] of Object.entries(DB_KEYS)) {
            if (k === 'session' || k === 'users') continue;
            if (Object.prototype.hasOwnProperty.call(src, k)) {
              DB.write(storageKey, src[k]);
            }
          }
          logAudit('BACKUP_IMPORT', file.name, 'Respaldo restaurado.');
          showToast('Respaldo importado correctamente.');
          renderSection();
        } catch {
          showToast('Archivo JSON inválido.', 'err');
        }
      };
      reader.readAsText(file);
    }

    function resetEditorialData() {
      const user = getSession();
      if (!user?.isOwner) return showToast('Solo el propietario puede restablecer los datos.', 'err');
      for (const [k, storageKey] of Object.entries(DB_KEYS)) {
        if (k === 'session' || k === 'users') continue;
        if (k === 'config') DB.write(storageKey, structuredClone(DEFAULT_CONFIG));
        else if (k === 'categories') DB.write(storageKey, structuredClone(DEFAULT_CATEGORIES));
        else DB.write(storageKey, []);
      }
      logAudit('DATA_RESET', 'EDITORIAL', 'Datos editoriales reiniciados.');
      showToast('Datos editoriales restablecidos.');
      renderSection();
    }

    function renderConfigBackupControls(user) {
      return `
        <div class="mb-8 p-4 bg-parchment/60 rounded border border-gold/50 space-y-3 font-ui text-xs">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <div>
              <h4 class="font-display text-xl font-bold text-ink">Exportar e importar respaldo</h4>
              <p class="text-stone text-[11px]">Descarga el archivo HTML, un respaldo JSON o copia el contenido editorial (sin contraseñas ni sesiones).</p>
            </div>
            <div class="flex flex-wrap gap-2">
              <button type="button" onclick="exportHtmlSource()" class="px-3.5 py-2 bg-burgundy text-ivory rounded border border-gold/60 font-semibold hover:bg-[#6a2f39]">Exportar HTML</button>
              <button type="button" onclick="exportBackupJson()" class="px-3.5 py-2 bg-ink text-gold rounded border border-gold/60 font-semibold">Descargar JSON</button>
              <button type="button" onclick="copyBackupJson()" class="px-3.5 py-2 bg-ivory text-ink rounded border border-gold/60 font-semibold">Copiar JSON</button>
              <label class="px-3.5 py-2 bg-ivory text-ink rounded border border-gold/60 font-semibold cursor-pointer">
                Importar JSON
                <input type="file" accept="application/json,.json" onchange="importBackupJson(this)" class="hidden" />
              </label>
              ${user?.isOwner ? `<button type="button" onclick="resetEditorialData()" class="px-3.5 py-2 bg-red-950 text-ivory rounded border border-gold/50 font-semibold">Reiniciar datos</button>` : ''}
            </div>
          </div>
        </div>
      `;
    }

    function exportHtmlSource() {
      try {
        const html = '<!DOCTYPE html>\n' + document.documentElement.outerHTML;
        const blob = new Blob([html], { type: 'text/html;charset=utf-8' });
        const url = URL.createObjectURL(blob);
        const a = document.createElement('a');
        const stamp = new Date().toISOString().slice(0, 10);
        a.href = url;
        a.download = `hogwarts-chronicle-${stamp}.html`;
        document.body.appendChild(a);
        a.click();
        a.remove();
        setTimeout(() => URL.revokeObjectURL(url), 1500);
        logAudit('HTML_EXPORT', 'HTML', 'Archivo HTML descargado.');
        showToast('Archivo HTML exportado.');
      } catch {
        showToast('No se pudo exportar el HTML en este navegador.', 'err');
      }
    }

    // =========================================================================
    // 9. BOOTSTRAP
    // =========================================================================
    (async function init() {
      document.getElementById('live-date-label').textContent = new Date().toLocaleDateString('es-ES', {
        weekday: 'long', year: 'numeric', month: 'long', day: 'numeric',
      });
      buildEntranceSparkles();
      if (sessionStorage.getItem('hc_owl_seen') === '1') {
        document.getElementById('owl-entrance-overlay').classList.add('is-dismissed');
      } else {
        setTimeout(dismissOwlEntrance, 3600);
      }
      await ensureOwnerSeed();
      runScheduledPublishCheck();
      renderSection();
    })();
  </script>
</body>
</html>
