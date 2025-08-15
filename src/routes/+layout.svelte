<script lang="ts">
  import '../app.css';
  import favicon from '$lib/assets/favicon.svg';
  import Header from '$lib/components/Header.svelte';
  import Sidebar from '$lib/components/Sidebar.svelte';

  let { children } = $props();
</script>

<svelte:head>
  <link rel="icon" href={favicon} />
</svelte:head>

<main>
  <Sidebar>
    <!-- <Header /> -->
    <section class=" mx-auto max-w-6xl m-2">
      {@render children?.()}
    </section>
  </Sidebar>
</main>
