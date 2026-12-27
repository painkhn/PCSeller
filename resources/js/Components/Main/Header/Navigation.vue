<script setup lang="ts">
import { Link } from '@inertiajs/vue3';


</script>

<template>
    <nav>
        <ul class="flex items-center gap-4 text-sm">
            <li>
                <Link href="/" class="font-semibold opacity-80 transition-all hover:opacity-100">Главная</Link>
            </li>
            <li>
                <Link href="/" class="font-semibold opacity-80 transition-all hover:opacity-100">Каталог</Link>
            </li>
            <li>
                <Link href="/" class="font-semibold opacity-80 transition-all hover:opacity-100">Скупка Б/У</Link>
            </li>
            <li>
                <Link href="/" class="font-semibold opacity-80 transition-all hover:opacity-100">Доставка</Link>
            </li>
            <li>
                <Link href="/" class="font-semibold opacity-80 transition-all hover:opacity-100">О нас</Link>
            </li>
            <li>
                <Link href="/" class="font-semibold opacity-80 transition-all hover:opacity-100">Контакты</Link>
            </li>
        </ul>
    </nav>
</template>