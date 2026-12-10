<script lang="ts">
    let { onboot }: { onboot: () => void } = $props();
</script>

<svelte:window onkeydown={onboot} onclick={onboot} />

<div class="screen">
    <p>PRESS ANY KEY TO BOOT<span class="cursor"></span></p>
</div>