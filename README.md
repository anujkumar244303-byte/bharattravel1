[bharat-travel (1).html](https://github.com/user-attachments/files/29244078/bharat-travel.1.html)
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Bharat Darshan — Discover Incredible India</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,700;1,400&family=Inter:wght@300;400;500;600&family=Noto+Sans+Devanagari:wght@400;700&display=swap" rel="stylesheet">
<style>
:root {
  --saffron: #FF6B00;
  --deep-saffron: #E55A00;
  --turmeric: #F4A820;
  --emerald: #1A6B3C;
  --ivory: #FDF8F2;
  --charcoal: #1C1C1C;
  --muted: #6B6560;
  --card-bg: #FFFFFF;
  --border: #EDE8E0;
  --hero-overlay: rgba(20,10,0,0.52);
}
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
html { scroll-behavior: smooth; }
body { font-family: 'Inter', sans-serif; background: var(--ivory); color: var(--charcoal); line-height: 1.6; }

/* NAV */
nav {
  position: fixed; top: 0; left: 0; right: 0; z-index: 100;
  display: flex; align-items: center; justify-content: space-between;
  padding: 0 5vw; height: 64px;
  background: rgba(253,248,242,0.92); backdrop-filter: blur(12px);
  border-bottom: 1px solid var(--border);
}
.nav-logo { font-family: 'Playfair Display', serif; font-size: 1.4rem; font-weight: 700; color: var(--saffron); letter-spacing: -0.5px; }
.nav-logo span { color: var(--emerald); }
.nav-links { display: flex; gap: 2rem; list-style: none; }
.nav-links a { font-size: 0.85rem; font-weight: 500; color: var(--charcoal); text-decoration: none; letter-spacing: 0.02em; transition: color 0.2s; }
.nav-links a:hover { color: var(--saffron); }

/* HERO */
.hero {
  position: relative; height: 100vh; min-height: 600px;
  display: flex; align-items: center; justify-content: center; overflow: hidden;
}
.hero-bg {
  position: absolute; inset: 0;
  background-image: url('https://images.unsplash.com/photo-1564507592333-c60657eea523?w=1920&q=80');
  background-size: cover; background-position: center;
}
.hero::after { content:''; position:absolute; inset:0; background: var(--hero-overlay); }
.hero-content { position: relative; z-index: 2; text-align: center; color: #fff; padding: 0 1rem; }
.hero-eyebrow { font-family: 'Noto Sans Devanagari', sans-serif; font-size: 1.1rem; color: var(--turmeric); letter-spacing: 0.08em; margin-bottom: 1rem; }
.hero-title { font-family: 'Playfair Display', serif; font-size: clamp(3rem, 8vw, 7rem); line-height: 1; font-weight: 700; margin-bottom: 1.2rem; text-shadow: 0 2px 20px rgba(0,0,0,0.4); }
.hero-title em { color: var(--turmeric); font-style: italic; }
.hero-sub { font-size: clamp(1rem, 2vw, 1.25rem); font-weight: 300; max-width: 540px; margin: 0 auto 2.5rem; opacity: 0.9; }
.hero-cta { display: inline-block; padding: 0.85rem 2.5rem; background: var(--saffron); color: #fff; font-weight: 600; font-size: 0.95rem; letter-spacing: 0.04em; text-decoration: none; border-radius: 50px; transition: background 0.2s, transform 0.2s; box-shadow: 0 8px 30px rgba(255,107,0,0.4); }
.hero-cta:hover { background: var(--deep-saffron); transform: translateY(-2px); }
.scroll-hint { position: absolute; bottom: 2rem; left: 50%; transform: translateX(-50%); z-index: 2; display: flex; flex-direction: column; align-items: center; color: rgba(255,255,255,0.6); font-size: 0.75rem; letter-spacing: 0.1em; animation: bounce 2s infinite; }
.scroll-hint::after { content:''; display:block; width:1px; height:40px; background: rgba(255,255,255,0.3); margin-top:8px; }
@keyframes bounce { 0%,100%{transform:translateX(-50%) translateY(0)} 50%{transform:translateX(-50%) translateY(6px)} }

/* SECTION */
.section { padding: 6rem 5vw; }
.section-header { text-align: center; margin-bottom: 3.5rem; }
.eyebrow { display: inline-block; font-size: 0.72rem; font-weight: 600; letter-spacing: 0.18em; text-transform: uppercase; color: var(--saffron); margin-bottom: 0.75rem; }
.section-title { font-family: 'Playfair Display', serif; font-size: clamp(2rem, 4vw, 3rem); font-weight: 700; line-height: 1.15; }
.section-sub { color: var(--muted); font-size: 1rem; margin-top: 0.75rem; max-width: 540px; margin-inline: auto; }

/* FILTER */
.filter-bar { display: flex; flex-wrap: wrap; gap: 0.6rem; justify-content: center; margin-bottom: 3rem; }
.filter-btn { padding: 0.45rem 1.2rem; border-radius: 50px; border: 1.5px solid var(--border); background: transparent; font-size: 0.82rem; font-weight: 500; cursor: pointer; transition: all 0.2s; color: var(--charcoal); }
.filter-btn:hover, .filter-btn.active { background: var(--saffron); border-color: var(--saffron); color: #fff; }

/* GRID */
.states-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(300px, 1fr)); gap: 1.75rem; }
.state-card { background: var(--card-bg); border-radius: 16px; overflow: hidden; border: 1px solid var(--border); transition: transform 0.25s, box-shadow 0.25s; cursor: pointer; }
.state-card:hover { transform: translateY(-6px); box-shadow: 0 20px 50px rgba(0,0,0,0.1); }

/* Card image with gradient fallback */
.card-img-wrap { position: relative; width: 100%; height: 200px; overflow: hidden; }
.card-img {
  width: 100%; height: 100%; object-fit: cover; display: block;
  transition: transform 0.4s;
}
.state-card:hover .card-img { transform: scale(1.05); }
.card-img-fallback {
  position: absolute; inset: 0;
  display: flex; align-items: center; justify-content: center;
  font-size: 3rem;
  background: linear-gradient(135deg, #f4a820 0%, #ff6b00 50%, #1a6b3c 100%);
  color: white;
}

.card-body { padding: 1.25rem 1.4rem 1.5rem; }
.card-region { font-size: 0.68rem; font-weight: 600; letter-spacing: 0.15em; text-transform: uppercase; color: var(--saffron); margin-bottom: 0.4rem; }
.card-state { font-family: 'Playfair Display', serif; font-size: 1.35rem; font-weight: 700; margin-bottom: 0.3rem; }
.card-place { font-size: 0.8rem; color: var(--muted); margin-bottom: 0.7rem; }
.card-desc { font-size: 0.88rem; color: #444; line-height: 1.65; }
.card-tags { display: flex; flex-wrap: wrap; gap: 0.4rem; margin-top: 1rem; }
.tag { font-size: 0.72rem; padding: 0.25rem 0.7rem; border-radius: 50px; background: var(--ivory); border: 1px solid var(--border); color: var(--muted); }

/* MODAL */
.modal-overlay { display: none; position: fixed; inset: 0; background: rgba(0,0,0,0.75); z-index: 200; align-items: center; justify-content: center; padding: 1rem; }
.modal-overlay.open { display: flex; }
.modal { background: #fff; border-radius: 20px; overflow: hidden; max-width: 780px; width: 100%; max-height: 90vh; overflow-y: auto; position: relative; }
.modal-img-wrap { position: relative; width: 100%; height: 320px; }
.modal-img { width: 100%; height: 100%; object-fit: cover; display: block; }
.modal-img-fallback { position: absolute; inset: 0; display: flex; align-items: center; justify-content: center; font-size: 5rem; background: linear-gradient(135deg,#f4a820,#ff6b00,#1a6b3c); }
.modal-body { padding: 2rem 2.5rem 2.5rem; }
.modal-region { font-size: 0.72rem; font-weight: 600; letter-spacing: 0.15em; text-transform: uppercase; color: var(--saffron); }
.modal-title { font-family: 'Playfair Display', serif; font-size: 2rem; font-weight: 700; margin: 0.4rem 0 0.2rem; }
.modal-place { font-size: 0.9rem; color: var(--muted); margin-bottom: 1.2rem; }
.modal-desc { font-size: 0.95rem; line-height: 1.8; color: #333; margin-bottom: 1.4rem; }
.modal-info { display: grid; grid-template-columns: 1fr 1fr; gap: 1rem; margin-top: 1.4rem; }
.info-item { background: var(--ivory); border-radius: 10px; padding: 0.9rem 1.1rem; }
.info-label { font-size: 0.7rem; font-weight: 600; letter-spacing: 0.1em; text-transform: uppercase; color: var(--muted); margin-bottom: 0.25rem; }
.info-val { font-size: 0.9rem; font-weight: 500; }
.modal-close { position: absolute; top: 1rem; right: 1rem; width: 36px; height: 36px; border-radius: 50%; border: none; background: rgba(255,255,255,0.9); cursor: pointer; font-size: 1.2rem; font-weight: 700; display: flex; align-items: center; justify-content: center; color: var(--charcoal); box-shadow: 0 2px 10px rgba(0,0,0,0.2); transition: transform 0.15s; z-index: 10; }
.modal-close:hover { transform: scale(1.1); }

/* STATS */
.stats-strip { background: var(--charcoal); color: #fff; display: grid; grid-template-columns: repeat(4,1fr); text-align: center; }
.stat-item { padding: 2.5rem 1rem; border-right: 1px solid rgba(255,255,255,0.08); }
.stat-item:last-child { border-right: none; }
.stat-num { font-family: 'Playfair Display', serif; font-size: 2.8rem; font-weight: 700; color: var(--turmeric); }
.stat-lbl { font-size: 0.8rem; color: rgba(255,255,255,0.5); margin-top: 0.3rem; letter-spacing: 0.06em; }

/* FOOTER */
footer { background: var(--charcoal); color: rgba(255,255,255,0.5); text-align: center; padding: 2rem; font-size: 0.82rem; border-top: 1px solid rgba(255,255,255,0.06); }

.state-card.hidden { display: none; }

@media (max-width: 768px) {
  .nav-links { display: none; }
  .stats-strip { grid-template-columns: 1fr 1fr; }
  .modal-info { grid-template-columns: 1fr; }
  .modal-body { padding: 1.5rem; }
}
</style>
</head>
<body>

<nav>
  <div class="nav-logo">भारत <span>Darshan</span></div>
  <ul class="nav-links">
    <li><a href="#states">All States</a></li>
    <li><a href="#about">About India</a></li>
  </ul>
</nav>

<section class="hero">
  <div class="hero-bg"></div>
  <div class="hero-content">
    <div class="hero-eyebrow">अतुल्य भारत — Incredible India</div>
    <h1 class="hero-title">Discover<br><em>Bharat</em></h1>
    <p class="hero-sub">28 states. 8 union territories. Thousands of years of history, art, cuisine, and landscape — all waiting for you.</p>
    <a href="#states" class="hero-cta">Explore All States →</a>
  </div>
  <div class="scroll-hint">SCROLL</div>
</section>

<div class="stats-strip">
  <div class="stat-item"><div class="stat-num">28</div><div class="stat-lbl">States</div></div>
  <div class="stat-item"><div class="stat-num">40</div><div class="stat-lbl">UNESCO Sites</div></div>
  <div class="stat-item"><div class="stat-num">5000+</div><div class="stat-lbl">Years of History</div></div>
  <div class="stat-item"><div class="stat-num">22</div><div class="stat-lbl">Official Languages</div></div>
</div>

<section class="section" id="states">
  <div class="section-header">
    <span class="eyebrow">State by State</span>
    <h2 class="section-title">Explore Every Corner of India</h2>
    <p class="section-sub">Filter by region or browse all — click any card for a full destination guide.</p>
  </div>
  <div class="filter-bar">
    <button class="filter-btn active" data-filter="all">All States</button>
    <button class="filter-btn" data-filter="north">North</button>
    <button class="filter-btn" data-filter="south">South</button>
    <button class="filter-btn" data-filter="east">East</button>
    <button class="filter-btn" data-filter="west">West</button>
    <button class="filter-btn" data-filter="northeast">Northeast</button>
    <button class="filter-btn" data-filter="central">Central</button>
  </div>
  <div class="states-grid" id="statesGrid"></div>
</section>

<section class="section" id="about" style="background:#fff; border-top:1px solid var(--border);">
  <div class="section-header">
    <span class="eyebrow">Why Bharat</span>
    <h2 class="section-title">A Land Like No Other</h2>
    <p class="section-sub">From the Himalayas to the backwaters, deserts to rainforests — India holds every landscape, every season, every story.</p>
  </div>
</section>

<footer>
  <p>© 2026 Bharat Darshan — A celebration of India's tourism &nbsp;|&nbsp; Images: Unsplash (Free to use)</p>
</footer>

<div class="modal-overlay" id="modalOverlay" onclick="closeModalOutside(event)">
  <div class="modal" id="modal">
    <button class="modal-close" onclick="closeModalDirect()">✕</button>
    <div class="modal-img-wrap">
      <div class="modal-img-fallback" id="modalFallback"></div>
      <img class="modal-img" id="modalImg" src="" alt="" onerror="this.style.display='none'">
    </div>
    <div class="modal-body">
      <div class="modal-region" id="modalRegion"></div>
      <h2 class="modal-title" id="modalTitle"></h2>
      <div class="modal-place" id="modalPlace"></div>
      <p class="modal-desc" id="modalDesc"></p>
      <div class="modal-info" id="modalInfo"></div>
    </div>
  </div>
</div>

<script>
// All Unsplash images — direct source URLs that allow embedding
const states = [
  // ── NORTH ──
  {
    state:"Jammu & Kashmir", region:"north",
    place:"Dal Lake & Gulmarg",
    img:"https://images.unsplash.com/photo-1598091383021-15ddea10925d?w=800&q=80",
    emoji:"🏔️",
    desc:"Often called 'Heaven on Earth', Jammu & Kashmir captivates with snow-capped Himalayan peaks, shikara-dotted Dal Lake, and the meadows of Gulmarg. The region's Mughal gardens, houseboats, and saffron fields create an unforgettable tapestry.",
    best:"Apr – Oct",capital:"Srinagar (Summer) / Jammu (Winter)",lang:"Kashmiri, Dogri, Urdu",
    must:"Shikara on Dal Lake, Gulmarg Gondola, Mughal Gardens, Vaishno Devi",
    tags:["Mountains","Lakes","Skiing","Pilgrimage"]
  },
  {
    state:"Himachal Pradesh", region:"north",
    place:"Manali & Shimla",
    img:"https://images.unsplash.com/photo-1626621341517-bbf3d9990a23?w=800&q=80",
    emoji:"⛷️",
    desc:"India's adventure capital — Shimla's colonial charm, Manali's snow-lined Rohtang Pass, and Spiti's stark moonscapes offer everything from heritage walks to world-class trekking and paragliding.",
    best:"Mar – Jun / Dec – Feb",capital:"Shimla",lang:"Hindi, Pahari",
    must:"Rohtang Pass, Shimla Ridge, Spiti Valley, Kasol",
    tags:["Trekking","Snow","Colonial","Adventure"]
  },
  {
    state:"Punjab", region:"north",
    place:"Amritsar — Golden Temple",
    img:"https://images.unsplash.com/photo-1558431382-27e303142255?w=800&q=80",
    emoji:"🕌",
    desc:"Punjab, the land of five rivers, is synonymous with the shimmering Golden Temple — the holiest Sikh shrine. The Wagah Border ceremony, vibrant bazaars, and legendary Punjabi cuisine make it unmissable.",
    best:"Oct – Mar",capital:"Chandigarh",lang:"Punjabi",
    must:"Golden Temple, Wagah Border, Jallianwala Bagh, Durgiana Temple",
    tags:["Spiritual","Culture","Food","Heritage"]
  },
  {
    state:"Haryana", region:"north",
    place:"Kurukshetra & Sultanpur",
    img:"https://images.unsplash.com/photo-1506905925346-21bda4d32df4?w=800&q=80",
    emoji:"🕉️",
    desc:"Haryana is the birthplace of the Bhagavad Gita. Kurukshetra's sacred ghats, the Brahma Sarovar, and ancient battlefield sites draw spiritual seekers, while Sultanpur Bird Sanctuary delights nature lovers.",
    best:"Oct – Mar",capital:"Chandigarh",lang:"Hindi, Haryanvi",
    must:"Brahma Sarovar, Sultanpur Bird Sanctuary, Pinjore Gardens",
    tags:["Spiritual","History","Nature","Mythology"]
  },
  {
    state:"Uttarakhand", region:"north",
    place:"Rishikesh & Haridwar",
    img:"https://images.unsplash.com/photo-1602216056096-3b40cc0c9944?w=800&q=80",
    emoji:"🧘",
    desc:"'The Land of Gods' harbours the Char Dham pilgrimage circuit, the yoga capital Rishikesh, and the Valley of Flowers — a UNESCO World Heritage site bursting with alpine blooms every monsoon.",
    best:"Mar – Jun / Sep – Nov",capital:"Dehradun",lang:"Hindi, Garhwali, Kumaoni",
    must:"Rishikesh Rafting, Haridwar Ganga Aarti, Valley of Flowers, Kedarnath",
    tags:["Yoga","Pilgrimage","Trekking","Wildlife"]
  },
  {
    state:"Uttar Pradesh", region:"north",
    place:"Agra — Taj Mahal",
    img:"https://images.unsplash.com/photo-1564507592333-c60657eea523?w=800&q=80",
    emoji:"🕌",
    desc:"Home to the iconic Taj Mahal, Uttar Pradesh also offers Varanasi's ghats on the Ganges, Agra Fort, Fatehpur Sikri, and the Hindu pilgrimage city of Mathura — a deeply layered historical state.",
    best:"Oct – Mar",capital:"Lucknow",lang:"Hindi, Urdu",
    must:"Taj Mahal, Varanasi Ghats, Agra Fort, Sarnath",
    tags:["Wonder of World","Spiritual","Mughal","Culture"]
  },
  {
    state:"Delhi", region:"north",
    place:"Old Delhi & New Delhi",
    img:"https://images.unsplash.com/photo-1597040663342-45b6af3d91a5?w=800&q=80",
    emoji:"🏛️",
    desc:"India's capital is a layered city — Mughal monuments like Red Fort and Humayun's Tomb stand beside colonial Lutyens' Delhi. Chandni Chowk's street food, Connaught Place, and museums make Delhi endlessly rewarding.",
    best:"Oct – Mar",capital:"New Delhi",lang:"Hindi, English, Punjabi",
    must:"Red Fort, Qutub Minar, India Gate, Humayun's Tomb, Chandni Chowk",
    tags:["History","Food","Monuments","UNESCO"]
  },
  // ── SOUTH ──
  {
    state:"Kerala", region:"south",
    place:"Alleppey Backwaters",
    img:"https://images.unsplash.com/photo-1602216056096-3b40cc0c9944?w=800&q=80",
    emoji:"🌴",
    desc:"God's Own Country — Kerala's emerald backwaters, houseboat cruises, Kathakali dance, ancient Ayurveda spas, and spice-scented hill stations like Munnar offer India's most sensuous travel experience.",
    best:"Sep – Mar",capital:"Thiruvananthapuram",lang:"Malayalam",
    must:"Alleppey Houseboat, Munnar Tea Gardens, Periyar Wildlife, Kathakali",
    tags:["Backwaters","Ayurveda","Nature","Beaches"]
  },
  {
    state:"Tamil Nadu", region:"south",
    place:"Madurai — Meenakshi Temple",
    img:"https://images.unsplash.com/photo-1582510003544-4d00b7f74220?w=800&q=80",
    emoji:"🛕",
    desc:"Tamil Nadu is home to spectacular Dravidian temples. Madurai's Meenakshi Temple, the Brihadeeswarar Temple in Thanjavur, Mahabalipuram's shore temples, and vibrant Chennai define classical South Indian civilisation.",
    best:"Nov – Feb",capital:"Chennai",lang:"Tamil",
    must:"Meenakshi Temple, Brihadeeswara Temple, Mahabalipuram, Marina Beach",
    tags:["Temples","Heritage","Beaches","Classical Art"]
  },
  {
    state:"Karnataka", region:"south",
    place:"Hampi — Vijayanagara Ruins",
    img:"https://images.unsplash.com/photo-1590050752117-238cb0fb12b1?w=800&q=80",
    emoji:"🏯",
    desc:"Karnataka is extraordinary in range — from Hampi's surreal UNESCO boulder-strewn ruins of the Vijayanagara Empire to Coorg's coffee estates, Mysore's royal palace, and the tigers of Nagarhole.",
    best:"Oct – Feb",capital:"Bengaluru",lang:"Kannada",
    must:"Hampi, Mysore Palace, Coorg Coffee Estates, Jog Falls",
    tags:["UNESCO","Ruins","Palaces","Coffee"]
  },
  {
    state:"Andhra Pradesh", region:"south",
    place:"Tirupati & Araku Valley",
    img:"https://images.unsplash.com/photo-1544735716-392fe2489ffa?w=800&q=80",
    emoji:"⛰️",
    desc:"Andhra Pradesh hosts Tirumala Venkateswara Temple — the world's most visited religious site. Araku Valley's tribal villages, Belum Caves, and Kondapalli forts add layers to this coastal state.",
    best:"Oct – Mar",capital:"Amaravati",lang:"Telugu",
    must:"Tirupati Temple, Araku Valley, Belum Caves, Bhavani Island",
    tags:["Pilgrimage","Nature","Tribal Culture","Caves"]
  },
  {
    state:"Telangana", region:"south",
    place:"Hyderabad — Charminar",
    img:"https://images.unsplash.com/photo-1578662996442-48f60103fc96?w=800&q=80",
    emoji:"🕌",
    desc:"Hyderabad is a grand Nizami city where Charminar stands over a labyrinthine old bazaar selling pearls and bangles. Golconda Fort's history, Ramoji Film City, and the world-famous biryani complete the picture.",
    best:"Oct – Feb",capital:"Hyderabad",lang:"Telugu, Urdu",
    must:"Charminar, Golconda Fort, Hussain Sagar, Ramoji Film City",
    tags:["Nizami Culture","Food","History","Pearls"]
  },
  {
    state:"Goa", region:"south",
    place:"Beaches & Portuguese Heritage",
    img:"https://images.unsplash.com/photo-1614082242765-7c98ca0f3df3?w=800&q=80",
    emoji:"🏖️",
    desc:"India's smallest state punches far above its weight. Goa's golden beaches, whitewashed Portuguese-era churches (a UNESCO World Heritage Site), seafood shacks, and vibrant nightlife draw millions every year.",
    best:"Nov – Feb",capital:"Panaji",lang:"Konkani",
    must:"Baga Beach, Basilica of Bom Jesus, Dudhsagar Falls, Old Goa",
    tags:["Beaches","Portuguese Heritage","Nightlife","UNESCO"]
  },
  // ── EAST ──
  {
    state:"West Bengal", region:"east",
    place:"Kolkata & Darjeeling",
    img:"https://images.unsplash.com/photo-1558618666-fcd25c85cd64?w=800&q=80",
    emoji:"🌉",
    desc:"Bengal is India's cultural heartland. Kolkata's iconic Howrah Bridge, Victoria Memorial, Durga Puja festival, and Tagore's literary legacy blend with Darjeeling's misty tea estates and UNESCO toy-train ride.",
    best:"Oct – Mar",capital:"Kolkata",lang:"Bengali",
    must:"Howrah Bridge, Sundarbans, Darjeeling Toy Train, Victoria Memorial",
    tags:["Culture","Tea","Mangroves","Heritage"]
  },
  {
    state:"Odisha", region:"east",
    place:"Puri & Konark Sun Temple",
    img:"https://images.unsplash.com/photo-1567157577867-05ccb1388e66?w=800&q=80",
    emoji:"🛕",
    desc:"Odisha is a treasury of temple art. Konark's Sun Temple — shaped like a giant stone chariot — is a UNESCO World Heritage masterpiece. Puri's Jagannath Temple and Chilika Lake flamingo sanctuary shine too.",
    best:"Oct – Feb",capital:"Bhubaneswar",lang:"Odia",
    must:"Konark Sun Temple, Puri Jagannath, Chilika Lake, Lingaraj Temple",
    tags:["Temples","UNESCO","Wildlife","Tribal Art"]
  },
  {
    state:"Bihar", region:"east",
    place:"Bodh Gaya & Nalanda",
    img:"https://images.unsplash.com/photo-1573408301185-9519f94f6f13?w=800&q=80",
    emoji:"☸️",
    desc:"Bihar is the cradle of Buddhism and Jainism. Bodh Gaya, where Siddhartha attained enlightenment under the Bodhi Tree, is one of the world's great pilgrimage sites. Nearby Nalanda was the ancient world's greatest university.",
    best:"Oct – Mar",capital:"Patna",lang:"Hindi, Maithili, Bhojpuri",
    must:"Bodh Gaya Mahabodhi Temple, Nalanda Ruins, Rajgir, Vaishali",
    tags:["Buddhism","UNESCO","History","Pilgrimage"]
  },
  {
    state:"Jharkhand", region:"east",
    place:"Dassam Falls & Betla",
    img:"https://images.unsplash.com/photo-1432405972618-c60b0225b8f9?w=800&q=80",
    emoji:"🌊",
    desc:"Jharkhand, the 'land of forests', is India's tribal heartland with rich Adivasi culture, dense Saranda forests, Betla National Park's elephants, and spectacular waterfalls like Hundru and Dassam.",
    best:"Oct – Feb",capital:"Ranchi",lang:"Hindi, Santali",
    must:"Dassam Falls, Betla National Park, Hundru Falls, Rock Garden Ranchi",
    tags:["Waterfalls","Tribal Culture","Wildlife","Nature"]
  },
  // ── WEST ──
  {
    state:"Rajasthan", region:"west",
    place:"Jaipur — The Pink City",
    img:"https://images.unsplash.com/photo-1599661046289-e31897846e41?w=800&q=80",
    emoji:"🏰",
    desc:"Rajasthan is India's royal heartland — camels patrol sand dunes and every city glows a different hue. Jaipur's Amber Fort, Udaipur's lake palaces, Jodhpur's blue city, and Jaisalmer's golden fort create India's most iconic travel trail.",
    best:"Oct – Mar",capital:"Jaipur",lang:"Hindi, Rajasthani",
    must:"Amber Fort, Lake Pichola, Jaisalmer Fort, Thar Desert Safari",
    tags:["Forts","Desert","Palaces","Culture"]
  },
  {
    state:"Gujarat", region:"west",
    place:"Rann of Kutch & Somnath",
    img:"https://images.unsplash.com/photo-1605649487212-47bdab064df7?w=800&q=80",
    emoji:"🦁",
    desc:"Gujarat offers the surreal white salt flats of the Rann of Kutch, the Gir Forest with Asia's only wild lions, the ancient Somnath Temple on the Arabian Sea, and Ahmedabad's rich step-wells and pol neighborhoods.",
    best:"Nov – Feb",capital:"Gandhinagar",lang:"Gujarati",
    must:"Rann of Kutch, Gir Lion Sanctuary, Somnath Temple, Rani Ki Vav",
    tags:["Salt Flats","Lions","UNESCO","Stepwells"]
  },
  {
    state:"Maharashtra", region:"west",
    place:"Mumbai & Ajanta-Ellora Caves",
    img:"https://images.unsplash.com/photo-1570168007204-dfb528c6958f?w=800&q=80",
    emoji:"🏙️",
    desc:"Maharashtra is home to Ajanta and Ellora Caves — twin UNESCO World Heritage sites of astounding rock-cut art. Mumbai's Gateway of India, Elephanta Caves, and Lonavala's lush ghats add further depth.",
    best:"Oct – Feb",capital:"Mumbai",lang:"Marathi",
    must:"Ajanta & Ellora Caves, Gateway of India, Elephanta Island, Lonavala",
    tags:["UNESCO","Caves","Bollywood","Beaches"]
  },
  // ── NORTHEAST ──
  {
    state:"Assam", region:"northeast",
    place:"Kaziranga — One-Horned Rhino",
    img:"https://images.unsplash.com/photo-1601918774946-25832a4be0d6?w=800&q=80",
    emoji:"🦏",
    desc:"Assam guards two-thirds of the world's one-horned rhinoceros in Kaziranga National Park, a UNESCO site. The Brahmaputra's river islands, Majuli's monasteries, and rolling tea estates complete the picture.",
    best:"Nov – Apr",capital:"Dispur",lang:"Assamese, Bodo",
    must:"Kaziranga National Park, Majuli Island, Kamakhya Temple, Brahmaputra River",
    tags:["UNESCO","Rhinos","Tea","River"]
  },
  {
    state:"Meghalaya", region:"northeast",
    place:"Living Root Bridges & Cherrapunji",
    img:"https://images.unsplash.com/photo-1518729371765-043bedd2b68b?w=800&q=80",
    emoji:"🌿",
    desc:"Meghalaya — 'Abode of Clouds' — is one of the world's wettest places. Living root bridges woven by Khasi tribes, Dawki's crystal-clear Umngot River, and Mawsmai Caves make it a nature lover's paradise.",
    best:"Sep – May",capital:"Shillong",lang:"Khasi, Garo, English",
    must:"Living Root Bridges, Dawki River, Shillong Peak, Mawlynnong Village",
    tags:["Living Bridges","Waterfalls","Tribes","Caves"]
  },
  {
    state:"Sikkim", region:"northeast",
    place:"Gangtok & Gurudongmar Lake",
    img:"https://images.unsplash.com/photo-1506905925346-21bda4d32df4?w=800&q=80",
    emoji:"🏔️",
    desc:"Tiny Sikkim packs extraordinary scenery — from Kangchenjunga to sacred Gurudongmar Lake at 17,800 ft. Prayer-flag-draped monasteries, rhododendron forests, and zero plastic policies make it India's greenest state.",
    best:"Mar – May / Oct – Dec",capital:"Gangtok",lang:"Nepali, Sikkimese, Lepcha",
    must:"Gurudongmar Lake, Rumtek Monastery, Nathula Pass, Tsomgo Lake",
    tags:["Himalaya","Monasteries","Lakes","Eco-Tourism"]
  },
  {
    state:"Manipur", region:"northeast",
    place:"Loktak Lake — Floating Islands",
    img:"https://images.unsplash.com/photo-1500534314209-a25ddb2bd429?w=800&q=80",
    emoji:"🌊",
    desc:"Manipur's Loktak Lake features unique floating islands called phumdis — one hosts the world's only floating national park, home to the endangered Sangai deer. Ima Keithel, the world's largest women-run market, is equally remarkable.",
    best:"Oct – Apr",capital:"Imphal",lang:"Meitei (Manipuri)",
    must:"Loktak Lake, Keibul Lamjao, Ima Keithel Market, Khonghampat Orchidarium",
    tags:["Floating Islands","Rare Wildlife","Culture","Nature"]
  },
  {
    state:"Arunachal Pradesh", region:"northeast",
    place:"Tawang Monastery",
    img:"https://images.unsplash.com/photo-1472214103451-9374bd1c798e?w=800&q=80",
    emoji:"🗻",
    desc:"Arunachal Pradesh — 'the Land of the Dawn-Lit Mountains' — features Tawang's 400-year-old Gelugpa monastery at 10,000 ft, Asia's largest. Sela Pass, Nuranang Falls, and diverse tribes add to its allure.",
    best:"Mar – Oct",capital:"Itanagar",lang:"Nyishi, Bengali, Adi",
    must:"Tawang Monastery, Sela Pass, Nuranang Falls, Ziro Valley",
    tags:["Monastery","Mountains","Tribes","UNESCO Aspirant"]
  },
  {
    state:"Nagaland", region:"northeast",
    place:"Hornbill Festival & Kohima",
    img:"https://images.unsplash.com/photo-1561481006-40b8b3a3ec23?w=800&q=80",
    emoji:"🥁",
    desc:"Nagaland comes alive in December for the Hornbill Festival — a week of Naga tribal dance, music, craft, and cuisine. The WWII Cemetery at Kohima, Dzukou Valley's rhododendrons, and warrior traditions make this uniquely compelling.",
    best:"Oct – May",capital:"Kohima",lang:"Nagamese, English",
    must:"Hornbill Festival, Kohima War Cemetery, Dzukou Valley, Longwa Village",
    tags:["Tribal Festivals","WWII History","Trekking","Culture"]
  },
  {
    state:"Mizoram", region:"northeast",
    place:"Phawngpui — Blue Mountain",
    img:"https://images.unsplash.com/photo-1484956086/xxxxxx?w=800&q=80",
    emoji:"🌄",
    desc:"Mizoram is a hill state of extraordinary cleanliness and order. Phawngpui — the Blue Mountain — is its highest peak. Champhai's border landscapes, Tam Dil Lake, and the Mizo people's rich choral music traditions are deeply memorable.",
    best:"Oct – Mar",capital:"Aizawl",lang:"Mizo",
    must:"Phawngpui National Park, Tam Dil Lake, Champhai, Vantawng Falls",
    tags:["Mountains","Nature","Music Culture","Cleanest State"]
  },
  {
    state:"Tripura", region:"northeast",
    place:"Neermahal — Water Palace",
    img:"https://images.unsplash.com/photo-1544551763-46a013bb70d5?w=800&q=80",
    emoji:"🏯",
    desc:"Tripura's Neermahal is India's largest water palace, floating in Rudrasagar Lake — a rare fusion of Hindu and Islamic architecture. Ujjayanta Palace, Unakoti rock carvings, and rich Bengali and tribal culture complete the picture.",
    best:"Oct – Mar",capital:"Agartala",lang:"Bengali, Kokborok",
    must:"Neermahal Water Palace, Ujjayanta Palace, Unakoti Rock Carvings, Sepahijala Sanctuary",
    tags:["Palace","Rock Carvings","Nature","Heritage"]
  },
  // ── CENTRAL ──
  {
    state:"Madhya Pradesh", region:"central",
    place:"Khajuraho & Kanha Tiger Reserve",
    img:"https://images.unsplash.com/photo-1548013146-72479768bada?w=800&q=80",
    emoji:"🐅",
    desc:"The 'Heart of India' beats with extraordinary wildlife and ancient art. Khajuraho's temples are a UNESCO treasure, while Kanha and Bandhavgarh national parks are India's finest tiger reserves.",
    best:"Oct – Mar",capital:"Bhopal",lang:"Hindi",
    must:"Khajuraho Temples, Kanha & Bandhavgarh Reserves, Sanchi Stupa, Pachmarhi",
    tags:["UNESCO Temples","Tigers","Stupas","Wildlife"]
  },
  {
    state:"Chhattisgarh", region:"central",
    place:"Chitrakote Falls & Bastar",
    img:"https://images.unsplash.com/photo-1433086966358-54859d0ed716?w=800&q=80",
    emoji:"💧",
    desc:"Chhattisgarh is India's tribal soul — the Bastar region hosts vibrant Adivasi cultures. Chitrakote, the 'Niagara of India', Tirathgarh Falls, and Kanger Valley National Park's stalactite caves are natural spectacles.",
    best:"Oct – Feb",capital:"Raipur",lang:"Hindi, Chhattisgarhi",
    must:"Chitrakote Falls, Bastar Tribal Markets, Kanger Valley Caves, Barnawapara Wildlife",
    tags:["Waterfalls","Tribal Art","Nature","Caves"]
  }
];

function makeCard(s, i) {
  const card = document.createElement('div');
  card.className = 'state-card';
  card.dataset.region = s.region;
  card.innerHTML = `
    <div class="card-img-wrap">
      <div class="card-img-fallback">${s.emoji}</div>
      <img class="card-img" 
           src="${s.img}" 
           alt="${s.state}" 
           loading="lazy"
           onerror="this.style.display='none'">
    </div>
    <div class="card-body">
      <div class="card-region">${s.region.toUpperCase()}</div>
      <div class="card-state">${s.state}</div>
      <div class="card-place">📍 ${s.place}</div>
      <p class="card-desc">${s.desc.substring(0,140)}…</p>
      <div class="card-tags">${s.tags.map(t=>`<span class="tag">${t}</span>`).join('')}</div>
    </div>`;
  card.addEventListener('click', () => openModal(i));
  return card;
}

function buildCards() {
  const grid = document.getElementById('statesGrid');
  states.forEach((s, i) => grid.appendChild(makeCard(s, i)));
}

function openModal(i) {
  const s = states[i];
  const img = document.getElementById('modalImg');
  img.style.display = 'block';
  img.src = s.img;
  img.alt = s.state;
  img.onerror = () => { img.style.display = 'none'; };
  document.getElementById('modalFallback').textContent = s.emoji;
  document.getElementById('modalRegion').textContent = s.region.toUpperCase() + ' INDIA';
  document.getElementById('modalTitle').textContent = s.state;
  document.getElementById('modalPlace').textContent = '📍 ' + s.place;
  document.getElementById('modalDesc').textContent = s.desc;
  document.getElementById('modalInfo').innerHTML = `
    <div class="info-item"><div class="info-label">Best Time to Visit</div><div class="info-val">${s.best}</div></div>
    <div class="info-item"><div class="info-label">Capital</div><div class="info-val">${s.capital}</div></div>
    <div class="info-item"><div class="info-label">Language(s)</div><div class="info-val">${s.lang}</div></div>
    <div class="info-item"><div class="info-label">Must Experience</div><div class="info-val" style="font-size:.82rem">${s.must}</div></div>`;
  document.getElementById('modalOverlay').classList.add('open');
  document.body.style.overflow = 'hidden';
}

function closeModalDirect() {
  document.getElementById('modalOverlay').classList.remove('open');
  document.body.style.overflow = '';
}
function closeModalOutside(e) {
  if (e.target === document.getElementById('modalOverlay')) closeModalDirect();
}
document.addEventListener('keydown', e => { if(e.key==='Escape') closeModalDirect(); });

document.querySelectorAll('.filter-btn').forEach(btn => {
  btn.addEventListener('click', () => {
    document.querySelectorAll('.filter-btn').forEach(b => b.classList.remove('active'));
    btn.classList.add('active');
    const f = btn.dataset.filter;
    document.querySelectorAll('.state-card').forEach(card => {
      card.classList.toggle('hidden', f !== 'all' && card.dataset.region !== f);
    });
  });
});

buildCards();
</script>
</body>
</html>
