<script lang="ts">
  let { link, image, alt, title, disabled }: {
    link: string;
    image: string;
    alt: string;
    title?: string;
    disabled?: boolean;
  } = $props();
</script>

<a href={disabled ? undefined : link} target="_blank" style="image-rendering: pixelated;" class={disabled ? 'opacity-50 cursor-not-allowed grayscale' : ''}>
  <img src={image} alt={alt} title={title} width=88 height=31>
</a>