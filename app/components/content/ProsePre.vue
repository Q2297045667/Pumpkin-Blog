<script setup lang="ts">
const props = defineProps<{
    code?: string;
    language?: string | null;
    filename?: string | null;
    class?: string | null;
}>();

const label = computed(() => props.filename || props.language);
</script>

<template>
    <div class="not-prose relative my-6 overflow-hidden rounded-xl border border-border dark:border-white/10">
        <span
            v-if="label"
            class="absolute right-3 top-2 z-10 select-none rounded bg-black/10 px-2 py-0.5 font-mono text-xs uppercase text-foreground/70 dark:bg-white/10"
        >
            {{ label }}
        </span>
        <pre :class="props.class" class="m-0 overflow-x-auto p-4 pt-9 text-sm"><slot /></pre>
    </div>
</template>
