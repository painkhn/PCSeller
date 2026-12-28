<script setup lang="ts">
import BlockPreheader from '@/Components/Main/BlockPreheader/Index.vue'
import SecondaryTitle from '../Main/Text/SecondaryTitle.vue';
import Description from '../Main/Text/Description.vue';
import WhyBlockCard from './WhyBlockСard.vue';

const benefit = [
    {
        title: 'Проверенные комплектующие',
        description: 'Новые и б/у товары с понятными характеристиками. Перед продажей б/у позиции проходят проверку.'
    },
    {
        title: 'Честное описание',
        description: 'Указываем состояние, комплектацию и важные нюансы — особенно для товаров с пробегом.'
    },
    {
        title: 'Доставка по России',
        description: 'Отправляем заказы из Санкт-Петербурга по городу и в регионы. Способ доставки подбирается при оформлении.'
    },
    {
        title: 'Скупка и апгрейд',
        description: 'Можно не только купить, но и сдать ненужные комплектующие. Поможем обновить систему с выгодой.'
    },
]
</script>

<template>
    <div class="space-y-4">
        <BlockPreheader>
            Почему PCSeller?
        </BlockPreheader>
        <SecondaryTitle>
            Сервис, которому удобно доверять
        </SecondaryTitle>
        <Description class="w-1/2">
            Понятный выбор комплектующих без лишнего шума: аккуратные карточки, прозрачные описания и понятные условия
            покупки.
        </Description>
        <div>
            <ul class="grid grid-cols-4 gap-4">
                <li v-for="(item, index) in benefit" :key="index" class="flex">
                    <WhyBlockCard :title="item.title" :description="item.description">
                        <template #icon>
                            <svg v-if="index === 0" viewBox="0 0 24 24" fill="none" class="w-6 text-green-600">
                                <path d="m8.2 12 2.4 2.4 5.2-5.3" stroke="currentColor" stroke-width="1.8"
                                    stroke-linecap="round" stroke-linejoin="round"></path>
                                <path d="M12 3.5 19 6v5c0 4.5-3 7.7-7 9.5-4-1.8-7-5-7-9.5V6l7-2.5Z"
                                    stroke="currentColor" stroke-width="1.6" stroke-linejoin="round"></path>
                            </svg>
                            <svg v-if="index === 1" viewBox="0 0 24 24" fill="none" class="w-6 text-green-600">
                                <path d="M9 5H7a2 2 0 0 0-2 2v12h10" stroke="currentColor" stroke-width="1.7"
                                    stroke-linecap="round"></path>
                                <path d="M9 5a2 2 0 0 1 2-2h6v14H9a2 2 0 0 0-2 2" stroke="currentColor"
                                    stroke-width="1.7" stroke-linecap="round"></path>
                                <path d="M12 8h3M12 12h3" stroke="currentColor" stroke-width="1.7"
                                    stroke-linecap="round"></path>
                            </svg>
                            <svg v-if="index === 2" viewBox="0 0 24 24" fill="none" class="w-6 text-green-600">
                                <path d="M16 8h2a2 2 0 0 1 2 2v7h-3" stroke="currentColor" stroke-width="1.7"
                                    stroke-linecap="round"></path>
                                <path d="M4 17V7a2 2 0 0 1 2-2h8v12" stroke="currentColor" stroke-width="1.7"
                                    stroke-linecap="round"></path>
                                <path d="M7 17h6" stroke="currentColor" stroke-width="1.7" stroke-linecap="round">
                                </path>
                                <circle cx="8.5" cy="17.5" r="1.7" stroke="currentColor" stroke-width="1.5"></circle>
                                <circle cx="16.5" cy="17.5" r="1.7" stroke="currentColor" stroke-width="1.5"></circle>
                            </svg>
                            <svg v-if="index === 3" viewBox="0 0 24 24" fill="none" class="w-6 text-green-600">
                                <path d="M7 10 3.5 12 7 14l5 3 5-3 3.5-2L17 10" stroke="currentColor" stroke-width="1.7"
                                    stroke-linejoin="round"></path>
                                <path d="m7 10 5 3 5-3-5-3-5 3Z" stroke="currentColor" stroke-width="1.7"
                                    stroke-linejoin="round"></path>
                                <path d="M7 14v3l5 3 5-3v-3" stroke="currentColor" stroke-width="1.7"
                                    stroke-linejoin="round"></path>
                            </svg>
                        </template>
                    </WhyBlockCard>
                </li>
            </ul>
        </div>
    </div>
</template>