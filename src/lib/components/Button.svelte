<script>
    let { text = "Botón", color = "#007bff" } = $props();
</script>

<button style="background: {color}; color: white; border: none; padding: 8px 16px; border-radius: 4px; cursor: pointer;">
    {text}
</button>