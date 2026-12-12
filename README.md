<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1100 500" width="1100" height="500">
  <defs>
    <linearGradient id="bg" x1="0" y1="0" x2="1" y2="1"><stop offset="0" stop-color="#0a0513"/><stop offset="0.55" stop-color="#150a2b"/><stop offset="1" stop-color="#06030d"/></linearGradient>
    <radialGradient id="g1" cx="0.18" cy="0.55" r="0.5"><stop offset="0" stop-color="#7c3aed" stop-opacity="0.6"/><stop offset="1" stop-color="#7c3aed" stop-opacity="0"/></radialGradient>
    <radialGradient id="g2" cx="0.82" cy="0.3" r="0.45"><stop offset="0" stop-color="#ec4899" stop-opacity="0.45"/><stop offset="1" stop-color="#ec4899" stop-opacity="0"/></radialGradient>
    <radialGradient id="g3" cx="0.55" cy="1.05" r="0.5"><stop offset="0" stop-color="#2563eb" stop-opacity="0.4"/><stop offset="1" stop-color="#2563eb" stop-opacity="0"/></radialGradient>
    <linearGradient id="ng" gradientUnits="userSpaceOnUse" x1="70" y1="0" x2="560" y2="0"><stop offset="0" stop-color="#ffffff"/><stop offset="0.7" stop-color="#fbcfe8"/><stop offset="1" stop-color="#f472b6"/></linearGradient>
    <linearGradient id="line" x1="0" x2="1"><stop offset="0" stop-color="#a855f7" stop-opacity="0"/><stop offset="0.25" stop-color="#c084fc"/><stop offset="0.75" stop-color="#f472b6"/><stop offset="1" stop-color="#f472b6" stop-opacity="0"/></linearGradient>
    <linearGradient id="cardStroke" x1="0" y1="0" x2="1" y2="1"><stop offset="0" stop-color="#f472b6"/><stop offset="0.5" stop-color="#a855f7"/><stop offset="1" stop-color="#60a5fa"/></linearGradient>
    <pattern id="grid" width="40" height="40" patternUnits="userSpaceOnUse"><path d="M40 0H0V40" fill="none" stroke="#a78bfa" stroke-opacity="0.07"/></pattern>
    <clipPath id="r"><rect width="1100" height="500" rx="22"/></clipPath>
    <filter id="blur" x="-50%" y="-50%" width="200%" height="200%"><feGaussianBlur stdDeviation="4"/></filter>
    <filter id="glow" x="-30%" y="-30%" width="160%" height="160%"><feGaussianBlur stdDeviation="28"/></filter>
  </defs>
  <style>
    .serif{font-family:Georgia,'Times New Roman',serif}
    .sans{font-family:'Segoe UI',Helvetica,Arial,sans-serif}
    .mono{font-family:Consolas,'SFMono-Regular','Courier New',monospace}
    .name{font-size:100px;font-style:italic;font-weight:700}
    .cap{font-size:12px;letter-spacing:4px;font-weight:600}
    .pulse{animation:p 2s ease-in-out infinite;transform-origin:center;transform-box:fill-box}
    @keyframes p{0%,100%{opacity:1;transform:scale(1)}50%{opacity:.3;transform:scale(2)}}
    .spin{animation:s 60s linear infinite;transform-origin:850px 234px}
    @keyframes s{to{transform:rotate(360deg)}}
    .float{animation:f 6s ease-in-out infinite}
    .float2{animation:f 7s ease-in-out infinite;animation-delay:-2s}
    .float3{animation:f 5s ease-in-out infinite;animation-delay:-3.5s}
    @keyframes f{0%,100%{transform:translateY(0)}50%{transform:translateY(-8px)}}
    .ln{opacity:0;animation:fin .5s ease forwards}
    @keyframes fin{from{opacity:0;transform:translateX(-8px)}to{opacity:1;transform:translateX(0)}}
    .tw{animation:t 3s ease-in-out infinite}
    @keyframes t{0%,100%{opacity:.15}50%{opacity:.9}}
    .cur{animation:c 1s steps(1) infinite}
    @keyframes c{0%,50%{opacity:1}50.1%,100%{opacity:0}}
    .breathe{animation:b 8s ease-in-out infinite}
    @keyframes b{0%,100%{opacity:.8}50%{opacity:1}}
  </style>

  <g clip-path="url(#r)">
    <rect width="1100" height="500" fill="url(#bg)"/>
    <rect width="1100" height="500" fill="url(#grid)"/>
    <g class="breathe"><rect width="1100" height="500" fill="url(#g1)"/><rect width="1100" height="500" fill="url(#g2)"/></g>
    <rect width="1100" height="500" fill="url(#g3)"/>

    <!-- particles -->
    <g fill="#e9d5ff">
      <circle class="tw" cx="120" cy="170" r="1.6" style="animation-delay:0s"/>
      <circle class="tw" cx="300" cy="90" r="1.3" style="animation-delay:.6s"/>
      <circle class="tw" cx="520" cy="60" r="1.8" style="animation-delay:1.2s"/>
      <circle class="tw" cx="610" cy="440" r="1.4" style="animation-delay:1.8s"/>
      <circle class="tw" cx="760" cy="30" r="1.5" style="animation-delay:.3s"/>
      <circle class="tw" cx="1040" cy="440" r="1.7" style="animation-delay:2.1s"/>
      <circle class="tw" cx="1070" cy="200" r="1.3" style="animation-delay:.9s"/>
      <circle class="tw" cx="40" cy="330" r="1.5" style="animation-delay:1.5s"/>
      <circle class="tw" cx="920" cy="470" r="1.2" style="animation-delay:2.4s"/>
      <circle class="tw" cx="430" cy="470" r="1.6" style="animation-delay:.4s"/>
    </g>

    <!-- orbit rings behind the card -->
    <g class="spin" fill="none">
      <ellipse cx="850" cy="234" rx="320" ry="205" stroke="#a855f7" stroke-opacity="0.35" stroke-dasharray="2 8"/>
      <ellipse cx="850" cy="234" rx="260" ry="165" stroke="#ec4899" stroke-opacity="0.3"/>
      <circle cx="1170" cy="234" r="5" fill="#f472b6"/>
      <circle cx="590" cy="234" r="4" fill="#60a5fa"/>
    </g>

    <!-- left column -->
    <g transform="translate(70,44)">
      <rect width="300" height="30" rx="15" fill="#1a0b2e" fill-opacity="0.75" stroke="#a855f7" stroke-width="1.2"/>
      <circle cx="20" cy="15" r="5" fill="#34d399" class="pulse"/><circle cx="20" cy="15" r="3.5" fill="#10b981"/>
      <text x="36" y="19.5" class="sans" font-size="11" font-weight="700" letter-spacing="1.6" fill="#ffffff">OPEN FOR ROLES &amp; INTERNSHIPS</text>
    </g>

    <text x="70" y="112" class="sans cap" fill="#f472b6">AI · DSA · FULL-STACK DEVELOPMENT</text>
    <line x1="70" y1="126" x2="600" y2="126" stroke="#ec4899" stroke-opacity="0.35"/>

    <g class="float">
      <text x="66" y="222" class="serif name" fill="url(#ng)">Pawan</text>
      <text x="66" y="316" class="serif name" fill="url(#ng)">Shrivas<tspan fill="#f472b6">.</tspan></text>
    </g>

    <!-- rotating role -->
