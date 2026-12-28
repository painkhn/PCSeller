<script setup lang="ts">
import Description from '../Main/Text/Description.vue';

interface Props {
    title: string,
    description: string
}

defineProps<Props>()
</script>

<template>
    <li>
        <div class="p-6 bg-white border border-gray-200 rounded-lg space-y-4 h-full">
            <div class="p-2 bg-green-100 w-fit rounded-xl">
                <slot name="icon" />
            </div>
            <h3 class="text-gray-800 font-semibold text-lg">
                {{ title }}
            </h3>
            <Description class="text-sm">
                {{ description }}
            </Description>
        </div>
    </li>
</template>