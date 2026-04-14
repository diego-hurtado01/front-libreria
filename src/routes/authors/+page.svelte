
<script lang="ts">
    import { onMount } from "svelte";
    import axios from "axios";
	import { goto } from "$app/navigation";
	

    let authors:any[] =$state([]) ;
    let page = 1;
    let total = 0;
    let query = "";
    const limit = 5;

    async function cargarAutores(){
        try{
            const response = await axios.get(`http://localhost:3000/authors?q=${query}&page=${page}&limit=${limit}`) 
            authors = response.data.authors
            total = response.data.total
        }catch(error){
            alert("error al cargar autores")            
        }
    }

    function next(){
        if (page * limit < total){
            page += 1;
            cargarAutores();
            console.log(next);
        }
    }

    function anterior(){
         if (page > 1) {
            page -= 1;
            cargarAutores();            
            console.log(anterior);
        }
    }
    

    onMount(async () => {
        try {
            await cargarAutores()
        } catch (error) {
            console.error("Error al cargar autores:", error);
        }
    });

    function search(){
        page = 1;
        cargarAutores()
    }
    
</script>

<div class="searchcontainer">

    <input type="text" class="buscador" placeholder="Search..." bind:value={query} oninput={search}>
    <!-- <button onclick={search} class="btn">Buscar</button> -->
</div>


<button class="btn">
    <a href="/authors/new">Nuevo Autor</a>
</button>

<h2>Tabla de autores</h2>

<table>
    <thead>
        <tr>
            <th>Id</th>
            <th>Nombre</th>
            <th>Nacionalidad</th>
            <th>Fecha de nacimiento</th>
            <th>Edad</th>
            <th></th>
        </tr>
    </thead>

    <tbody>
        {#each authors as autor}
            <tr>
                <td>{autor.id}</td>
                <td>{autor.name}</td>
                <td>{autor.nationality}</td>
                <td>{autor.birthDate}</td>
                <td>{autor.edad}</td>
                <td> <button class="btn" onclick={() => goto(`/authors/${autor.id}`)}> Ver Info </button></td>
            </tr>
        {/each}
    </tbody>

</table>

<div class="btns-container">

    <button onclick={anterior} class="btn"> Anterior </button>
    
    <button onclick={next} class="btn">Siguiente
      
    </button>
</div>
    



<style> 
body{
    display: flex;
}

.searchcontainer{
    margin: 10px;
}
table {
  font-family: arial, sans-serif;
  width: 100%;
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
    border-radius: 1rem;
}

</style>
