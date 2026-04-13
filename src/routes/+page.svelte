<script>
    import Navbar from '$lib/components/Navbar.svelte';
    import Card from '$lib/components/Card.svelte';
    import Button from '$lib/components/Button.svelte';

    let productos = [
        { id: '1', nombre: 'Compresor' },
        { id: '2', nombre: 'Evaporador' }
    ];
</script>

<Navbar />

<main style="padding: 20px;">
    <h1>CRUD de Inventario</h1>
    
    {#each productos as p}
        <Card title={p.nombre} id={p.id}>
            <a href="/producto/{p.id}">
                <Button text="Ver Detalle" color="#28a745" />
            </a>
        </Card>
    {/each} 
</main>