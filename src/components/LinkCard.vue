<template>
    <a href="#" 
    targets="_blank" 
    rel="noopener noreferrer" 
    class="group relative flex w-full items-center gap-4 rounded-xl border-purple-700 bg-gray-900 p-4 shadow-blue-900/50 hover:scale-[1.02] hover:border-purple-600 hover:shadow-xl transition-all duration-300 hover:shadow-pink-500/20">
    
    <!--Icon container-->
    <div class="flex h-12 w-12 shrink-0 items-center justify-center rounded-lg bg-blue-700 text-purple-400 transition-all duration-300 group-hover;scale-110 group-hover:bg-cyan-600 group-hover:text-purple-200 group-hover:shadow-xl group-hover:shadow-pink-500/20">
        <svg 
        viewBox="0 0 24 24"
        fill="none"
        stroke="currentColor"
        class="h-6 w-6 transition-transform duration-300 group-hover:rotate-6"
        >
        <path 
        stroke-linecap="round"
        stroke-linejoin="round"
        stroke-width="2"
            d="M6 12v9a1 1 0 0 1-2 0V4c0-1.1.9-2 2-2h6c1.1 0 1.999.9 1.999 2H18a2 2 0 0 1 2 2v6a2 2 0 0 1-2 2h-5a2 2 0 0 1-1.997-2zm0-8v6h7v2h5.002V6H12V4z"
        />
        </svg>
    </div>

    <!--Text Content-->
    <div class="min-w-0 flex-1">
        <h3 class="truncate font-display font-semibold text-purple-200">
            Link Title</h3>
        <p class="truncate text-sm text-blue-400">
            lorm ipsum dolor sit amet consectetur asipisicing elit.</p>
    </div>

    <!--Hover Glow Effect-->
        <div class="absolute inset-0 rounded-xl bg-linear-to-r from-pink-500/0 via-pink-500/10 to-pink-500/0 opacity-0 group-hover:opacity-100"></div>
    </a>
</template>