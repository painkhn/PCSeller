<script setup lang="ts">
import { Link } from '@inertiajs/vue3';

const props = defineProps<{
    title: string
    description: string
}>()
</script>

<script setup lang="ts">

</script>

<template>
    <Link href="/" class="w-full p-4 bg-gray-50 rounded-xl border border-gray-200 h-[300px] flex flex-col justify-between group transition-all hover:bg-white hover:shadow-md hover:shadow-black/10 hover:-translate-y-0.5">
        <div class="space-y-4">
            <div class="w-full h-24 rounded-lg bg-gray-100 flex items-center justify-center">
                <slot name="icon" />
            </div>
            <h3 class="text-gray-800 font-semibold text-lg">
                {{ title }}
            </h3>
        </div>
        <div class="space-y-4">
            <p class="text-gray-600 text-sm">
                {{ description }}
            </p>
            <div>
                <svg viewBox="0 0 24 24" fill="none" class="w-6 p-1 rounded-lg text-gray-500 transition-transform duration-200 group-hover:translate-x-1 group-hover:bg-green-100">
                    <path d="M7 12h10m-4-4 4 4-4 4" stroke="currentColor" stroke-width="1.7" stroke-linecap="round"
                        stroke-linejoin="round"></path>
                </svg>
            </div>
        </div>
    </Link>
</template>