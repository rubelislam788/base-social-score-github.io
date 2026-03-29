<!DOCTYPE html>

<html class="dark" lang="en"><head>
<meta charset="utf-8"/>
<meta content="width=device-width, initial-scale=1.0" name="viewport"/>
<title>Base Social Score | Comparison Tool</title>
<script src="https://cdn.tailwindcss.com?plugins=forms,container-queries"></script>
<link href="https://fonts.googleapis.com/css2?family=Manrope:wght@400;700;800&amp;family=Inter:wght@400;500;600&amp;family=Space+Grotesk:wght@400;500;700&amp;display=swap" rel="stylesheet"/>
<link href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:wght,FILL@100..700,0..1&amp;display=swap" rel="stylesheet"/>
<script id="tailwind-config">
        tailwind.config = {
            darkMode: "class",
            theme: {
                extend: {
                    colors: {
                        "tertiary-fixed-dim": "#d2bbff",
                        "surface-container-lowest": "#060e20",
                        "error-container": "#93000a",
                        "secondary-fixed-dim": "#bcc7de",
                        "on-primary-container": "#6177ff",
                        "on-error": "#690005",
                        "surface-dim": "#0b1326",
                        "surface-bright": "#31394d",
                        "on-secondary-container": "#aeb9d0",
                        "primary-fixed": "#dee0ff",
                        "primary-container": "#000f5e",
                        "error": "#ffb4ab",
                        "surface-container": "#171f33",
                        "on-primary-fixed-variant": "#002ccd",
                        "surface-variant": "#2d3449",
                        "on-background": "#dae2fd",
                        "on-tertiary": "#3f008e",
                        "inverse-primary": "#2848ee",
                        "on-tertiary-fixed-variant": "#5a00c6",
                        "on-secondary-fixed": "#111c2d",
                        "tertiary-container": "#25005a",
                        "primary-fixed-dim": "#bbc3ff",
                        "inverse-surface": "#dae2fd",
                        "tertiary": "#d2bbff",
                        "surface-tint": "#bbc3ff",
                        "primary": "#bbc3ff",
                        "secondary-container": "#3e495d",
                        "on-surface-variant": "#c8c5cc",
                        "on-secondary-fixed-variant": "#3c475a",
                        "surface-container-high": "#222a3d",
                        "surface-container-highest": "#2d3449",
                        "outline-variant": "#47464c",
                        "on-primary": "#001d93",
                        "on-tertiary-container": "#9964ff",
                        "background": "#0b1326",
                        "outline": "#919096",
                        "on-surface": "#dae2fd",
                        "surface-container-low": "#131e2e",
                        "tertiary-fixed": "#eaddff",
                        "on-secondary": "#263143",
                        "on-error-container": "#ffdad6",
                        "on-tertiary-fixed": "#25005a",
                        "secondary-fixed": "#d8e3fb",
                        "secondary": "#bcc7de",
                        "surface": "#0b1326",
                        "on-primary-fixed": "#000f5d",
                        "inverse-on-surface": "#283044"
                    },
                    fontFamily: {
                        "headline": ["Manrope"],
                        "body": ["Inter"],
                        "label": ["Space Grotesk"]
                    },
                    borderRadius: {"DEFAULT": "0.25rem", "lg": "0.5rem", "xl": "0.75rem", "full": "9999px"},
                    keyframes: {
                        slideInUp: {
                            '0%': { transform: 'translateY(20px)', opacity: '0' },
                            '100%': { transform: 'translateY(0)', opacity: '1' },
                        },
                        slideInLeft: {
                            '0%': { transform: 'translateX(-20px)', opacity: '0' },
                            '100%': { transform: 'translateX(0)', opacity: '1' },
                        },
                        slideInRight: {
                            '0%': { transform: 'translateX(20px)', opacity: '0' },
                            '100%': { transform: 'translateX(0)', opacity: '1' },
                        },
                        pulseVenn: {
                            '0%, 100%': { opacity: '0.4', transform: 'scale(1)' },
                            '50%': { opacity: '0.6', transform: 'scale(1.02)' },
                        }
                    },
                    animation: {
                        'slide-up': 'slideInUp 0.6s ease-out forwards',
                        'slide-left': 'slideInLeft 0.6s ease-out forwards',
                        'slide-right': 'slideInRight 0.6s ease-out forwards',
                        'venn-pulse': 'pulseVenn 4s ease-in-out infinite',
                    }
                },
            },
        }
    </script>
<style>
        .material-symbols-outlined {
            font-variation-settings: 'FILL' 0, 'wght' 400, 'GRAD' 0, 'opsz' 24;
        }
        body {
            background-color: #0b1326;
            color: #dae2fd;
        }
        .reveal-delay-1 { animation-delay: 0.1s; opacity: 0; }
        .reveal-delay-2 { animation-delay: 0.2s; opacity: 0; }
        .reveal-delay-3 { animation-delay: 0.3s; opacity: 0; }
        .reveal-delay-4 { animation-delay: 0.4s; opacity: 0; }
    </style>
