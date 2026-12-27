<template>
    <div class="w-full h-auto p-4 rounded-lg bg-white border border-gray-200 space-y-4 transition-all hover:-translate-y-0.5 hover:shadow-md hover:shadow-black/10">
        <div class="w-full h-auto bg-gradient-to-t from-green-50 to-green-50/50 rounded-md border border-dashed border-gray-300 relative">
            <div class="absolute text-xs text-green-700 uppercase left-2 top-2 p-1 bg-green-100 border border-green-400 rounded-md font-semibold">
                Новый
            </div>
            <svg viewBox="0 0 120 80" fill="none" aria-hidden="true" role="img" class="w-40 mx-auto">
                <rect x="18" y="14" width="84" height="52" rx="8" fill="#F4F7FB" stroke="#AEBBCC" stroke-width="2">
                </rect>
                <rect x="34" y="28" width="52" height="24" rx="4" fill="#E7EDF5" stroke="#9AAABC" stroke-width="1.5">
                </rect>
                <circle cx="60" cy="40" r="6" fill="#DCE6F2" stroke="#8FA2B8" stroke-width="1.5"></circle>
                <path d="M30 24h6M84 24h6M30 56h6M84 56h6" stroke="#8FA2B8" stroke-width="1.5" stroke-linecap="round">
                </path>
            </svg>
        </div>
        <div class="space-y-1">
            <p class="text-gray-600 text-sm font-semibold">
                Category name
            </p>
            <h3 class="font-semibold">
                Component name
            </h3>
        </div>
        <div class="flex justify-between items-center">
            <p class="font-bold text-lg">
                32 000 ₽
            </p>
            <p class="text-green-700 text-sm">
                В наличии
            </p>
        </div>
    </div>
</template>