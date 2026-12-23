<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 880 390" width="880" height="390" text-anchor="middle" font-family="'Bodoni Moda','Bodoni 72',Didot,'Bodoni MT','Playfair Display',Georgia,serif">
  <defs>
    <radialGradient id="bg" r="0.65">
      <stop offset="0" stop-color="#1b2455"/>
      <stop offset="1" stop-color="#090d24"/>
    </radialGradient>
    <linearGradient id="gold" x1="0" y1="0" x2="0" y2="1">
      <stop offset="0.2" stop-color="#f7e8b9"/>
      <stop offset="0.9" stop-color="#b58b3d"/>
    </linearGradient>

    <!-- motif batik kawung -->
    <g id="petal">
      <path d="M4,0C7,-15 35,-15 39,0C35,15 7,15 4,0Z"/>
      <path d="M13,0C15,-6 27,-6 29,0C27,6 15,6 13,0Z"/>
    </g>
    <pattern id="kawung" x="5" y="50" width="58" height="58" patternUnits="userSpaceOnUse">
      <g fill="none" stroke="#fff">
        <use href="#petal" transform="translate(29 29) rotate(45)"/>
        <use href="#petal" transform="translate(29 29) rotate(135)"/>
        <use href="#petal" transform="translate(29 29) rotate(225)"/>
        <use href="#petal" transform="translate(29 29) rotate(315)"/>
      </g>
      <g fill="#fff">
        <circle cx="29" cy="29" r="2.3"/>
        <circle r="3.2"/><circle cx="58" r="3.2"/><circle cy="58" r="3.2"/><circle cx="58" cy="58" r="3.2"/>
      </g>
    </pattern>
    <mask id="lattice">
      <rect width="880" height="390" fill="url(#kawung)"/>
    </mask>

    <!-- motif memudar di belakang tulisan -->
    <radialGradient id="fade" gradientUnits="userSpaceOnUse" cx="440" cy="195" r="440" gradientTransform="translate(0 51) scale(1 .74)">
      <stop offset="0.48" stop-color="#000"/>
      <stop offset="1" stop-color="#fff"/>
    </radialGradient>
    <mask id="edges">
      <rect width="880" height="390" fill="url(#fade)"/>
    </mask>

    <!-- kilau emas yang bergerak -->
    <linearGradient id="shine" gradientUnits="userSpaceOnUse" x1="-320" y1="0" x2="-40" y2="90">
      <stop offset="0" stop-color="#c8a45d" stop-opacity=".42"/>
      <stop offset=".5" stop-color="#fff3cf"/>
      <stop offset="1" stop-color="#c8a45d" stop-opacity=".42"/>
      <animateTransform attributeName="gradientTransform" type="translate" values="0 0;1400 0;1400 0" keyTimes="0;0.6;1" dur="9s" repeatCount="indefinite"/>
    </linearGradient>
  </defs>

  <rect width="880" height="390" rx="6" fill="url(#bg)"/>
  <g mask="url(#edges)">
    <g mask="url(#lattice)">
      <rect x="17" y="17" width="846" height="356" fill="url(#shine)"/>
    </g>
  </g>

  <!-- bingkai -->
  <g fill="none" stroke="#c8a45d">
    <rect x="10" y="10" width="860" height="370" stroke-width="1.4"/>
    <rect x="16" y="16" width="848" height="358" stroke-opacity=".45"/>
  </g>
  <path fill="#c8a45d" d="M16 11l5 5-5 5-5-5zM864 11l5 5-5 5-5-5zM16 369l5 5-5 5-5-5zM864 369l5 5-5 5-5-5z"/>

  <!-- tulisan -->
  <text x="440" y="96" font-size="30" fill="#e6c98a" font-family="'Noto Sans Javanese','Javanese Text',serif">ꦱꦸꦒꦼꦁꦫꦮꦸꦃ</text>
  <text x="440" y="220" font-size="102" font-style="italic" fill="url(#gold)">Sandi Maftu</text>
  <path d="M290 254H418M462 254H590" stroke="#c8a45d"/>
  <g fill="#c8a45d" transform="translate(440 254) scale(.33)">
    <use href="#petal" transform="rotate(45)"/>
    <use href="#petal" transform="rotate(135)"/>
    <use href="#petal" transform="rotate(225)"/>
    <use href="#petal" transform="rotate(315)"/>
  </g>
  <g font-family="'EB Garamond',Garamond,Georgia,serif">
    <text x="440" y="302" font-size="28" fill="#f1ebdc">Web developer, backend and frontend</text>
    <text x="440" y="336" font-size="21" fill="#a9afcb">Pemalang, Central Java, Indonesia</text>
  </g>
</svg>