<style>
        body {
            min-height: max(884px, 100dvh);
        }
    </style>
</head>
<body class="font-body selection:bg-primary/30 selection:text-primary min-h-screen pb-20 overflow-x-hidden">
<!-- TopAppBar -->
<header class="fixed top-0 w-full z-50 bg-[#171f33]/90 backdrop-blur-md flex justify-between items-center px-6 h-16 border-b border-outline-variant/10">
<div class="flex items-center gap-4">
<button class="active:scale-95 transition-transform">
<span class="material-symbols-outlined text-[#dae2fd]/60">menu</span>
</button>
<h1 class="text-lg font-bold tracking-tighter text-[#dae2fd] font-headline uppercase"><img alt="Base Social Score Logo" class="h-8 w-auto object-contain" src="https://lh3.googleusercontent.com/aida/ADBb0uhWkLOMDZ9fP73UfIbbThlls1l1Y_tmmmO6eLCs-7H__ezHkVTPVUMzrHdssSIj6fNP2s9JuZ__xxmvA_W492hkfENm7jYRb2tt1R-IUn0RRrKfsH8krAkJ6H9uERKI3pVVc_dox4tyQpXgJa2tk7cMfMwn1WWk4EBziRlvM-oiQNTYSHLm7B2xcUIJTEsgcRdn9kgjZR-qXC5OSaO82U-KL-1lYLBEKv6Be2xuLchWN9BC1qLYLjb-nd3YgsmovgQVdKLU4d5fLDw"/></h1>
</div>
<button class="font-headline text-sm tracking-widest uppercase text-[#dae2fd]/60 hover:text-white hover:bg-[#2d3449] transition-all duration-200 px-3 py-1 rounded-lg active:scale-95 border border-transparent active:border-primary/30">
            Check My Score
        </button>
