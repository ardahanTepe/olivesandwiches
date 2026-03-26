# olivesandwiches
olives andwiches
[code.html](https://github.com/user-attachments/files/26273556/code.html)
<!DOCTYPE html>

<html class="light" lang="en"><head>
<meta charset="utf-8"/>
<meta content="width=device-width, initial-scale=1.0" name="viewport"/>
<link href="https://fonts.googleapis.com/css2?family=Oswald:wght@400;600;700&amp;family=Inter:wght@400;500;600;700;800&amp;display=swap" rel="stylesheet"/>
<link href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:wght,FILL@100..700,0..1&amp;display=swap" rel="stylesheet"/>
<script src="https://cdn.tailwindcss.com?plugins=forms,container-queries"></script>
<script id="tailwind-config">
      tailwind.config = {
        darkMode: "class",
        theme: {
          extend: {
            colors: {
              "primary": "#CCFF00", // Electric Lime
              "on-primary": "#000000",
              "background": "#F5F5F5", // Energetic Light Grey/Off-white
              "surface": "#FFFFFF",
              "surface-container": "#EAEAEA",
              "on-surface": "#121212",
              "on-surface-variant": "#444444",
              "secondary": "#E0E0E0",
              "outline": "#D1D1D1"
            },
            fontFamily: {
              "headline": ["Oswald", "sans-serif"],
              "body": ["Inter", "sans-serif"],
              "label": ["Inter", "sans-serif"]
            },
            borderRadius: {"DEFAULT": "0.125rem", "lg": "0.25rem", "xl": "0.5rem", "full": "9999px"},
          },
        },
      }
    </script>
<style>
      .material-symbols-outlined {
        font-variation-settings: 'FILL' 0, 'wght' 400, 'GRAD' 0, 'opsz' 24;
      }
      body {
        background-color: #F5F5F5;
        color: #121212;
      }
      .slant-bg {
        clip-path: polygon(0 0, 100% 0, 100% 90%, 0 100%);
      }
      .text-outline {
        -webkit-text-stroke: 1px #CCFF00;
        color: transparent;
      }
    </style>
</head>
<body class="font-body selection:bg-primary selection:text-black">
<!-- TopAppBar Shell -->
<header class="fixed top-0 w-full z-50 bg-[#F5F5F5]/90 backdrop-blur-md border-b border-black/5">
<div class="flex justify-between items-center px-6 py-4 max-w-7xl mx-auto">
<div class="font-headline uppercase text-black text-2xl font-bold tracking-tighter italic">Olive <span class="text-primary">Performance</span></div>
<nav class="hidden md:flex items-center gap-x-8">
<a class="font-label uppercase font-bold tracking-widest text-black text-sm hover:text-primary transition-colors" href="#">Fuel Menu</a>
<a class="font-label uppercase font-bold tracking-widest text-black/60 hover:text-black transition-colors text-sm" href="#">The Mission</a>
<a class="font-label uppercase font-bold tracking-widest text-black/60 hover:text-black transition-colors text-sm" href="#">HQ Locations</a>
</nav>
<div class="flex items-center gap-4">
<button class="text-black hover:text-primary transition-colors">
<span class="material-symbols-outlined" data-icon="shopping_cart">shopping_cart</span>
</button>
<div class="w-10 h-10 rounded-full border-2 border-primary overflow-hidden">
<img alt="Athlete profile" class="w-full h-full object-cover" data-alt="Close up portrait of a fit athlete in minimalist workout gear" src="https://lh3.googleusercontent.com/aida-public/AB6AXuDdT6AyIEjxIutOdSLRds11a121Ml7f1HlJXxj7VF4dN3ijPclFOWSDxmMI2pqgdlXIa9zaDjSkSIDo57v6JTz0LEnrfdG-zsE9bMkD8aZXB_rfcJPpPGbmj9YQJGXZrJXJeyU8XuQzpvCeyKIGjzXVeZ4cmY-5YcBSDAfynAVFIWxUDy3kMpQQEsu0QGRB1sRgQGN7ZnZRHfChxbVz34OVI4NTf3zMd1rccMPjYLUocLoO7FtD1bvmOwEO2E6u-ybarLvxPfQAuaAs"/>
</div>
</div>
</div>
</header>
<main class="pt-16">
<!-- Hero Section -->
<section class="relative min-h-[90vh] flex items-center overflow-hidden bg-black">
<div class="absolute inset-0 z-0">
<img class="w-full h-full object-cover opacity-60" data-alt="Dynamic shot of a runner grabbing a gourmet sandwich from a tech-wear inspired bag" src="https://lh3.googleusercontent.com/aida-public/AB6AXuCcTByHoQXQkBhogNUhqSFQGKTH6QmCnIaqeFBqf0XXCZ4LnFpEwMpKYPpt_66q62xZPrJgjVUhXJzn4l20joxmo2gmFw6ozjEZ36aoBI0-fHFBzz7Q-I3p3ekXBmS9tLTrEC_xlojcmwDHCFBVgG4afBb5vaCPZfg5gV0gl1qbAqfB_FYWG7uQerQ4bbWgC9rL_fzovK3E-XtUZ39xijWyXqAcCcR6rYnsHD6UFuRkJpPd6kmPuJW-fMp_Sjq3Gu_b2kdaOGe0UaFa"/>
<div class="absolute inset-0 bg-gradient-to-r from-black via-black/40 to-transparent"></div>
</div>
<div class="relative z-10 px-6 max-w-7xl mx-auto w-full">
<div class="max-w-3xl">
<span class="inline-block px-3 py-1 bg-primary text-black font-bold text-xs tracking-tighter uppercase mb-6 italic">Optimized Nutrition</span>
<h1 class="font-headline text-6xl md:text-8xl font-bold leading-[0.9] uppercase mb-8 tracking-tighter text-white">
                    Fuel Your <br/><span class="text-primary italic">Performance.</span><br/> Artisan Quality.
                </h1>
<p class="text-white/80 text-lg md:text-xl max-w-lg mb-10 font-medium">
                    Engineered for athletes in Nişantaşı. Slow-fermented carbs, elite proteins, and zero compromise on flavor.
                </p>
<div class="flex flex-wrap gap-4">
<button class="bg-primary text-black px-10 py-5 font-bold uppercase tracking-tighter text-xl hover:skew-x-[-12deg] transition-transform flex items-center gap-2 group">
                        Order Now <span class="material-symbols-outlined font-bold group-hover:translate-x-1 transition-transform" data-icon="bolt">bolt</span>
</button>
<button class="border-2 border-white text-white px-10 py-5 font-bold uppercase tracking-tighter text-xl hover:bg-white hover:text-black transition-all">
                        View Macros
                    </button>
</div>
</div>
</div>
<!-- Animated Scroll Indicator -->
<div class="absolute bottom-10 left-1/2 -translate-x-1/2 flex flex-col items-center gap-2 opacity-50">
<span class="font-headline text-xs uppercase tracking-widest text-white">Scroll to explore</span>
<div class="w-px h-12 bg-primary"></div>
</div>
</section>
<!-- Handcrafted Menu Grid -->
<section class="bg-background py-24 px-6 relative overflow-hidden">
<div class="absolute top-0 right-0 font-headline text-[15vw] leading-none opacity-10 select-none pointer-events-none uppercase italic font-bold text-outline">Performance</div>
<div class="max-w-7xl mx-auto relative z-10">
<div class="flex flex-col md:flex-row justify-between items-end mb-16 gap-6">
<div class="max-w-xl">
<h2 class="font-headline text-5xl md:text-6xl font-bold uppercase tracking-tighter mb-4 text-black">Elite <span class="text-primary bg-black px-2">Macro</span> Menu</h2>
<p class="text-on-surface-variant text-lg font-medium">Every meal is a calculated recovery tool, designed for maximum bioavailability.</p>
</div>
<a class="bg-black text-primary px-6 py-3 font-bold uppercase text-sm flex items-center gap-2 hover:gap-4 transition-all" href="#">
                    Full Nutritional Guide
                    <span class="material-symbols-outlined" data-icon="arrow_forward">arrow_forward</span>
</a>
</div>
<div class="grid grid-cols-1 md:grid-cols-3 gap-8">
<!-- Menu Item 1 -->
<div class="bg-white border border-black/5 hover:border-primary transition-colors group shadow-sm">
<div class="relative aspect-[4/3] overflow-hidden">
<img class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-700" data-alt="High fiber vegetable baguette with avocado and pesto" src="https://lh3.googleusercontent.com/aida-public/AB6AXuBWnvDFFhE_ctRgWRCvNTh-58Or13ccjkpgGRzn2Z8gZVbNLDTZ7wiGmqgCHGH5_OqOVqzuUz-os8tie9UrMrBBSbLEV8_fZnhADZVgPAc-FnQY3gqLPHk129OfVL-ygXc0qhBEmKX8F_O5S8XscYZNI3E62fr4R6kwuuJ8SkWKTbbs1q_1RDv9LxEXc1xVOyeU1t1ZqCtzXgP4lkFxwSB_rccszU35JInV5zU_AQot78vX80nD11gAysadJJ4rVMuHYXAE-8AfcLhN"/>
<div class="absolute top-4 left-4 flex flex-col gap-1">
<span class="bg-primary text-black px-2 py-1 text-[10px] font-black uppercase tracking-tighter">12g Fiber</span>
<span class="bg-black text-white px-2 py-1 text-[10px] font-black uppercase tracking-tighter">Low Carb</span>
</div>
</div>
<div class="p-6">
<div class="flex justify-between items-start mb-4">
<h3 class="font-headline text-2xl font-bold uppercase tracking-tighter text-black">The Green Recovery</h3>
<span class="text-black font-bold">₺340</span>
</div>
<p class="text-on-surface-variant text-sm mb-6 leading-relaxed">Buffalo mozzarella, heirloom tomatoes, house-made basil pesto. High-fiber sourdough for sustained energy.</p>
<div class="flex items-center justify-between">
<span class="text-[10px] uppercase font-bold tracking-widest text-black/40">420 KCAL</span>
<button class="bg-black text-white px-4 py-2 text-xs font-black uppercase tracking-widest hover:bg-primary hover:text-black transition-colors">Add to Fuel</button>
</div>
</div>
</div>
<!-- Menu Item 2 -->
<div class="bg-white border border-black/5 hover:border-primary transition-colors group shadow-sm">
<div class="relative aspect-[4/3] overflow-hidden">
<img class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-700" data-alt="Omega-3 rich smoked salmon bagel" src="https://lh3.googleusercontent.com/aida-public/AB6AXuBBIEiYk_gEuGyBOJuC9V8XkidSMAuUua4vHQYRd5A3F8X56sESSg9LRkQdeIiGzU09owF9XsMNqvd9f1mp171nQ6FzD0i9nazlZLMPGbPWFFVItrjrWwdaTLyT_0dRR3OgmGqnT2ZiT3muDLf5nhjXdU2b6OjM93huGacJ-SywUIELniTfH__3IQmmYNn3i1a1dkx-4ftQmJw-JtWHibsV31bvwwhxMJhtMyw5rJroc_bt3bbQ2nsvQQ1HmDIejXgfXq_zjENveUaN"/>
<div class="absolute top-4 left-4 flex flex-col gap-1">
<span class="bg-primary text-black px-2 py-1 text-[10px] font-black uppercase tracking-tighter">28g Protein</span>
<span class="bg-black text-white px-2 py-1 text-[10px] font-black uppercase tracking-tighter">Omega-3+</span>
</div>
</div>
<div class="p-6">
<div class="flex justify-between items-start mb-4">
<h3 class="font-headline text-2xl font-bold uppercase tracking-tighter text-black">The Omega Fuel</h3>
<span class="text-black font-bold">₺420</span>
</div>
<p class="text-on-surface-variant text-sm mb-6 leading-relaxed">Atlantic smoked salmon, caper cream cheese, and pickled shallots. Anti-inflammatory power in every bite.</p>
<div class="flex items-center justify-between">
<span class="text-[10px] uppercase font-bold tracking-widest text-black/40">510 KCAL</span>
<button class="bg-black text-white px-4 py-2 text-xs font-black uppercase tracking-widest hover:bg-primary hover:text-black transition-colors">Add to Fuel</button>
</div>
</div>
</div>
<!-- Menu Item 3 -->
<div class="bg-white border border-black/5 hover:border-primary transition-colors group shadow-sm">
<div class="relative aspect-[4/3] overflow-hidden">
<img class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-700" data-alt="High protein roast beef sandwich" src="https://lh3.googleusercontent.com/aida-public/AB6AXuDTAMUYCH0RbFXV1zhbQgQIHBXLNeFAvJ8xmQURnVZi7pha31PCw9-904SByfComD4lk-RWrhzuea_6cpO_5OADQsPRrCx0yOUD9s5BfaxCAbOsrPeUfwaHeacFe-bUsDUxgKR7gAuaZtds0ttkwGbiw1a9PErGMDmqOeLHfVs1UhTrq_925wK0sdOXqMpW4qzu-81gQWKkavkCJyabGW1GApsOQdKPso1-nsGocFnBw416xMTT_Q0POUY_C2cN5ZJsKiW7v3FQGw5r"/>
<div class="absolute top-4 left-4 flex flex-col gap-1">
<span class="bg-primary text-black px-2 py-1 text-[10px] font-black uppercase tracking-tighter">45g Protein</span>
<span class="bg-black text-white px-2 py-1 text-[10px] font-black uppercase tracking-tighter">Mass Builder</span>
</div>
</div>
<div class="p-6">
<div class="flex justify-between items-start mb-4">
<h3 class="font-headline text-2xl font-bold uppercase tracking-tighter text-black">The Muscle Builder</h3>
<span class="text-black font-bold">₺380</span>
</div>
<p class="text-on-surface-variant text-sm mb-6 leading-relaxed">24-hour slow-roasted lean beef, horseradish aioli, caramelized onions. Peak protein for muscle synthesis.</p>
<div class="flex items-center justify-between">
<span class="text-[10px] uppercase font-bold tracking-widest text-black/40">620 KCAL</span>
<button class="bg-black text-white px-4 py-2 text-xs font-black uppercase tracking-widest hover:bg-primary hover:text-black transition-colors">Add to Fuel</button>
</div>
</div>
</div>
</div>
</div>
</section>
<!-- Post-Workout & Performance Greens (Bento) -->
<section class="py-24 px-6 max-w-7xl mx-auto">
<div class="grid grid-cols-1 md:grid-cols-12 gap-6">
<!-- Post-Workout Fuel Card -->
<div class="md:col-span-8 relative min-h-[450px] group overflow-hidden bg-black">
<img class="absolute inset-0 w-full h-full object-cover opacity-60 grayscale hover:grayscale-0 transition-all duration-1000" data-alt="Athletic food prep with high protein ingredients" src="https://lh3.googleusercontent.com/aida-public/AB6AXuBMk6T0RdBAVhWEqwJDIW6ZhoZdzMctXi--zQUYLtMU6tSo4_ncq8GOoRQLN7NB8csU4SXjxu1YYJ3us30ZiYRl4rdKNm8xLatizAgkyIONlvwwTFhlAQYMCC0EDvKj-I6vHxU3abQKy6C7n_Dvv7tjSiUWAbJRdYa8a3yHMvMjMkpUKShXPYrFQN1tu7KmEMUYWYLcn1hTbYyBqLUHP5cJdsTfQocs0tFgugFuf_b8T6agiIOtbCBHBCVoGWYAW_86G678rJDUIKEw"/>
<div class="absolute inset-0 bg-gradient-to-r from-black via-black/40 to-transparent"></div>
<div class="relative h-full flex flex-col justify-center p-12 max-w-lg">
<span class="font-label text-xs tracking-[0.3em] uppercase mb-4 text-primary font-bold">Peak Performance</span>
<h2 class="font-headline text-5xl md:text-6xl font-black uppercase tracking-tighter mb-6 leading-none text-white">Post-Workout <br/><span class="text-primary">Fuel</span></h2>
<p class="text-lg mb-8 text-white/80 leading-relaxed font-medium">Cleanest ingredients, macro-friendly recipes. Scientifically balanced to replenish glycogen and repair muscle tissue fast.</p>
<div class="flex">
<button class="bg-primary text-black px-8 py-4 font-black uppercase tracking-tighter flex items-center gap-2 hover:skew-x-[-10deg] transition-transform">
                            Reserve Nutrition Slot <span class="material-symbols-outlined text-sm" data-icon="timer">timer</span>
</button>
</div>
</div>
</div>
<!-- High-Performance Greens Card -->
<div class="md:col-span-4 bg-white p-10 flex flex-col justify-between relative overflow-hidden group border border-black/5 shadow-sm">
<div class="absolute -top-10 -right-10 w-40 h-40 bg-primary/20 rounded-full blur-3xl"></div>
<div>
<div class="w-14 h-14 bg-black flex items-center justify-center mb-8 rotate-3">
<span class="material-symbols-outlined text-primary text-3xl font-bold" data-icon="fitness_center">fitness_center</span>
</div>
<h2 class="font-headline text-4xl font-bold uppercase tracking-tighter mb-4 text-black">High-Performance <span class="text-primary bg-black px-1">Greens</span></h2>
<p class="text-on-surface-variant font-medium mb-8">Micronutrient-dense recovery salads. Harvested daily for maximum enzyme activity.</p>
</div>
<div class="relative mt-auto">
<div class="overflow-hidden mb-6">
<img class="w-full aspect-square object-cover grayscale hover:grayscale-0 transition-all duration-700" data-alt="Vibrant power salad for recovery" src="https://lh3.googleusercontent.com/aida-public/AB6AXuBuy0m9tc_UlG2H7rC4XMuegZicpb4KHpWLHIzsfhNeSOlrntZh-zI54Saye7vvTJMn27iGwZEU785enb_S9VBu9u6UMdNnjySP2N7xA1_gYr_cx3lZhHUdcn10jd2ypJcD1dpGR5cONgteS7d8e_zbxdTMDQmX1lbK_Wa37lDD0ntC8byEYyS9H-VTGnXgkyqPqsJQ6_rNnOpFoBSe6slFD28Vf3PNVv7AfUn1xuo93t9lltjysqklLNeHS_hGX32logfQPYrZvBSk"/>
</div>
<button class="w-full py-4 text-black font-bold border-2 border-black uppercase tracking-widest text-xs hover:bg-black hover:text-primary transition-colors">Boost Micronutrients</button>
</div>
</div>
<!-- The Athlete's Kitchen Card -->
<div class="md:col-span-12 bg-white flex flex-col md:flex-row items-stretch overflow-hidden border border-black/5">
<div class="md:w-1/2 p-12 md:p-24 bg-black flex flex-col justify-center">
<h2 class="font-headline text-5xl font-black text-white mb-8 uppercase tracking-tighter italic">The Athlete's Kitchen <br/><span class="text-primary">Since 1984</span></h2>
<p class="text-white/70 text-xl leading-relaxed mb-8 font-medium border-l-4 border-primary pl-8 italic">
                        "Consistent quality for high-performance lifestyles. We started in Nişantaşı to prove that gourmet artisan food is the ultimate fuel for the elite human engine."
                    </p>
<p class="text-primary font-black text-sm uppercase tracking-[0.3em]">— OLIVE PERFORMANCE TEAM</p>
</div>
<div class="md:w-1/2 min-h-[400px]">
<img class="w-full h-full object-cover grayscale" data-alt="High tech minimal athletic deli interior" src="https://lh3.googleusercontent.com/aida-public/AB6AXuCcR30JpKKSD0OjzKIQUQ6VZZMDKUuVmnGfM_VIVKRzkBUHBlzz0IgVYoF8ZzhtBt-zkDPKPq0iJ0gwjJeK-xKKo3lTT-6zg0S6UanwYmVDD5yprHLnuBH9EvbCPq73g_hsKegYKn9Y94M1HDPF-OcfmqmoqNDW78iMD4gEj6scGXo8C1xvQRajpJOUiae2bOCGp1W2nV8CMDJk9mZWE2CyMDuGLlc-uix8wT8Jp50fDA21laidQMJwengbaxQpFEt95Yhl27ntDERJ"/>
</div>
</div>
</div>
</section>
</main>
<!-- Footer Shell -->
<footer class="w-full bg-white py-20 px-8 border-t border-black/10">
<div class="grid grid-cols-1 md:grid-cols-4 gap-12 max-w-7xl mx-auto">
<div class="md:col-span-2">
<div class="font-headline text-3xl italic font-black mb-6 text-black uppercase">Olive <span class="text-primary bg-black px-2">Performance</span></div>
<p class="text-on-surface-variant text-base max-w-sm mb-8 font-medium">Gourmet nutrition for the high-performance community. Precision fuel, artisan taste.</p>
<div class="flex gap-4">
<a class="w-10 h-10 border border-black/20 flex items-center justify-center hover:bg-black hover:text-primary transition-all text-black font-bold" href="#">IG</a>
<a class="w-10 h-10 border border-black/20 flex items-center justify-center hover:bg-black hover:text-primary transition-all text-black font-bold" href="#">ST</a>
<a class="w-10 h-10 border border-black/20 flex items-center justify-center hover:bg-black hover:text-primary transition-all text-black font-bold" href="#">YT</a>
</div>
</div>
<div>
<h4 class="font-headline uppercase text-black font-bold mb-6 tracking-widest text-sm">Fuel Intel</h4>
<div class="flex flex-col gap-3">
<a class="text-black/60 hover:text-black transition-all text-sm font-bold uppercase tracking-tighter" href="#">Nutritional Matrix</a>
<a class="text-black/60 hover:text-black transition-all text-sm font-bold uppercase tracking-tighter" href="#">Macro Calculator</a>
<a class="text-black/60 hover:text-black transition-all text-sm font-bold uppercase tracking-tighter" href="#">The Science</a>
<a class="text-black/60 hover:text-black transition-all text-sm font-bold uppercase tracking-tighter" href="#">Join the Team</a>
</div>
</div>
<div>
<h4 class="font-headline uppercase text-black font-bold mb-6 tracking-widest text-sm">HQ Location</h4>
<p class="text-black/60 text-sm font-bold tracking-tighter leading-relaxed">
                Abdi İpekçi Cd., No:42<br/>Nişantaşı, Istanbul
            </p>
<p class="mt-12 text-[10px] text-black/40 font-bold uppercase tracking-[0.4em]">© 2024 OLIVE PERFORMANCE GOURMET.</p>
</div>
</div>
</footer>
<!-- BottomNavBar Shell (Mobile Only) -->
<nav class="md:hidden fixed bottom-0 left-0 w-full flex justify-around items-center px-4 pb-6 pt-3 bg-white/95 backdrop-blur-xl border-t border-black/10 z-50">
<a class="flex flex-col items-center justify-center text-black/40" href="#">
<span class="material-symbols-outlined" data-icon="home">home</span>
<span class="font-label text-[10px] uppercase font-black tracking-tighter mt-1">Base</span>
</a>
<a class="flex flex-col items-center justify-center bg-black text-primary rounded-none px-6 py-2 rotate-[-2deg]" href="#">
<span class="material-symbols-outlined font-black" data-icon="restaurant_menu">restaurant_menu</span>
<span class="font-label text-[10px] uppercase font-black tracking-tighter mt-1">Fuel</span>
</a>
<a class="flex flex-col items-center justify-center text-black/40" href="#">
<span class="material-symbols-outlined" data-icon="query_stats">query_stats</span>
<span class="font-label text-[10px] uppercase font-black tracking-tighter mt-1">Stats</span>
</a>
<a class="flex flex-col items-center justify-center text-black/40" href="#">
<span class="material-symbols-outlined" data-icon="shopping_cart">shopping_cart</span>
<span class="font-label text-[10px] uppercase font-black tracking-tighter mt-1">Cargo</span>
</a>
</nav>
<!-- Contextual FAB -->
<button class="fixed bottom-24 right-6 md:bottom-12 md:right-12 bg-black text-primary w-16 h-16 flex items-center justify-center hover:scale-110 hover:rotate-12 transition-all z-40 shadow-[0_10px_30px_rgba(0,0,0,0.2)]">
<span class="material-symbols-outlined text-3xl font-black" data-icon="bolt">bolt</span>
</button>
</body></html>
