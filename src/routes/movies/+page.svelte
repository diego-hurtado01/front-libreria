<script lang="ts">
    import { onMount } from "svelte";
    import axios from "axios";
	import { goto } from "$app/navigation";

    let movies:any[] = $state([]);
    let page = 1;
    let total = 0;
    let query = ""
    const limit = 5


    async function cargarPeliculas(){       
    try{
        const response = await axios.get(`http://localhost:3000/movies?q=${query}&page=${page}&limit${limit}`);
        movies = response.data.movies
        total = response.data.total
        console.log(total);
    }catch(error){
        console.log("error al cargar peliculas");
        
    }
}
 
    function next(){
        if (page * limit < total){
            page +=1;
            cargarPeliculas();
           
        }
    }

    function anterior(){
          if (page > 1) {
            page -= 1;
            cargarPeliculas();            
        }
    }
    onMount(async () => {
        try{
        await cargarPeliculas();
        } catch (error) {
            console.error("Error al cargar peliculas:", error);
        }
    });

    function search(){
        page = 1;
        cargarPeliculas()
    }

</script>

<h2>Tabla de peliculas</h2>


    <input type="text" class="buscador" bind:value={query} placeholder="Search..." oninput={cargarPeliculas}>
    <!-- <button class="btn" onclick={cargarPeliculas}>Buscar</button> -->


<button class="btn">
    <a href="/movies/new">Nueva Pelicula</a>
</button>


<table>
<thead>
    <tr>
        <th>id</th>
        <th>Titulo</th>
        <th>sinopsis</th>   
        <th>Categoria</th>
        <th></th>
      
    </tr>
</thead>
    
    <tbody>
        {#each movies as movie }
        <tr>
            <td>{movie.id}</td>
            <td>{movie.title}</td>
            <td>{movie.sinopsis}</td>
            <td>{movie.categoryId}</td>
            <td><button class="btn" onclick = {() => goto (`/movies/${movie.id}`)} >Ver Pelicula</button></td>
        </tr>
             
        {/each}
    </tbody>
</table>



<div class="btns-container">

    <button onclick={anterior}  class="btn">Anterior</button>
    
    <button onclick={next} class="btn">Siguiente</button>
</div>


<style> 
table {
  font-family: arial, sans-serif;
  width: 50%;
}
td, th {
  border: 1px solid #dddddd;
  text-align: left;
  padding: 8px;
}

.btns-container{
display: flex;
gap: 1rem;
padding: 10px;
}

.btn{
    display: flex;
    justify-content: end;
    background-color: #3d78ff;
    border-radius: 5px;
    padding: 10px 20px;
    font-size: 16px;
    cursor:pointer   
}

.buscador{
    border-radius: 10px;
}
</style>
