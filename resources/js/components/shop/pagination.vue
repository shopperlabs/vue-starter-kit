<script setup lang="ts">
import { Link } from '@inertiajs/vue3';

defineProps<{
    links: { url: string | null; label: string; active: boolean }[];
}>();

const linkClass =
    'inline-flex h-9 min-w-9 items-center justify-center rounded-md px-3 text-sm transition';
</script>

<template>
    <nav class="mt-8 flex justify-center gap-1" aria-label="Pagination">
        <template v-for="(link, index) in links" :key="index">
            <span
                v-if="link.url === null"
                aria-disabled="true"
                :class="[
                    linkClass,
                    'text-zinc-600 opacity-40 dark:text-zinc-300',
                ]"
                v-html="link.label"
            />
            <Link
                v-else
                :href="link.url"
                :aria-current="link.active ? 'page' : undefined"
                :class="[
                    linkClass,
                    link.active
                        ? 'bg-zinc-900 text-white dark:bg-white dark:text-zinc-900'
                        : 'text-zinc-600 hover:bg-zinc-100 dark:text-zinc-300 dark:hover:bg-zinc-800',
                ]"
            >
                <span v-html="link.label" />
            </Link>
        </template>
    </nav>
</template>
