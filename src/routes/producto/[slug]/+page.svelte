<script>
	import { page } from '$app/stores';
	import Navbar from '$lib/components/Navbar.svelte';
	import Button from '$lib/components/Button.svelte';

	
	let id = $derived($page.params.slug);
</script>

<Navbar />

<main style="padding: 20px; font-family: sans-serif;">
	<h2>Detalles del Producto</h2>
	
	<div style="background: #f4f4f4; padding: 20px; border-radius: 8px;">
		<p>Estás visualizando el artículo con ID: <strong>{id}</strong></p>
		<p>Aquí podrías colocar la descripción técnica o el precio del repuesto.</p>
	</div>

	<div style="margin-top: 20px;">
		<a href="/">
			<Button text="Volver al Inventario" color="#6c757d" />
		</a>
	</div>
</main>