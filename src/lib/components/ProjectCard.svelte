<script lang="ts">
  let {
    name,
    description,
    date,
    link,
    imgSrc
  }: {
    name: string;
    description: string;
    date: string;
    link: string;
    imgSrc?: string;
  } = $props();

  import { Calendar, MoveRight } from '@lucide/svelte';
</script>

<div
  class="card flex flex-col max-w-sm w-full p-4 preset-filled-surface-100-900 card-hover rounded-xl my-4 mx-auto transition-transform duration-300 hover:scale-105 hover:shadow-xl"
>
  {#if imgSrc}
    <img class="w-full h-40 sm:h-48 object-cover rounded-lg mb-4" src={imgSrc} alt={imgSrc} />
  {/if}

  <div class="flex-1 flex flex-col justify-between gap-3">
    <div class="text-center font-bold text-2xl mb-2">{name}</div>
    <p class="text-center font-semibold text-sm sm:text-base">{description}</p>
  </div>

  <div class="flex justify-between items-center mt-4 text-gray-400">
    <span class="flex items-center text-sm sm:text-base">
      <Calendar class="w-4 h-4 mr-1" />
      {date}
    </span>
    <a
      href={link}
      class="flex items-center bg-blue-500 hover:bg-blue-400 text-white font-bold px-3 py-1 rounded-lg text-sm sm:text-base transition-colors duration-200"
    >
      Read more <MoveRight class="w-4 h-4 ml-1" />
    </a>
  </div>
</div>
