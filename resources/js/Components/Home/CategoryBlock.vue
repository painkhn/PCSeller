<script setup lang="ts">
import BlockPreheader from '@/Components/Main/BlockPreheader/Index.vue'
import SecondaryTitle from '../Main/Text/SecondaryTitle.vue';
import Description from '../Main/Text/Description.vue';
import { Link } from '@inertiajs/vue3';
import ButtonSecondary from '../Main/Button/ButtonSecondary.vue';
import CategoryCard from '../Category/CategoryCard.vue';
import ButtonPrimary from '../Main/Button/ButtonPrimary.vue';

const categories = [
    {
        title: 'Процессоры',
        description: 'Intel и AMD для рабочих и игровых сборок'
    },
    {
        title: 'Видеокарты',
        description: 'Для игр, монтажа и графических задач'
    },
    {
        title: 'Материнские платы',
        description: 'Базы под актуальные сокеты и форм-факторы'
    },
    {
        title: 'Оперативная память',
        description: 'DDR4 и DDR5 модули под разные задачи'
    },
    {
        title: 'Накопители',
        description: 'SSD NVMe/SATA и надёжные HDD'
    },
    {
        title: 'Блоки питания',
        description: 'Стабильное питание для любой конфигурации'
    },
]

</script>

<template>
    <div class="relative w-full bg-white p-4 py-20 border-t border-gray-200 mt-8">
        <div class="w-2/3 mx-auto space-y-4">
            <BlockPreheader>Категории</BlockPreheader>
            <SecondaryTitle>
                Выребите категорию
            </SecondaryTitle>
            <div class="grid grid-cols-2 items-center">
                <Description class="justify-self-start">
                    Основные комплектующие для сборки и апгрейда. В каталоге — новые позиции и проверенные б/у варианты.
                </Description>
                <Link href="/" class="justify-self-end">
                    <ButtonSecondary>
                        Все категории
                    </ButtonSecondary>
                </Link>
            </div>
            <ul class="grid grid-cols-6 gap-4">
                <li v-for="(category, index) in categories" :key="index">
                    <CategoryCard :title="category.title" :description="category.description">
                        <template #icon>
                            <svg v-if="index === 0" viewBox="0 0 64 64" fill="none" class="w-16 text-gray-500">
                                <rect x="18" y="14" width="28" height="36" rx="3" stroke="currentColor"
                                    stroke-width="2"></rect>
                                <rect x="25" y="24" width="14" height="16" rx="2" fill="currentColor" fill-opacity=".08"
                                    stroke="currentColor" stroke-width="1.6"></rect>
                                <path
                                    d="M24 14v-4M32 14v-4M40 14v-4M24 54v-4M32 54v-4M40 54v-4M18 22h-4M18 32h-4M18 42h-4M50 22h-4M50 32h-4M50 42h-4"
                                    stroke="currentColor" stroke-width="1.8" stroke-linecap="round"></path>
                            </svg>
                            <svg v-if="index === 1" viewBox="0 0 64 64" fill="none" class="w-16 text-gray-500">
                                <rect x="10" y="20" width="44" height="22" rx="4" stroke="currentColor"
                                    stroke-width="2"></rect>
                                <circle cx="38" cy="31" r="6.5" stroke="currentColor" stroke-width="1.8"></circle>
                                <circle cx="38" cy="31" r="2.5" fill="currentColor" fill-opacity=".18"></circle>
                                <path d="M16 26h10M16 36h6M48 25v12" stroke="currentColor" stroke-width="1.8"
                                    stroke-linecap="round"></path>
                            </svg>
                            <svg v-if="index === 2" viewBox="0 0 64 64" fill="none" class="w-16 text-gray-500">
                                <rect x="16" y="10" width="32" height="44" rx="4" stroke="currentColor"
                                    stroke-width="2"></rect>
                                <rect x="24" y="18" width="10" height="10" rx="2" stroke="currentColor"
                                    stroke-width="1.6"></rect>
                                <path d="M38 20h4v10h-4M22 36h8v6h-8zM36 40h6M36 44h6" stroke="currentColor"
                                    stroke-width="1.6" stroke-linecap="round"></path>
                            </svg>
                            <svg v-if="index === 3" viewBox="0 0 64 64" fill="none" class="w-16 text-gray-500">
                                <rect x="10" y="22" width="44" height="18" rx="3" stroke="currentColor"
                                    stroke-width="2"></rect>
                                <path d="M18 27h6v8h-6zM28 27h6v8h-6zM38 27h8v8h-8zM16 44h4M24 44h4M32 44h4M40 44h4"
                                    stroke="currentColor" stroke-width="1.6" stroke-linecap="round"></path>
                            </svg>
                            <svg v-if="index === 4" viewBox="0 0 64 64" fill="none" class="w-16 text-gray-500">
                                <rect x="14" y="24" width="36" height="16" rx="3" stroke="currentColor"
                                    stroke-width="2"></rect>
                                <path d="M20 30h10M20 34h6" stroke="currentColor" stroke-width="1.6"
                                    stroke-linecap="round"></path>
                                <circle cx="42" cy="32" r="3" stroke="currentColor" stroke-width="1.6"></circle>
                                <path d="M50 28h4v8h-4" stroke="currentColor" stroke-width="1.6"></path>
                            </svg>
                            <svg v-if="index === 5" viewBox="0 0 64 64" fill="none" class="w-16 text-gray-500">
                                <rect x="14" y="16" width="36" height="32" rx="4" stroke="currentColor"
                                    stroke-width="2"></rect>
                                <path d="M22 24h8v8h-8z" stroke="currentColor" stroke-width="1.6"></path>
                                <path d="M38 26h4M38 32h4M38 38h4M24 40h4" stroke="currentColor" stroke-width="1.6"
                                    stroke-linecap="round"></path>
                            </svg>
                        </template>
                    </CategoryCard>
                </li>
            </ul>
            <ButtonPrimary class="!mt-8">Перейти в каталог</ButtonPrimary>
        </div>
    </div>
</template>