<script>
  import { Navigation } from '@skeletonlabs/skeleton-svelte';

  import { PanelsTopLeft } from '@lucide/svelte';
  import { House, Rss } from '@lucide/svelte';
  import { onMount } from 'svelte';

  let { children } = $props();

  let isMobile = $state(false);

  onMount(() => {
    const checkMobile = () => {
      isMobile = window.innerWidth < 768;
    };

    checkMobile();
    window.addEventListener('resize', checkMobile);

    return () => {
      window.removeEventListener('resize', checkMobile);
    };
  });
</script>

<div
  class="border-surface-100-900 min-h-screen grid border-[1px]"
  class:grid-cols-[auto_1fr]={!isMobile}
>
  {#if isMobile}
    <div class="relative top-0">
      <Navigation.Bar>
        <Navigation.Tile label="Home" href="/"><House /></Navigation.Tile>
        <Navigation.Tile label="Projects" href="/projects"><PanelsTopLeft /></Navigation.Tile>
        <Navigation.Tile label="Blog" href="/posts"><Rss /></Navigation.Tile>
      </Navigation.Bar>
      <div class="flex items-center justify-center">
        {@render children?.()}
      </div>
    </div>
  {:else}
    <Navigation.Rail>
      {#snippet tiles()}
        <Navigation.Tile label="Home" href="/"><House /></Navigation.Tile>
        <Navigation.Tile label="Projects" href="/projects"><PanelsTopLeft /></Navigation.Tile>
        <Navigation.Tile label="Blog" href="/posts"><Rss /></Navigation.Tile>
      {/snippet}
    </Navigation.Rail>
    <div class="flex items-center justify-center">
      {@render children?.()}
    </div>
  {/if}
</div>
