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
    <g class="sans" font-size="20" letter-spacing="2" font-weight="600">
      <text x="70" y="362" fill="#c4b5fd" opacity="1"><tspan fill="#f472b6">&gt; </tspan>Software Engineer
        <animate attributeName="opacity" values="0;1;1;0;0" keyTimes="0;0.04;0.2;0.25;1" dur="12s" begin="0s" repeatCount="indefinite"/></text>
      <text x="70" y="362" fill="#c4b5fd" opacity="0"><tspan fill="#f472b6">&gt; </tspan>DSA Problem Solver
        <animate attributeName="opacity" values="0;1;1;0;0" keyTimes="0;0.04;0.2;0.25;1" dur="12s" begin="-9s" repeatCount="indefinite"/></text>
      <text x="70" y="362" fill="#c4b5fd" opacity="0"><tspan fill="#f472b6">&gt; </tspan>Full-Stack Developer
        <animate attributeName="opacity" values="0;1;1;0;0" keyTimes="0;0.04;0.2;0.25;1" dur="12s" begin="-6s" repeatCount="indefinite"/></text>
      <text x="70" y="362" fill="#c4b5fd" opacity="0"><tspan fill="#f472b6">&gt; </tspan>AI Builder
        <animate attributeName="opacity" values="0;1;1;0;0" keyTimes="0;0.04;0.2;0.25;1" dur="12s" begin="-3s" repeatCount="indefinite"/></text>
    </g>

    <text x="70" y="392" class="sans" font-size="14.5" letter-spacing="0.6" fill="#a78bfa">Turning ideas into code with AI, DSA, and Full-Stack Development.</text>

    <!-- skill chips -->
    <g class="sans" font-size="12" font-weight="700" letter-spacing="1" fill="#f5d0fe">
      <g transform="translate(70,410)"><rect width="56" height="28" rx="14" fill="#1a0b2e" fill-opacity="0.7" stroke="#a855f7" stroke-opacity="0.8"/><text x="28" y="18.5" text-anchor="middle">C++</text></g>
      <g transform="translate(136,410)"><rect width="78" height="28" rx="14" fill="#1a0b2e" fill-opacity="0.7" stroke="#a855f7" stroke-opacity="0.8"/><text x="39" y="18.5" text-anchor="middle">Python</text></g>
      <g transform="translate(224,410)"><rect width="104" height="28" rx="14" fill="#1a0b2e" fill-opacity="0.7" stroke="#a855f7" stroke-opacity="0.8"/><text x="52" y="18.5" text-anchor="middle">JavaScript</text></g>
      <g transform="translate(338,410)"><rect width="66" height="28" rx="14" fill="#1a0b2e" fill-opacity="0.7" stroke="#a855f7" stroke-opacity="0.8"/><text x="33" y="18.5" text-anchor="middle">React</text></g>
      <g transform="translate(414,410)"><rect width="46" height="28" rx="14" fill="#1a0b2e" fill-opacity="0.7" stroke="#ec4899" stroke-opacity="0.9"/><text x="23" y="18.5" text-anchor="middle">AI</text></g>
    </g>

    <!-- terminal card -->
    <rect x="650" y="84" width="400" height="340" rx="16" fill="#ec4899" fill-opacity="0.35" filter="url(#glow)"/>
    <g>
      <rect x="650" y="64" width="400" height="340" rx="16" fill="#0c0719" fill-opacity="0.88" stroke="url(#cardStroke)" stroke-width="1.5"/>
      <path d="M650 80a16 16 0 0 1 16-16h368a16 16 0 0 1 16 16v18H650z" fill="#1a1030"/>
      <circle cx="674" cy="81" r="5.5" fill="#ff5f57"/><circle cx="694" cy="81" r="5.5" fill="#febc2e"/><circle cx="714" cy="81" r="5.5" fill="#28c840"/>
      <text x="850" y="85" text-anchor="middle" class="mono" font-size="12" fill="#a78bfa">pawan.cpp</text>

      <g class="mono" font-size="13" fill="#e9d5ff">
        <text class="ln" style="animation-delay:.3s" x="674" y="128"><tspan fill="#f472b6">#include</tspan> <tspan fill="#86efac">&lt;engineer&gt;</tspan></text>
        <text class="ln" style="animation-delay:.7s" x="674" y="172"><tspan fill="#f472b6">struct</tspan> <tspan fill="#c084fc">Pawan</tspan> {</text>
        <text class="ln" style="animation-delay:1.1s" x="698" y="194">role  = <tspan fill="#86efac">"Software Engineer"</tspan>;</text>
        <text class="ln" style="animation-delay:1.5s" x="698" y="216">focus = <tspan fill="#86efac">"AI | DSA | Full-Stack"</tspan>;</text>
        <text class="ln" style="animation-delay:1.9s" x="698" y="238">stack = <tspan fill="#86efac">"C++ Python JS React"</tspan>;</text>
        <text class="ln" style="animation-delay:2.3s" x="698" y="260"><tspan fill="#c084fc">bool</tspan> open_to_work = <tspan fill="#fbbf24">true</tspan>;</text>
        <text class="ln" style="animation-delay:2.7s" x="674" y="282">};</text>
        <text class="ln" style="animation-delay:3.1s" x="674" y="326"><tspan fill="#c084fc">int</tspan> <tspan fill="#60a5fa">main</tspan>() {</text>
        <text class="ln" style="animation-delay:3.5s" x="698" y="348"><tspan fill="#f472b6">while</tspan> (learning) <tspan fill="#60a5fa">build</tspan>();</text>
        <text class="ln" style="animation-delay:3.9s" x="698" y="370"><tspan fill="#f472b6">return</tspan> <tspan fill="#fbbf24">success</tspan>;</text>
        <text class="ln" style="animation-delay:4.3s" x="674" y="392">}</text>
        <rect class="cur" x="688" y="381" width="8" height="14" fill="#f472b6"/>
      </g>
    </g>

    <!-- floating chips -->
    <g class="float2"><g transform="translate(962,34)"><rect width="104" height="30" rx="15" fill="#1a0b2e" fill-opacity="0.9" stroke="#f472b6"/><text x="52" y="19.5" text-anchor="middle" class="mono" font-size="12.5" font-weight="700" fill="#f9a8d4">O(n log n)</text></g></g>
    <g class="float3"><g transform="translate(610,360)"><rect width="64" height="30" rx="15" fill="#1a0b2e" fill-opacity="0.9" stroke="#60a5fa"/><text x="32" y="19.5" text-anchor="middle" class="mono" font-size="13" font-weight="700" fill="#93c5fd">&lt;/&gt;</text></g></g>
    <g class="float"><g transform="translate(1004,398)"><rect width="74" height="30" rx="15" fill="#1a0b2e" fill-opacity="0.9" stroke="#a855f7"/><text x="37" y="19.5" text-anchor="middle" class="mono" font-size="12.5" font-weight="700" fill="#d8b4fe">{ AI }</text></g></g>

    <!-- bottom bar -->
    <path id="w" d="M70 458 L1030 458" stroke="url(#line)" stroke-width="2" fill="none"/>
    <circle r="7" fill="#f472b6" filter="url(#blur)"><animateMotion dur="8s" repeatCount="indefinite"><mpath href="#w"/></animateMotion></circle>
    <circle r="3.5" fill="#ffffff"><animateMotion dur="8s" repeatCount="indefinite"><mpath href="#w"/></animateMotion></circle>
    <text x="70" y="484" class="sans" font-size="11" letter-spacing="3" fill="#c4b5fd" fill-opacity="0.85">SOFTWARE ENGINEER · C++ · PROBLEM SOLVER</text>
    <text x="1030" y="484" text-anchor="end" class="mono" font-size="12" letter-spacing="1" fill="#f9a8d4" fill-opacity="0.9">github.com/pawanshrivas7</text>

    <g stroke="#c084fc" stroke-width="2" fill="none"><path d="M22 50V22H50"/><path d="M1050 22H1078V50"/><path d="M22 450V478H50"/><path d="M1078 450V478H1050"/></g>
  </g>
</svg>
