<script setup lang="ts">
import { Link } from '@inertiajs/vue3';

</script>

<template>
    <div class="justify-self-end flex items-center gap-4">
        <p class="text-sm text-black/80 font-semibold">+7 (999) 255 - 78 - 02</p>
        <div v-if="$page.props.auth.user">
            asd
        </div>
        <div v-else>
            <Link href="/" class="text-sm font-semibold px-4 py-2 bg-white border border-black/20 rounded-md text-black/80 transition-all hover:bg-gray-50">
                Вход / Регистрация
            </Link>
        </div>
    </div>
</template>