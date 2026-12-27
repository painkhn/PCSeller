<script setup lang="ts">
import { Link } from '@inertiajs/vue3';


</script>

<template>
<Link :href="route('home')" class="font-semibold text-2xl transition-all hover:opacity-70 flex items-center gap-2 justify-self-start">
    <span class="inline-block font-black font-serif text-sm p-2 bg-green-600 text-white rounded-xl">PC</span>
    PCSeller
</Link>    
</template>