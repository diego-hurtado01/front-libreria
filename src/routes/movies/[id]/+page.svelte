<script lang="ts">
    import { onMount } from 'svelte'
    import axios from 'axios';

    let title = $state("")
    let sinopsis = $state("");
    let category = $state(0);
    let name = $state("")
   
    const props = $props();
    let data = props.data;
    let id = data.id;

    let movie:any = {};
    let categorias:any = {}
           
    async function cargarPelicula(){
        const response = await axios.get(`http://localhost:3000/movies/${id}`);
        movie = response.data;

        title = movie.title
        sinopsis = movie.sinopsis
        category = movie.categoryId
        name = movie.category.name    
    }

    const actualizarPelicula = async () => {
    try {
    const response = await axios.patch(
      `http://localhost:3000/movies/${id}`,
      {
        title:title,
        sinopsis:sinopsis,
        category:category,
        name:name

      }
    );

    console.log(response.data);
  } catch (error) {
    console.error(error);
  }
};

    onMount(async ()=> {
        try{
            await cargarPelicula()
            
        }catch(error){
            console.log(movie);
        }
    });
        
    

</script>

<h2>Info de la Pelicula</h2>

<form action="POST" class="form" >
<div class="form-group">
     <label for="title">Titulo</label>
    <input type="text" bind:value={title} id="name">
</div>

<div class="form-group">
    <label for="nationality">sinopsis</label>
    <input type="text" bind:value={sinopsis} id="nationality">
</div>


<div class="form-group">
    <label for="categoryName">Categoria</label>
    <input type="text" bind:value={name} id="categoria">

</div> 

<button type="submit" onclick={() => actualizarPelicula()} class="btn">Enviar Formulario</button>
</form>

<style>
    .btn{
    display: flex;
    justify-content: end;
    background-color: #3d78ff;
    border-radius: 5px;
    padding: 10px 20px;
    font-size: 16px;
    cursor:pointer   
}
</style>