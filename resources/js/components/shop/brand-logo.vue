<script setup lang="ts">
import { usePage } from '@inertiajs/vue3';
import BrandIcon from '@/components/shop/brand-icon.vue';

const page = usePage<{ name: string }>();
</script>

<template>
    <span class="inline-flex items-center gap-2 text-black dark:text-white">
        <BrandIcon class="size-5 text-primary" />
        <span class="text-lg font-semibold tracking-tight">{{
            page.props.name
        }}</span>
    </span>
</template>
