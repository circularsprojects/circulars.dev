<script lang="ts">
  import { onMount } from 'svelte';
  let meowsound: HTMLAudioElement;
  onMount(() => {
    meowsound = new Audio('meow.mp3');
  });
  function meow() {
    meowsound.play();
  }
</script>

<div class="fixed left-0 bottom-0 flex flex-col">
  <div class="max-w-64">
    <div class="max-w-64 max-h-36 p-2 text-sm bg-lime-900 flex flex-row">
      <p>you can write a decent amount of text here! you can write like a whole paragraph and you'll have plenty more space. look at this, theres so many freaking words in this shit and it all fits perfectly. just not too much. or it overflows. like this.</p>
      <button class="cursor-pointer h-fit">[x]</button>
    </div>
  </div>
  <button onclick={meow} class="cursor-pointer">
    <picture>
      <source srcset="circular-cat-200-transparent.gif" media="(prefers-color-scheme: dark)" width=180 height=180 />
      <source srcset="circular-cat-200-black-transparent.gif" media="(prefers-color-scheme: light)" width=180 height=180 />
      <img src="circular-cat-200-transparent.gif" alt="a cat gif" width=180 height=180 loading=eager />
    </picture>
  </button>
</div>