</header>
<main class="pt-24 px-4 max-w-md mx-auto space-y-8">
<!-- Input Section -->
<section class="grid grid-cols-2 gap-4 animate-slide-up">
<div class="space-y-2">
<label class="font-label text-[10px] uppercase tracking-wider text-on-surface-variant">Handle A</label>
<div class="relative group">
<input class="w-full bg-transparent border-0 border-b border-outline-variant focus:border-primary focus:ring-0 text-on-surface font-body p-2 transition-all duration-300" placeholder="@alex_dev" type="text" value="@alex_dev"/>
</div>
</div>
<div class="space-y-2">
<label class="font-label text-[10px] uppercase tracking-wider text-on-surface-variant">Handle B</label>
<div class="relative group">
<input class="w-full bg-transparent border-0 border-b border-outline-variant focus:border-primary focus:ring-0 text-on-surface font-body p-2 transition-all duration-300" placeholder="@jordan_ops" type="text" value="@jordan_ops"/>
</div>
</div>
</section>
<!-- Big Score Comparison -->
<section class="grid grid-cols-2 gap-4">
<!-- Score A -->
<div class="bg-surface-container-highest p-4 rounded-lg border-l-2 border-tertiary flex flex-col items-center justify-center space-y-1 animate-slide-left reveal-delay-1 active:scale-95 transition-transform cursor-default">
<span class="font-label text-[10px] uppercase tracking-widest text-on-tertiary-container">Current Score</span>
<span class="text-5xl font-extrabold font-headline tracking-tighter text-on-background">842</span>
<div class="flex items-center text-[10px] text-primary">
<span class="material-symbols-outlined text-xs">arrow_upward</span>
<span>1.2%</span>
</div>
</div>
<!-- Score B -->
<div class="bg-surface-container-highest p-4 rounded-lg border-l-2 border-primary-fixed flex flex-col items-center justify-center space-y-1 animate-slide-right reveal-delay-1 active:scale-95 transition-transform cursor-default">
<span class="font-label text-[10px] uppercase tracking-widest text-on-primary-container">Current Score</span>
<span class="text-5xl font-extrabold font-headline tracking-tighter text-on-background">791</span>
<div class="flex items-center text-[10px] text-error">
<span class="material-symbols-outlined text-xs">arrow_downward</span>
<span>0.4%</span>
</div>
</div>
</section>
<!-- Metric Comparison List -->
<section class="bg-surface-container rounded-xl overflow-hidden animate-slide-up reveal-delay-2">
<div class="p-4 border-b border-outline-variant/15">
<h3 class="font-label text-xs uppercase tracking-widest text-on-surface-variant">Core Metrics Comparison</h3>
</div>
<div class="divide-y divide-outline-variant/10">
<!-- Followers -->
<div class="p-4 grid grid-cols-3 items-center hover:bg-surface-variant/20 transition-colors">
<span class="text-left font-body font-semibold text-tertiary">12.4k</span>
<span class="text-center font-label text-[10px] uppercase text-on-surface-variant">Followers</span>
<span class="text-right font-body font-semibold text-on-surface">8.2k</span>
</div>
<!-- Engagement -->
<div class="p-4 grid grid-cols-3 items-center hover:bg-surface-variant/20 transition-colors">
<span class="text-left font-body font-semibold text-on-surface">4.8%</span>
<span class="text-center font-label text-[10px] uppercase text-on-surface-variant">Engagement</span>
<span class="text-right font-body font-semibold text-primary">6.1%</span>
</div>
<!-- Authority -->
<div class="p-4 grid grid-cols-3 items-center hover:bg-surface-variant/20 transition-colors">
<span class="text-left font-body font-semibold text-tertiary">Tier 1</span>
<span class="text-center font-label text-[10px] uppercase text-on-surface-variant">Authority</span>
<span class="text-right font-body font-semibold text-on-surface">Tier 2</span>
</div>
<!-- Growth Rate -->
<div class="p-4 grid grid-cols-3 items-center hover:bg-surface-variant/20 transition-colors">
<span class="text-left font-body font-semibold text-on-surface">0.8%</span>
<span class="text-center font-label text-[10px] uppercase text-on-surface-variant">Growth MoM</span>
<span class="text-right font-body font-semibold text-primary">2.4%</span>
</div>
</div>
</section>
<!-- Audience Overlap (Venn) -->
<section class="bg-surface-container rounded-xl p-6 flex flex-col items-center animate-slide-up reveal-delay-3 overflow-hidden">
<h3 class="font-label text-xs uppercase tracking-widest text-on-surface-variant mb-8 w-full text-center">Audience Overlap</h3>
<div class="relative w-48 h-32 flex items-center justify-center">
<!-- Circle A -->
<div class="absolute left-0 w-28 h-28 rounded-full border border-tertiary/40 bg-tertiary/10 backdrop-blur-sm flex items-center justify-center animate-venn-pulse" style="animation-delay: -1s">
<span class="text-[10px] font-label text-tertiary-fixed-dim absolute top-4 left-4">@A</span>
</div>
<!-- Circle B -->
<div class="absolute right-0 w-28 h-28 rounded-full border border-primary/40 bg-primary/10 backdrop-blur-sm flex items-center justify-center animate-venn-pulse">
<span class="text-[10px] font-label text-primary-fixed-dim absolute top-4 right-4">@B</span>
</div>
<!-- Intersection Label -->
<div class="z-10 bg-surface-container-highest/80 backdrop-blur px-2 py-1 rounded border border-outline-variant/30 hover:scale-110 transition-transform cursor-pointer">
<span class="font-headline font-bold text-sm text-on-surface">34% Match</span>
</div>
</div>
</section>
<!-- Comparison Insight Section -->
<section class="bg-surface-container-high rounded-xl p-6 relative overflow-hidden animate-slide-up reveal-delay-4">
<div class="absolute top-0 left-0 w-1 h-full bg-gradient-to-b from-tertiary to-primary"></div>
<h3 class="font-label text-xs uppercase tracking-widest text-tertiary mb-3 flex items-center gap-2">
<span class="material-symbols-outlined text-sm">psychology</span>
                Comparison Insight
            </h3>
<p class="font-body text-sm leading-relaxed text-on-surface-variant">
                While <span class="text-on-surface font-semibold hover:text-tertiary transition-colors">@alex_dev</span> maintains a higher total score due to historical authority, <span class="text-on-surface font-semibold hover:text-primary transition-colors">@jordan_ops</span> shows significantly higher engagement momentum. The 34% audience overlap suggests high synergy for a potential collaboration in the developer-tooling niche.
            </p>
</section>
</main>
<!-- BottomNavBar -->
<nav class="fixed bottom-0 left-0 w-full flex justify-around items-center h-16 px-4 pb-safe bg-[#0b1326]/80 backdrop-blur-xl border-t border-[#47464c]/15 z-50">
<button class="flex flex-col items-center justify-center text-[#dae2fd]/40 font-label text-[10px] uppercase tracking-wider hover:text-[#dae2fd] transition-all active:scale-90 group">
<span class="material-symbols-outlined mb-1 group-hover:-translate-y-0.5 transition-transform" data-icon="dashboard">dashboard</span>
<span>Dashboard</span>
</button>
<button class="flex flex-col items-center justify-center text-primary font-bold font-label text-[10px] uppercase tracking-wider transition-all active:scale-90 group">
<span class="material-symbols-outlined mb-1 group-hover:-translate-y-0.5 transition-transform" data-icon="compare_arrows">compare_arrows</span>
<span>Compare</span>
</button>
<button class="flex flex-col items-center justify-center text-[#dae2fd]/40 font-label text-[10px] uppercase tracking-wider hover:text-[#dae2fd] transition-all active:scale-90 group">
<span class="material-symbols-outlined mb-1 group-hover:-translate-y-0.5 transition-transform" data-icon="payments">payments</span>
<span>Pricing</span>
</button>
</nav>
</body></html>