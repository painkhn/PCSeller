<script setup lang="ts">
import CategoryBlock from '@/Components/Home/CategoryBlock.vue';
import HeadBlock from '@/Components/Home/HeadBlock.vue';
import WhyBlock from '@/Components/Home/WhyBlock.vue';
import MainLayout from '@/Layouts/MainLayout.vue';
import { Head } from '@inertiajs/vue3';


</script>

<template>
    <Head title="Главная страница" />

    <MainLayout>
        <div class="w-2/3 mx-auto">
            <HeadBlock />
            <WhyBlock />
        </div>
        <CategoryBlock />
    </MainLayout>
</template>