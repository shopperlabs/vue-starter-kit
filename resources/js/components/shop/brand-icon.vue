<script setup lang="ts">
defineProps<{
    class?: string;
}>();
</script>

<template>
    <svg
        :class="$props.class"
        viewBox="0 0 24 24"
        xmlns="http://www.w3.org/2000/svg"
        aria-hidden="true"
    >
        <rect x="2" y="3" width="20" height="5" rx="1" fill="currentColor" />
        <rect x="9.5" y="10" width="5" height="11" rx="1" fill="currentColor" />
    </svg>
</template>
