<script setup lang="ts">
const colorMode = useColorMode();

const toggleTheme = () => {
    colorMode.preference = colorMode.value === "dark" ? "light" : "dark";
};
</script>

<template>
    <header class="sticky top-0 z-50 border-b-3 border-primary bg-surface text-foreground">
        <div class="mx-auto flex max-w-325 flex-wrap items-center gap-x-4 gap-y-2 px-4 py-3 lg:flex-nowrap lg:gap-x-3 lg:py-3.5 xl:gap-x-4 xl:px-8">
            <NuxtLink to="/" class="flex shrink-0 items-center gap-2 text-xl font-extrabold lg:text-2xl">
                <NuxtImg src="/images/icon.svg" class="size-8 lg:size-10" alt="" />
                <span>Pumpkin Blog</span>
            </NuxtLink>

            <nav aria-label="Main navigation" class="nav order-last flex w-full flex-wrap gap-x-1 lg:order-0 lg:w-auto lg:flex-nowrap">
                <NuxtLink to="https://pumpkinmc.org/" external>Home</NuxtLink>
                <NuxtLink to="https://docs.pumpkinmc.org/" external>Docs</NuxtLink>
                <NuxtLink to="https://pumpkinmc.org/developers/" external>Developers</NuxtLink>
                <NuxtLink to="https://pumpkinmc.org/contributors/" external>Contributors</NuxtLink>
                <NuxtLink to="/">Blog</NuxtLink>
            </nav>

            <div class="flex flex-wrap items-center gap-2 sm:ml-auto lg:flex-nowrap">
                <button type="button" class="header-btn icon-btn cursor-pointer" title="Toggle color theme" @click="toggleTheme">
                    <span class="sr-only dark:hidden">Switch to dark mode</span>
                    <span class="sr-only hidden dark:inline">Switch to light mode</span>
                    <svg aria-hidden="true" class="size-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                        <path class="dark:hidden" d="M20.9 13.3A9 9 0 0 1 10.7 3.1a9 9 0 1 0 10.2 10.2Z" />
                        <g class="hidden dark:inline">
                            <circle cx="12" cy="12" r="4" />
                            <path d="M12 2v2m0 16v2M2 12h2m16 0h2M5 5l1.5 1.5m11 11L19 19M5 19l1.5-1.5m11-11L19 5" />
                        </g>
                    </svg>
                </button>
                <a href="https://github.com/Pumpkin-MC/Pumpkin" class="header-btn icon-btn" aria-label="GitHub">
                    <Icon name="fa7-brands:github" size="20" />
                </a>
                <a href="https://matrix.to/#/#pumpkin:pumpkinmc.org" class="header-btn icon-btn" aria-label="Matrix">
                    <svg aria-hidden="true" class="size-5" viewBox="0 0 24 24" fill="currentColor">
                        <path d="M.632.55v22.9H2.28V24H0V0h2.28v.55zm7.043 7.26v1.157h.033c.309-.443.683-.784 1.117-1.024.433-.245.936-.365 1.5-.365.54 0 1.033.107 1.481.314.448.208.785.582 1.02 1.108.254-.374.6-.706 1.034-.992.434-.287.95-.43 1.546-.43.453 0 .872.056 1.26.167.388.11.716.286.993.53.276.245.489.559.646.951.152.392.23.863.23 1.417v5.728h-2.349V11.52c0-.286-.01-.559-.032-.812a1.755 1.755 0 0 0-.18-.66 1.106 1.106 0 0 0-.438-.448c-.194-.11-.457-.166-.785-.166-.332 0-.6.064-.803.189a1.38 1.38 0 0 0-.48.499 1.946 1.946 0 0 0-.231.696 5.56 5.56 0 0 0-.06.785v4.768h-2.35v-4.8c0-.254-.004-.503-.018-.752a2.074 2.074 0 0 0-.143-.688 1.052 1.052 0 0 0-.415-.503c-.194-.125-.476-.19-.854-.19-.111 0-.259.024-.439.074-.18.051-.36.143-.53.282a1.637 1.637 0 0 0-.439.595c-.12.259-.18.6-.18 1.02v4.966H5.46V7.81zm15.693 15.64V.55H21.72V0H24v24h-2.28v-.55z" />
                    </svg>
                </a>
                <a href="https://discord.com/invite/wT8XjrjKkf" class="header-btn icon-btn" aria-label="Discord">
                    <Icon name="fa7-brands:discord" size="20" />
                </a>
                <a href="https://pumpkinmc.org/sponsor/" class="header-btn sponsor-btn" aria-label="Sponsor">
                    <Icon name="fa7-solid:heart" size="18" />
                </a>
                <a href="https://pumpkinmc.org/download/" class="header-btn download-btn">Download</a>
            </div>
        </div>
    </header>
</template>

<style scoped>
@reference "@/assets/css/main.css";

.nav a {
    @apply relative inline-flex h-8 items-center whitespace-nowrap px-1.5 text-sm font-semibold text-muted lg:h-10.5 lg:px-2.5 lg:text-base xl:px-4;
}

.nav a:is(:hover, :focus-visible, [aria-current="page"]) {
    @apply text-foreground after:absolute after:inset-x-2 after:bottom-0 after:h-0.75 after:bg-primary xl:after:inset-x-4;
}

.header-btn {
    @apply inline-flex h-9 items-center justify-center border-3 border-current transition duration-100 lg:h-10.5 lg:shadow-[3px_3px_0_var(--button-shadow)] lg:hover:-translate-0.5 lg:hover:shadow-[5px_5px_0_var(--button-shadow)] motion-reduce:transition-none;
}

.icon-btn {
    --button-shadow: currentColor;
    @apply w-9 bg-background text-foreground hover:text-primary lg:w-10.5;
}

.sponsor-btn {
    --button-shadow: var(--color-pink);
    @apply w-9 border-pink bg-pink text-black lg:w-10.5;
}

.download-btn {
    --button-shadow: var(--color-primary);
    @apply border-primary bg-primary px-3 text-sm font-bold text-black lg:px-5 lg:text-[0.95rem];
}
</style>
