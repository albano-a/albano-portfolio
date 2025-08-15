<script lang="ts">
  let { title, subtitle, date, author, children } = $props();
</script>

<h1>{title}</h1>
<h2>{subtitle}</h2>
<p>{date}</p>
<p>{author}</p>
<hr />
<div>
  {@render children?.()}
</div>
