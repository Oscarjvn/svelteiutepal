<script>
    
    let { title, id, children } = $props(); 
</script>

<div style="border: 1px solid #ccc; padding: 15px; margin: 10px 0; border-radius: 8px;">
    <h3>{title}</h3>
    <p>ID del Producto: {id}</p>
    {@render children?.()} </div>