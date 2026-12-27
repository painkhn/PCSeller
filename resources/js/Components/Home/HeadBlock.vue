<script setup lang="ts">
import CardMini from '@/Components/Product/CardMini.vue';
import { Link } from '@inertiajs/vue3';
import BlockPreheader from '@/Components/Main/BlockPreheader/Index.vue'
import ButtonPrimary from '../Main/Button/ButtonPrimary.vue';
import ButtonSecondary from '../Main/Button/ButtonSecondary.vue';
import PrimaryTitle from '../Main/Text/PrimaryTitle.vue';
import Description from '../Main/Text/Description.vue';

</script>

<template>
    <div class="flex items-center gap-4">
        <div class="w-7/12 space-y-4 p-4 pl-0">
            <BlockPreheader>
                Склад в Санкт-Петербурге
            </BlockPreheader>
            <PrimaryTitle>
                Комплектующие для ПК — новые и проверенные б/у
            </PrimaryTitle>
            <Description>
                Подберите детали для апгрейда или сборки. Проверяем б/у комплектующие перед продажей, честно
                указываем состояние и доставляем заказы по всей России.
            </Description>
            <div class="flex items-center gap-4">
                <Link href="/" class="">
                    <ButtonPrimary>
                        Перейти в каталог
                        <svg viewBox="0 0 24 24" fill="none" aria-hidden="true" width="18px">
                            <path d="M5 12h14m-6-5 5 5-5 5" stroke="currentColor" stroke-width="1.8"
                                stroke-linecap="round" stroke-linejoin="round"></path>
                        </svg>
                    </ButtonPrimary>
                </Link>
                <Link href="/" class="">
                    <ButtonSecondary>
                        Сдать б/у комплектующие
                    </ButtonSecondary>
                </Link>
            </div>
            <span class="w-full border-b border-black/10 block"></span>
            <ul class="flex justify-between">
                <li class="flex gap-1 items-center">
                    <svg viewBox="0 0 24 24" fill="none" aria-hidden="true" class="w-6 text-green-600">
                        <path d="m8.5 12 2.3 2.3 4.8-5.1" stroke="currentColor" stroke-width="1.8"
                            stroke-linecap="round" stroke-linejoin="round"></path>
                        <path d="M12 3.5 19 6v5c0 4.5-3 7.7-7 9.5-4-1.8-7-5-7-9.5V6l7-2.5Z" stroke="currentColor"
                            stroke-width="1.6" stroke-linejoin="round"></path>
                    </svg>
                    <p class="text-gray-600 text-sm">
                        Проверка экспертом
                    </p>
                </li>
                <li class="flex gap-1 items-center">
                    <svg viewBox="0 0 24 24" fill="none" aria-hidden="true" class="w-6 text-green-600">
                        <path d="M7 7h10v10H7z" stroke="currentColor" stroke-width="1.7"></path>
                        <path d="M9.5 10h5M9.5 13h3" stroke="currentColor" stroke-width="1.7" stroke-linecap="round">
                        </path>
                    </svg>
                    <p class="text-gray-600 text-sm">
                        Честное описание состояния
                    </p>
                </li>
                <li class="flex gap-1 items-center">
                    <svg viewBox="0 0 24 24" fill="none" aria-hidden="true" class="w-6 text-green-600">
                        <path d="M7 7.5h10v9H7z" stroke="currentColor" stroke-width="1.7"></path>
                        <path d="M9 7.5V6a3 3 0 0 1 6 0v1.5" stroke="currentColor" stroke-width="1.7"></path>
                    </svg>
                    <p class="text-gray-600 text-sm">
                        Заказы для физлиц и юрлиц
                    </p>
                </li>
            </ul>
        </div>
        <div class="w-5/12 bg-gradient-to-t from-blue-50/50 to-white">
            <div class="w-full p-4 rounded-2xl border border-black/10 space-y-4">
                <div class="flex items-center justify-between">
                    <div>
                        <h2 class="font-semibold">
                            Актуальные позиции
                        </h2>
                        <p class="text-sm text-gray-600">
                            Может, вы ищите что-то из этого?
                        </p>
                    </div>
                    <div
                        class="px-2 py-1 w-fit bg-green-100/60 border border-green-200 rounded-xl flex items-center gap-2">
                        <span class="block w-2 h-2 rounded-full bg-green-600 animate-pulse"></span>
                        <p class="text-sm font-semibold text-green-700">
                            В наличии на складе
                        </p>
                    </div>
                </div>
                <div class="grid grid-cols-2 gap-2">
                    <Link href="/">
                        <CardMini />
                    </Link>
                    <Link href="/">
                        <CardMini />
                    </Link>
                    <Link href="/">
                        <CardMini />
                    </Link>
                    <Link href="/">
                        <CardMini />
                    </Link>
                </div>
            </div>
        </div>
    </div>
</template>