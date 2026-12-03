# Classy-womaniya-makeup-studeio-and-academy
Saloon and academy classy womeniya learn and grow
classy-womaniya-website/
├── index.html
└── assets/
    └── images/
        ├── opt_hero_bridal.jpg        (Binary image asset — cannot be exported as text)
        ├── opt_about_artistry.jpg     (Binary image asset — cannot be exported as text)
        ├── opt_service_bridal.jpg     (Binary image asset — cannot be exported as text)
        ├── opt_service_party.jpg      (Binary image asset — cannot be exported as text)
        ├── opt_service_hair.jpg       (Binary image asset — cannot be exported as text)
        ├── opt_academy_studio.jpg     (Binary image asset — cannot be exported as text)
        └── opt_bridal_profile.jpg     (Binary image asset — cannot be exported as text)
        <!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Classy Womaniya Makeup Studio &amp; Academy | Bridal Makeup &amp; Professional Makeup Courses in Bilaspur</title>
  <meta name="description" content="Discover Classy Womaniya Makeup Studio & Academy in Bilaspur, Chhattisgarh. Explore bridal makeup, professional makeup artistry and makeup training courses." />

  <!-- Structured Data (Verified Business Info Only) -->
  <script type="application/ld+json">
  {
    "@context": "https://schema.org",
    "@type": "BeautySalon",
    "name": "Classy Womaniya Makeup Studio & Academy",
    "telephone": "+91-88044-42222",
    "address": {
      "@type": "PostalAddress",
      "streetAddress": "Bhagat Bricks, 27, Khali Chowk, Mungeli Road",
      "addressLocality": "Bilaspur",
      "addressRegion": "Chhattisgarh",
      "postalCode": "495001",
      "addressCountry": "IN"
    },
    "hasMap": "https://maps.google.com/maps?cid=18308582459272066132",
    "aggregateRating": {
      "@type": "AggregateRating",
      "ratingValue": "4.9",
      "reviewCount": "110"
    }
  }
  </script>

  <!-- Fonts -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;0,500;0,600;0,700;1,400;1,600&family=Inter:wght@300;400;500;600&display=swap" rel="stylesheet" />

  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com/3.4.17"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            obsidian: '#080706',
            charcoal: '#11100E',
            burgundy: '#310D19',
            champagne: '#D6B477',
            metallic: '#B99559',
            ivory: '#F4EEE5',
            muted: '#B6AA9A',
          },
          fontFamily: {
            serif: ['"Cormorant Garamond"', 'Georgia', 'serif'],
            sans: ['Inter', 'system-ui', 'sans-serif'],
          }
        }
      }
    };
  </script>

  <!-- Three.js & Lucide -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
  <script src="https://unpkg.com/lucide@0.460.0/dist/umd/lucide.min.js"></script>

  <style>
    :root {
      --bg-primary: #080706;
      --bg-secondary: #11100E;
      --burgundy: #310D19;
      --gold: #D6B477;
      --gold-deep: #B99559;
      --ivory: #F4EEE5;
      --muted: #B6AA9A;
    }

    html, body {
      background-color: var(--bg-primary);
      color: var(--ivory);
      font-family: 'Inter', system-ui, sans-serif;
      overflow-x: hidden;
    }

    /* Editorial Scrollbar */
    ::-webkit-scrollbar { width: 6px; }
    ::-webkit-scrollbar-track { background: #080706; }
    ::-webkit-scrollbar-thumb { background: #3a3126; }
    ::-webkit-scrollbar-thumb:hover { background: #D6B477; }

    /* Reveal Animations */
    .reveal {
      opacity: 0;
      transform: translateY(28px);
      transition: opacity 0.85s cubic-bezier(0.22, 1, 0.36, 1), transform 0.85s cubic-bezier(0.22, 1, 0.36, 1);
    }
    .reveal.is-visible {
      opacity: 1;
      transform: translateY(0);
    }

    /* Hero Entrance */
    @keyframes heroFadeUp {
      from { opacity: 0; transform: translateY(26px); }
      to { opacity: 1; transform: translateY(0); }
    }
    .hero-stagger-1 { animation: heroFadeUp 0.9s cubic-bezier(0.22, 1, 0.36, 1) 0.15s both; }
    .hero-stagger-2 { animation: heroFadeUp 0.9s cubic-bezier(0.22, 1, 0.36, 1) 0.35s both; }
    .hero-stagger-3 { animation: heroFadeUp 0.9s cubic-bezier(0.22, 1, 0.36, 1) 0.55s both; }
    .hero-stagger-4 { animation: heroFadeUp 0.9s cubic-bezier(0.22, 1, 0.36, 1) 0.75s both; }

    /* 3D Tilt Cards */
    .tilt-card {
      transform-style: preserve-3d;
      transition: transform 0.35s cubic-bezier(0.22, 1, 0.36, 1), border-color 0.35s ease, box-shadow 0.35s ease;
      will-change: transform;
    }
    .tilt-card:hover {
      border-color: rgba(214, 180, 119, 0.55);
      box-shadow: 0 24px 55px -16px rgba(0, 0, 0, 0.85), 0 0 32px -10px rgba(214, 180, 119, 0.18);
    }
    .tilt-inner {
      transform: translateZ(18px);
    }

    /* Subtle Metallic Sheen */
    .gold-hairline {
      height: 1px;
      background: linear-gradient(90deg, transparent, rgba(214, 180, 119, 0.55), transparent);
    }

    /* Nav Active Link */
    .nav-link {
      position: relative;
      transition: color 0.25s ease;
    }
    .nav-link::after {
      content: '';
      position: absolute;
      left: 0;
      bottom: -4px;
      width: 0%;
      height: 1px;
      background-color: #D6B477;
      transition: width 0.3s cubic-bezier(0.22, 1, 0.36, 1);
    }
    .nav-link:hover::after,
    .nav-link.active::after {
      width: 100%;
    }
    .nav-link.active {
      color: #D6B477;
    }

    /* Desktop Cursor Halo */
    #cursor-glow {
      position: fixed;
      width: 340px;
      height: 340px;
      border-radius: 50%;
      background: radial-gradient(circle, rgba(214, 180, 119, 0.08) 0%, rgba(49, 13, 25, 0.04) 45%, transparent 72%);
      pointer-events: none;
      transform: translate(-50%, -50%);
      z-index: 40;
      transition: opacity 0.3s ease;
      opacity: 0;
    }

    /* Accordion */
    .accordion-content {
      max-height: 0;
      overflow: hidden;
      transition: max-height 0.4s cubic-bezier(0.22, 1, 0.36, 1);
    }
    .accordion-content.open {
      max-height: 480px;
    }

    @media (prefers-reduced-motion: reduce) {
      .reveal { opacity: 1; transform: none; transition: none; }
      .hero-stagger-1, .hero-stagger-2, .hero-stagger-3, .hero-stagger-4 { animation: none; opacity: 1; }
    }
  </style>
</head>
<body class="bg-obsidian text-ivory antialiased selection:bg-champagne/30 selection:text-ivory pb-16 lg:pb-0">

  <!-- Desktop Subtle Cursor Halo -->
  <div id="cursor-glow" class="hidden lg:block" aria-hidden="true"></div>

  <!-- STICKY NAVIGATION -->
  <header id="main-nav" class="fixed top-0 left-0 right-0 z-50 transition-all duration-500 bg-transparent">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex items-center justify-between h-20">
        <!-- Brand Logo -->
        <a href="#home" class="group flex flex-col leading-none focus:outline-none shrink-0 whitespace-nowrap">
          <span class="font-serif text-lg sm:text-xl tracking-[0.2em] text-ivory group-hover:text-champagne transition-colors font-semibold">CLASSY WOMANIYA</span>
          <span class="text-[8.5px] tracking-[0.3em] uppercase text-champagne/80 mt-1">Makeup Studio &amp; Academy</span>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden xl:flex items-center gap-5 text-[10.5px] uppercase tracking-[0.15em] text-ivory/85 whitespace-nowrap" aria-label="Primary Navigation">
          <a href="#home" class="nav-link active" data-nav="home">Home</a>
          <a href="#about" class="nav-link" data-nav="about">About Us</a>
          <a href="#services" class="nav-link" data-nav="services">Services</a>
          <a href="#gallery" class="nav-link" data-nav="gallery">Bridal Gallery</a>
          <a href="#academy" class="nav-link" data-nav="academy">Academy</a>
          <a href="#courses" class="nav-link" data-nav="courses">Courses</a>
          <a href="#testimonials" class="nav-link" data-nav="testimonials">Testimonials</a>
          <a href="#contact" class="nav-link" data-nav="contact">Contact</a>
        </nav>

        <!-- Right CTA & Mobile Menu Toggle -->
        <div class="flex items-center gap-3 shrink-0">
          <a href="#booking" class="hidden sm:inline-flex items-center gap-2 px-4 py-2.5 border border-champagne/70 bg-champagne/10 hover:bg-champagne hover:text-obsidian text-champagne text-[10.5px] uppercase tracking-[0.16em] font-medium transition-all duration-300 whitespace-nowrap">
            Book An Appointment
          </a>
          <button id="mobile-menu-btn" type="button" class="xl:hidden p-2 text-ivory hover:text-champagne border border-ivory/15" aria-label="Open Navigation Menu" aria-expanded="false">
            <i data-lucide="menu" class="w-5 h-5"></i>
          </button>
        </div>
      </div>
    </div>
  </header>

  <!-- MOBILE NAVIGATION DRAWER -->
  <div id="mobile-drawer" class="fixed inset-0 z-50 bg-obsidian/98 backdrop-blur-xl hidden flex-col justify-between p-6 overflow-y-auto" role="dialog" aria-modal="true" aria-label="Mobile Navigation">
    <div class="flex items-center justify-between border-b border-champagne/20 pb-4">
      <div>
        <div class="font-serif text-xl tracking-[0.22em] text-ivory font-semibold">CLASSY WOMANIYA</div>
        <div class="text-[9px] tracking-[0.3em] uppercase text-champagne mt-0.5">Bilaspur, Chhattisgarh</div>
      </div>
      <button id="mobile-close-btn" type="button" class="p-2 text-ivory hover:text-champagne border border-ivory/20" aria-label="Close Navigation Menu">
        <i data-lucide="x" class="w-5 h-5"></i>
      </button>
    </div>

    <nav class="flex flex-col gap-4 my-8 font-serif text-2xl tracking-wider">
      <a href="#home" class="mobile-nav-link py-1.5 text-ivory hover:text-champagne border-b border-white/5">Home</a>
      <a href="#about" class="mobile-nav-link py-1.5 text-ivory hover:text-champagne border-b border-white/5">About Us</a>
      <a href="#services" class="mobile-nav-link py-1.5 text-ivory hover:text-champagne border-b border-white/5">Services</a>
      <a href="#gallery" class="mobile-nav-link py-1.5 text-ivory hover:text-champagne border-b border-white/5">Bridal Gallery</a>
      <a href="#academy" class="mobile-nav-link py-1.5 text-ivory hover:text-champagne border-b border-white/5">Academy</a>
      <a href="#courses" class="mobile-nav-link py-1.5 text-ivory hover:text-champagne border-b border-white/5">Courses</a>
      <a href="#testimonials" class="mobile-nav-link py-1.5 text-ivory hover:text-champagne border-b border-white/5">Testimonials</a>
      <a href="#contact" class="mobile-nav-link py-1.5 text-ivory hover:text-champagne border-b border-white/5">Contact</a>
    </nav>

    <div class="space-y-3 pt-4 border-t border-champagne/20">
      <a href="#booking" class="mobile-nav-link block w-full text-center py-3.5 bg-champagne text-obsidian text-xs uppercase tracking-[0.22em] font-semibold">
        Book An Appointment
      </a>
      <a href="tel:+918804442222" target="_top" onclick="handleCallClick(event)" class="block w-full text-center py-3 border border-champagne/50 text-champagne text-xs uppercase tracking-[0.2em]">
        Call +91 88044 42222
      </a>
    </div>
  </div>

  <!-- 1. FULL-SCREEN CINEMATIC HERO -->
  <section id="home" class="relative min-h-screen flex items-center overflow-hidden bg-obsidian">
    <!-- Hero Background Image with Parallax Layer -->
    <div id="hero-bg-layer" class="absolute inset-0 scale-105 transition-transform duration-300 ease-out">
      <img src="assets/images/opt_hero_bridal.jpg" alt="Bridal luxury makeup artistry portrait" class="w-full h-full object-cover object-center opacity-80" />
      <div class="absolute inset-0 bg-gradient-to-r from-[#080706] via-[#080706]/80 to-[#080706]/25"></div>
      <div class="absolute inset-0 bg-gradient-to-t from-[#080706] via-transparent to-[#080706]/55"></div>
    </div>

    <!-- Three.js Ambient 3D Gold Dust Canvas -->
    <canvas id="hero-canvas" class="absolute inset-0 w-full h-full pointer-events-none z-10" aria-hidden="true"></canvas>

    <!-- Hero Content -->
    <div class="relative z-20 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 pt-28 pb-24 w-full">
      <div class="max-w-2xl">
        <div class="hero-stagger-1 inline-flex items-center gap-3 mb-6">
          <span class="w-8 h-px bg-champagne"></span>
          <span class="text-[11px] uppercase tracking-[0.32em] text-champagne font-medium">Bilaspur &middot; Bridal Studio &amp; Academy</span>
        </div>

        <h1 class="hero-stagger-2 font-serif text-4xl sm:text-6xl lg:text-[4.25rem] leading-[1.06] tracking-wide text-ivory font-normal">
          THE ART OF <span class="italic text-champagne">BEAUTY.</span><br />
          THE POWER OF <span class="italic text-champagne">CONFIDENCE.</span>
        </h1>

        <p class="hero-stagger-3 mt-6 text-base sm:text-lg text-muted leading-relaxed max-w-xl font-light">
          Where timeless elegance meets professional makeup artistry. Discover your beauty, transform your vision and master the art of makeup.
        </p>

        <div class="hero-stagger-4 mt-10 flex flex-col sm:flex-row items-stretch sm:items-center gap-4">
          <a href="#services" class="inline-flex items-center justify-center gap-3 px-8 py-4 bg-champagne hover:bg-metallic text-obsidian text-xs uppercase tracking-[0.22em] font-semibold transition-all duration-300">
            Explore Our Services
            <i data-lucide="arrow-right" class="w-4 h-4"></i>
          </a>
          <a href="#academy" class="inline-flex items-center justify-center gap-3 px-8 py-4 border border-champagne/60 hover:border-champagne bg-obsidian/50 hover:bg-burgundy/40 text-ivory text-xs uppercase tracking-[0.22em] font-medium transition-all duration-300">
            Join Our Academy
          </a>
        </div>

        <!-- Verified Rating Pill -->
        <div class="hero-stagger-4 mt-10 inline-flex items-center gap-4 px-4 py-2.5 bg-charcoal/85 border border-champagne/25 backdrop-blur-md">
          <div class="flex items-center gap-1 text-champagne">
            <i data-lucide="star" class="w-3.5 h-3.5 fill-champagne"></i>
            <span class="text-sm font-semibold text-ivory">4.9/5</span>
          </div>
          <span class="w-px h-4 bg-champagne/25"></span>
          <span class="text-xs text-muted tracking-wide">110 Verified Google Reviews &middot; Bilaspur</span>
        </div>
      </div>
    </div>

    <!-- Scroll Indicator -->
    <a href="#about" class="hidden sm:flex absolute bottom-8 left-1/2 -translate-x-1/2 z-20 flex-col items-center gap-2 text-champagne/80 hover:text-champagne transition-colors" aria-label="Scroll to About section">
      <span class="text-[10px] uppercase tracking-[0.3em]">Scroll</span>
      <span class="w-px h-8 bg-gradient-to-b from-champagne to-transparent animate-pulse"></span>
    </a>
  </section>

  <!-- 2. ABOUT THE BRAND -->
  <section id="about" class="relative py-24 sm:py-32 bg-charcoal border-t border-champagne/15">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="grid lg:grid-cols-12 gap-12 lg:gap-16 items-center">
        <!-- Editorial Portrait -->
        <div class="lg:col-span-5 reveal">
          <div class="relative group">
            <div class="absolute -inset-3 border border-champagne/25 pointer-events-none transition-transform duration-500 group-hover:translate-x-1.5 group-hover:translate-y-1.5"></div>
            <div class="relative overflow-hidden bg-obsidian aspect-[3/4]">
              <img src="assets/images/opt_about_artistry.jpg" loading="lazy" alt="Editorial beauty artistry at Classy Womaniya studio" class="w-full h-full object-cover transition-transform duration-700 group-hover:scale-105" />
              <div class="absolute bottom-3 left-3 px-3 py-1 bg-obsidian/80 border border-champagne/30 text-[10px] uppercase tracking-[0.18em] text-muted">
                Editorial Visual &middot; Illustrative
              </div>
            </div>
          </div>
        </div>

        <!-- Brand Story -->
        <div class="lg:col-span-7 reveal">
          <div class="inline-flex items-center gap-3 mb-4">
            <span class="w-6 h-px bg-champagne"></span>
            <span class="text-[11px] uppercase tracking-[0.3em] text-champagne">About Classy Womaniya</span>
          </div>

          <h2 class="font-serif text-3xl sm:text-5xl leading-[1.12] text-ivory font-normal">
            BEAUTY IS AN ART.<br />
            WE MAKE IT <span class="italic text-champagne">PERSONAL.</span>
          </h2>

          <div class="mt-6 space-y-4 text-muted text-base leading-relaxed font-light">
            <p>
              At Classy Womaniya Makeup Studio &amp; Academy, beauty is more than makeup. It is confidence, creativity and the art of bringing out your best.
            </p>
            <p>
              From special occasions and bridal transformations to professional makeup education, we bring artistry and dedication to every experience.
            </p>
            <p>
              Whether you are preparing for your most special day or beginning your journey as a makeup artist, we help you take the next step with confidence.
            </p>
          </div>

          <!-- 4 Brand Highlights -->
          <div class="mt-10 grid sm:grid-cols-2 gap-4">
            <div class="p-4 bg-obsidian/70 border border-champagne/20 flex items-start gap-3.5">
              <i data-lucide="sparkles" class="w-5 h-5 text-champagne shrink-0 mt-0.5"></i>
              <div>
                <h3 class="text-sm font-medium text-ivory tracking-wide">Professional Makeup Artistry</h3>
                <p class="text-xs text-muted mt-1">Tailored skin-first techniques crafted for camera and real-life radiance.</p>
              </div>
            </div>
            <div class="p-4 bg-obsidian/70 border border-champagne/20 flex items-start gap-3.5">
              <i data-lucide="crown" class="w-5 h-5 text-champagne shrink-0 mt-0.5"></i>
              <div>
                <h3 class="text-sm font-medium text-ivory tracking-wide">Bridal Beauty Expertise</h3>
                <p class="text-xs text-muted mt-1">Bespoke traditional and contemporary bridal looks in Bilaspur.</p>
              </div>
            </div>
            <div class="p-4 bg-obsidian/70 border border-champagne/20 flex items-start gap-3.5">
              <i data-lucide="graduation-cap" class="w-5 h-5 text-champagne shrink-0 mt-0.5"></i>
              <div>
                <h3 class="text-sm font-medium text-ivory tracking-wide">Practical Makeup Training</h3>
                <p class="text-xs text-muted mt-1">Hands-on studio instruction in makeup artistry and hairstyling.</p>
              </div>
            </div>
            <div class="p-4 bg-obsidian/70 border border-champagne/20 flex items-start gap-3.5">
              <i data-lucide="briefcase" class="w-5 h-5 text-champagne shrink-0 mt-0.5"></i>
              <div>
                <h3 class="text-sm font-medium text-ivory tracking-wide">Portfolio &amp; Career Opportunities</h3>
                <p class="text-xs text-muted mt-1">Portfolio shoots, work support and paid internship opportunities.</p>
              </div>
            </div>
          </div>

          <!-- Verified Statistics Only -->
          <div class="mt-10 pt-8 border-t border-champagne/15 grid grid-cols-3 gap-6">
            <div>
              <div class="font-serif text-3xl sm:text-4xl text-champagne"><span class="stat-counter" data-target="4.9" data-decimals="1">4.9</span>/5</div>
              <div class="text-[11px] uppercase tracking-[0.16em] text-muted mt-1">Google Rating</div>
            </div>
            <div>
              <div class="font-serif text-3xl sm:text-4xl text-champagne"><span class="stat-counter" data-target="110" data-decimals="0">110</span></div>
              <div class="text-[11px] uppercase tracking-[0.16em] text-muted mt-1">Google Reviews</div>
            </div>
            <div>
              <div class="font-serif text-3xl sm:text-4xl text-champagne">3</div>
              <div class="text-[11px] uppercase tracking-[0.16em] text-muted mt-1">Academy Courses</div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- 3. PROFESSIONAL SERVICES -->
  <section id="services" class="py-24 sm:py-32 bg-obsidian relative">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
       <!-- 7. PORTFOLIO & GALLERY -->
  <section id="gallery" class="py-24 sm:py-32 bg-charcoal border-t border-champagne/15">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex flex-col lg:flex-row lg:items-end justify-between gap-6 mb-10 reveal">
        <div>
          <div class="inline-flex items-center gap-3 mb-3">
            <span class="w-6 h-px bg-champagne"></span>
            <span class="text-[11px] uppercase tracking-[0.3em] text-champagne">Visual Showcase</span>
          </div>
          <h2 class="font-serif text-3xl sm:text-5xl text-ivory font-normal">
            PORTFOLIO &amp; <span class="italic text-champagne">GALLERY</span>
          </h2>
          <p class="mt-2 text-xs text-muted max-w-xl">
            Illustrative editorial campaign visuals representing our lookbooks. Replace with authentic client and student photography as studio archives are uploaded.
          </p>
        </div>

        <!-- Category Filters -->
        <div id="gallery-filters" class="flex flex-wrap gap-2" role="tablist" aria-label="Portfolio Categories"></div>
      </div>

      <!-- Editorial Masonry Grid -->
      <div id="gallery-grid" class="columns-1 sm:columns-2 lg:columns-3 gap-6 space-y-6"></div>
    </div>
  </section>

  <!-- 8. WHY CHOOSE US -->
  <section class="py-24 bg-obsidian border-y border-champagne/15">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="text-center max-w-2xl mx-auto mb-14 reveal">
        <span class="text-[11px] uppercase tracking-[0.3em] text-champagne block mb-3">The Studio Standard</span>
        <h2 class="font-serif text-3xl sm:text-5xl text-ivory font-normal">
          WHY CHOOSE <span class="italic text-champagne">CLASSY WOMANIYA</span>
        </h2>
      </div>

      <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-6 reveal">
        <div class="p-7 bg-charcoal border border-champagne/20 hover:border-champagne/50 transition-colors">
          <i data-lucide="wand-2" class="w-6 h-6 text-champagne mb-4"></i>
          <h3 class="font-serif text-xl text-ivory mb-2">1. Professional Makeup Artistry</h3>
          <p class="text-xs text-muted leading-relaxed">Refined, skin-harmonized application tailored for bridal, reception and editorial photography.</p>
        </div>
        <div class="p-7 bg-charcoal border border-champagne/20 hover:border-champagne/50 transition-colors">
          <i data-lucide="book-open" class="w-6 h-6 text-champagne mb-4"></i>
          <h3 class="font-serif text-xl text-ivory mb-2">2. Dedicated Makeup Education</h3>
          <p class="text-xs text-muted leading-relaxed">Structured 15-day, 30-day and 45-day academy programs leading to a Diploma in Makeup &amp; Hairstyles.</p>
        </div>
        <div class="p-7 bg-charcoal border border-champagne/20 hover:border-champagne/50 transition-colors">
          <i data-lucide="layers" class="w-6 h-6 text-champagne mb-4"></i>
          <h3 class="font-serif text-xl text-ivory mb-2">3. Practical Learning Experience</h3>
          <p class="text-xs text-muted leading-relaxed">Hands-on studio practice covering skin prep, hairstyling, draping and kit mastery.</p>
        </div>
        <div class="p-7 bg-charcoal border border-champagne/20 hover:border-champagne/50 transition-colors">
          <i data-lucide="camera" class="w-6 h-6 text-champagne mb-4"></i>
          <h3 class="font-serif text-xl text-ivory mb-2">4. Portfolio Shoot Opportunities</h3>
          <p class="text-xs text-muted leading-relaxed">Every academy course includes a dedicated portfolio shoot to launch your professional presence.</p>
        </div>
        <div class="p-7 bg-charcoal border border-champagne/20 hover:border-champagne/50 transition-colors">
          <i data-lucide="award" class="w-6 h-6 text-champagne mb-4"></i>
          <h3 class="font-serif text-xl text-ivory mb-2">5. Work Support &amp; Paid Internships</h3>
          <p class="text-xs text-muted leading-relaxed">Guidance beyond the classroom with work support and paid internship opportunities.</p>
        </div>
        <div class="p-7 bg-charcoal border border-champagne/20 hover:border-champagne/50 transition-colors">
          <i data-lucide="gem" class="w-6 h-6 text-champagne mb-4"></i>
          <h3 class="font-serif text-xl text-ivory mb-2">6. Professional Beauty Environment</h3>
          <p class="text-xs text-muted leading-relaxed">A welcoming, appointment-led studio in Bilaspur rated 4.9/5 across 110 Google reviews.</p>
        </div>
      </div>
    </div>
  </section>

  <!-- 9. CLIENT TESTIMONIALS & TRUST -->
  <section id="testimonials" class="py-24 sm:py-32 bg-charcoal">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="grid lg:grid-cols-12 gap-12 items-center">
        <!-- Large Gold Rating Presentation -->
        <div class="lg:col-span-5 reveal">
          <span class="text-[11px] uppercase tracking-[0.3em] text-champagne block mb-3">Verified Google Reputation</span>
          <div class="font-serif text-6xl sm:text-7xl text-champagne leading-none">4.9<span class="text-3xl text-muted">/5</span></div>
          <div class="flex items-center gap-1.5 mt-4 text-champagne" aria-label="4.9 out of 5 stars">
            <i data-lucide="star" class="w-5 h-5 fill-champagne"></i>
            <i data-lucide="star" class="w-5 h-5 fill-champagne"></i>
            <i data-lucide="star" class="w-5 h-5 fill-champagne"></i>
            <i data-lucide="star" class="w-5 h-5 fill-champagne"></i>
            <i data-lucide="star" class="w-5 h-5 fill-champagne"></i>
          </div>
          <p class="mt-3 text-sm text-ivory font-medium tracking-wide">Based on 110 Google Reviews</p>
          <p class="mt-3 text-xs text-muted leading-relaxed max-w-sm">
            Authentic review excerpts from our verified Google Business Profile in Bilaspur.
          </p>
          <a href="https://maps.google.com/maps?cid=18308582459272066132" target="_blank" rel="noopener noreferrer" class="mt-7 inline-flex items-center gap-3 px-7 py-3.5 border border-champagne text-champagne hover:bg-champagne hover:text-obsidian text-xs uppercase tracking-[0.2em] font-medium transition-colors">
            See What Our Clients Say
            <i data-lucide="external-link" class="w-4 h-4"></i>
          </a>
        </div>

        <!-- Review Carousel -->
        <div class="lg:col-span-7 reveal">
          <div class="relative bg-obsidian border border-champagne/25 p-8 sm:p-10">
            <div class="flex items-center justify-between mb-6">
              <span class="text-[10px] uppercase tracking-[0.26em] text-champagne">Verified Google Review</span>
              <div class="flex items-center gap-2">
                <button id="review-prev" type="button" class="p-2 border border-champagne/30 text-ivory hover:text-champagne hover:border-champagne transition-colors" aria-label="Previous Review">
                  <i data-lucide="chevron-left" class="w-4 h-4"></i>
                </button>
                <button id="review-next" type="button" class="p-2 border border-champagne/30 text-ivory hover:text-champagne hover:border-champagne transition-colors" aria-label="Next Review">
                  <i data-lucide="chevron-right" class="w-4 h-4"></i>
                </button>
              </div>
            </div>

            <div id="review-card-body" class="min-h-[150px] flex flex-col justify-between"></div>

            <div id="review-dots" class="flex items-center gap-2 mt-6"></div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- 10. APPOINTMENT BOOKING SYSTEM -->
  <section id="booking" class="py-24 sm:py-32 bg-obsidian border-t border-champagne/20 relative">
    <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 reveal">
      <div class="text-center mb-12">
        <span class="text-[11px] uppercase tracking-[0.3em] text-champagne block mb-3">Studio Reservations</span>
        <h2 class="font-serif text-3xl sm:text-5xl text-ivory font-normal">
          REQUEST AN <span class="italic text-champagne">APPOINTMENT</span>
        </h2>
        <p class="mt-3 text-sm text-muted font-light">
          Submit your preferred date and service. Your enquiry opens directly in WhatsApp (+91 88044 42222) for confirmation by our studio team.
        </p>
      </div>

      <form id="booking-form" novalidate class="bg-charcoal border border-champagne/30 p-6 sm:p-10 space-y-6">
        <div class="grid sm:grid-cols-2 gap-6">
          <div>
            <label for="book-name" class="block text-[11px] uppercase tracking-[0.2em] text-champagne mb-2">Full Name *</label>
            <input id="book-name" type="text" required placeholder="Enter your full name" class="w-full bg-obsidian border border-champagne/25 focus:border-champagne px-4 py-3 text-sm text-ivory placeholder:text-muted/50 focus:outline-none" />
          </div>
          <div>
            <label for="book-phone" class="block text-[11px] uppercase tracking-[0.2em] text-champagne mb-2">Phone Number *</label>
            <input id="book-phone" type="tel" required placeholder="10-digit mobile number" class="w-full bg-obsidian border border-champagne/25 focus:border-champagne px-4 py-3 text-sm text-ivory placeholder:text-muted/50 focus:outline-none" />
          </div>
        </div>

        <div class="grid sm:grid-cols-3 gap-6">
          <div>
            <label for="book-service" class="block text-[11px] uppercase tracking-[0.2em] text-champagne mb-2">Service Required *</label>
            <select id="book-service" required class="w-full bg-obsidian border border-champagne/25 focus:border-champagne px-4 py-3 text-sm text-ivory focus:outline-none">
              <option value="">Select a service</option>
              <option value="Bridal Makeup">Bridal Makeup</option>
              <option value="Party Makeup">Party Makeup</option>
              <option value="Engagement Makeup">Engagement Makeup</option>
              <option value="Reception Makeup">Reception Makeup</option>
              <option value="Hairstyling">Hairstyling</option>
              <option value="Special Occasion Makeup">Special Occasion Makeup</option>
              <option value="Academy Course Enquiry">Academy Course Enquiry</option>
            </select>
          </div>
          <div>
            <label for="book-date" class="block text-[11px] uppercase tracking-[0.2em] text-champagne mb-2">Preferred Date *</label>
            <input id="book-date" type="date" required class="w-full bg-obsidian border border-champagne/25 focus:border-champagne px-4 py-3 text-sm text-ivory focus:outline-none" />
          </div>
          <div>
            <label for="book-time" class="block text-[11px] uppercase tracking-[0.2em] text-champagne mb-2">Preferred Time *</label>
            <select id="book-time" required class="w-full bg-obsidian border border-champagne/25 focus:border-champagne px-4 py-3 text-sm text-ivory focus:outline-none">
              <option value="">Select time slot</option>
              <option value="Morning (10:00 AM - 12:30 PM)">Morning (10:00 AM – 12:30 PM)</option>
              <option value="Afternoon (12:30 PM - 04:00 PM)">Afternoon (12:30 PM – 04:00 PM)</option>
              <option value="Evening (04:00 PM - 07:30 PM)">Evening (04:00 PM – 07:30 PM)</option>
            </select>
          </div>
        </div>

        <div>
          <label for="book-message" class="block text-[11px] uppercase tracking-[0.2em] text-champagne mb-2">Additional Message</label>
          <textarea id="book-message" rows="3" placeholder="Share event details, venue or specific look preferences (optional)" class="w-full bg-obsidian border border-champagne/25 focus:border-champagne px-4 py-3 text-sm text-ivory placeholder:text-muted/50 focus:outline-none"></textarea>
        </div>

        <div id="booking-feedback" class="hidden p-4 text-sm border" role="status" aria-live="polite"></div>

        <button type="submit" class="w-full py-4 bg-champagne hover:bg-metallic text-obsidian text-xs uppercase tracking-[0.24em] font-semibold transition-colors flex items-center justify-center gap-3">
          <i data-lucide="message-circle" class="w-4 h-4"></i>
          Request Appointment via WhatsApp
        </button>
      </form>
    </div>
  </section>

  <!-- 11. CONTACT & LOCATION -->
  <section id="contact" class="py-24 sm:py-32 bg-charcoal border-t border-champagne/15">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="grid lg:grid-cols-12 gap-10">
        <!-- Studio Info & Quick Contact -->
        <div class="lg:col-span-5 space-y-8 reveal">
          <div>
            <span class="text-[11px] uppercase tracking-[0.3em] text-champagne block mb-3">Visit The Studio</span>
            <h2 class="font-serif text-3xl sm:text-5xl text-ivory font-normal">
              CONTACT &amp; <span class="italic text-champagne">LOCATION</span>
            </h2>
          </div>

          <div class="space-y-5 text-sm">
            <div class="flex items-start gap-4">
              <i data-lucide="map-pin" class="w-5 h-5 text-champagne shrink-0 mt-1"></i>
              <div>
                <div class="text-ivory font-medium">Classy Womaniya Makeup Studio &amp; Academy</div>
                <p class="text-muted mt-1 leading-relaxed">
                  Bhagat Bricks, 27, Khali Chowk,<br />
                  Mungeli Road, Bilaspur,<br />
                  Chhattisgarh – 495001, India.
                </p>
              </div>
            </div>

            <div class="flex items-center gap-4">
              <i data-lucide="phone" class="w-5 h-5 text-champagne shrink-0"></i>
              <a href="tel:+918804442222" target="_top" onclick="handleCallClick(event)" class="text-ivory hover:text-champagne transition-colors font-medium">+91 88044 42222</a>
            </div>
          </div>

          <div class="flex flex-wrap gap-3">
            <a href="tel:+918804442222" target="_top" onclick="handleCallClick(event)" class="inline-flex items-center gap-2 px-5 py-3 bg-obsidian border border-champagne/50 hover:border-champagne text-ivory text-xs uppercase tracking-[0.18em] transition-colors">
              <i data-lucide="phone-call" class="w-4 h-4 text-champagne"></i>
              Call Now
            </a>
            <a href="https://wa.me/918804442222?text=Hello%20Classy%20Womaniya%20Makeup%20Studio%20%26%20Academy%2C%20I%20would%20like%20to%20connect%20regarding%20a%20studio%20enquiry." target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2 px-5 py-3 bg-champagne hover:bg-metallic text-obsidian text-xs uppercase tracking-[0.18em] font-semibold transition-colors">
              <i data-lucide="message-circle" class="w-4 h-4"></i>
              WhatsApp Chat
            </a>
            <a href="https://maps.google.com/maps?cid=18308582459272066132" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2 px-5 py-3 border border-champagne/40 hover:border-champagne text-champagne text-xs uppercase tracking-[0.18em] transition-colors">
              <i data-lucide="navigation" class="w-4 h-4"></i>
              Get Directions
            </a>
          </div>

          <!-- Quick Contact Enquiry Form -->
          <form id="contact-form" novalidate class="p-6 bg-obsidian border border-champagne/20 space-y-4">
            <h3 class="font-serif text-xl text-ivory">Send a Quick Enquiry</h3>
            <input id="contact-name" type="text" required placeholder="Your Name *" class="w-full bg-charcoal border border-champagne/20 focus:border-champagne px-3.5 py-2.5 text-sm text-ivory placeholder:text-muted/50 focus:outline-none" />
            <input id="contact-msg" type="text" required placeholder="Your Question (Services, Courses or Timings) *" class="w-full bg-charcoal border border-champagne/20 focus:border-champagne px-3.5 py-2.5 text-sm text-ivory placeholder:text-muted/50 focus:outline-none" />
            <div id="contact-feedback" class="hidden text-xs p-2.5 border"></div>
            <button type="submit" class="w-full py-3 border border-champagne text-champagne hover:bg-champagne hover:text-obsidian text-xs uppercase tracking-[0.2em] font-medium transition-colors">
              Send via WhatsApp
            </button>
          </form>
        </div>

        <!-- Direct Google Maps Location Launcher (No Map Photo) -->
        <div class="lg:col-span-7 reveal">
          <a href="https://maps.google.com/maps?cid=18308582459272066132" target="_blank" rel="noopener noreferrer" class="group block h-full min-h-[420px] border border-champagne/35 hover:border-champagne bg-gradient-to-br from-obsidian via-charcoal to-burgundy/30 p-8 sm:p-12 flex flex-col justify-between transition-all duration-300">
            <div class="flex items-start justify-between gap-4">
              <div class="inline-flex items-center gap-2.5 px-3.5 py-1.5 bg-obsidian border border-champagne/35 text-[10px] uppercase tracking-[0.24em] text-champagne">
                <i data-lucide="map-pin" class="w-3.5 h-3.5"></i>
                Verified Google Maps Location
              </div>
              <span class="p-3 border border-champagne/35 text-champagne group-hover:bg-champagne group-hover:text-obsidian transition-colors">
                <i data-lucide="external-link" class="w-5 h-5"></i>
              </span>
            </div>

            <div class="my-10">
              <div class="text-[11px] uppercase tracking-[0.26em] text-champagne mb-2">Classy Womaniya Makeup Studio &amp; Academy</div>
              <h3 class="font-serif text-3xl sm:text-4xl text-ivory leading-snug group-hover:text-champagne transition-colors">
                Bhagat Bricks, 27, Khali Chowk,<br />
                Mungeli Road, Bilaspur,<br />
                Chhattisgarh &ndash; 495001, India.
              </h3>
              <p class="mt-4 text-sm text-muted max-w-md">
                Tap anywhere on this card to open the exact studio pin and live turn-by-turn directions directly in Google Maps.
              </p>
            </div>

            <div class="pt-6 border-t border-champagne/20 flex flex-wrap items-center justify-between gap-4">
              <div class="flex items-center gap-3 text-xs text-ivory/90">
                <i data-lucide="star" class="w-4 h-4 text-champagne fill-champagne"></i>
                <span>4.9/5 Rating &middot; 110 Google Reviews</span>
              </div>
              <span class="inline-flex items-center gap-2.5 px-6 py-3.5 bg-champagne group-hover:bg-metallic text-obsidian text-xs uppercase tracking-[0.2em] font-semibold transition-colors">
                <i data-lucide="navigation" class="w-4 h-4"></i>
                Open Location in Google Maps
              </span>
            </div>
          </a>
        </div>
      </div>
    </div>
  </section>

  <!-- 12. FOOTER -->
  <footer class="bg-obsidian border-t border-champagne/25 pt-16 pb-10">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-10 pb-12 border-b border-champagne/15">
        <!-- Brand -->
        <div>
          <div class="font-serif text-2xl tracking-[0.2em] text-ivory font-semibold">CLASSY WOMANIYA</div>
          <div class="text-[10px] tracking-[0.28em] uppercase text-champagne mt-1">Makeup Studio &amp; Academy</div>
          <p class="mt-4 text-xs text-muted leading-relaxed">
            Luxury bridal makeup artistry and career-focused professional beauty education in Bilaspur, Chhattisgarh.
          </p>
        </div>

        <!-- Quick Navigation -->
        <div>
          <h4 class="text-[11px] uppercase tracking-[0.22em] text-champagne mb-4">Navigation</h4>
          <ul class="space-y-2.5 text-xs text-muted">
            <li><a href="#home" class="hover:text-champagne transition-colors">Home</a></li>
            <li><a href="#about" class="hover:text-champagne t
