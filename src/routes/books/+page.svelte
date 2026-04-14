<script lang="ts">
    import { onMount } from "svelte";
    import axios from "axios";
	import { goto } from "$app/navigation";
	

    let books:any[] = $state([]);
    let page = 1;
    let total = 0;
    let q = "";
    const limit = 5
    

   

    

    async function cargarLibros(){       
    try{
        const response = await axios.get(`http://localhost:3000/books?q=${q}&page=${page}&limit=${limit}`);
        books = response.data.books
        total = response.data.total
        console.log(books);
      
    }catch(error){
        alert("error al cargar libros")
        console.log(error);
       
    }
}

  function next(){
            if (page * limit < total){
            page += 1;
            cargarLibros();
        }
    }

    function anterior(){
          if (page > 1) {
            page -= 1;
            cargarLibros();            
        }
    }

    onMount(async () => {
        try{
        await cargarLibros();
        } catch (error) {
            console.error("Error al cargar libros:", error);
        }
    });

    //FUNCION DEL BUSCADOR
    function search(){
        page = 1;
        cargarLibros();
    }


</script>



<h2>Tabla de Libros</h2>

<div class="search-container">

    <input type="text" class="buscador" id="search" placeholder="Search..." bind:value="{q}" oninput={search}>

    <p id="mensaje-search" style="display:none">ningun libro encontrado</p>
    <!-- <button onclick={search} class="btn" >buscar</button> -->
</div>

<button class="btn">
    <a href="/books/new">Nuevo Libro</a>
</button>


<table>
<thead>
    <tr>
        <th>id</th>
        <th>Titulo</th>
        <th>descripcion</th>   
        <th>Fecha de publicacion</th>   
        <th>Id autor</th>   
        <th></th>
        
    </tr>
</thead>
    
    <tbody>
        {#each books as book }
        <tr>
            <td>{book.id}</td>
            <td>{book.title}</td>
            <td>{book.description}</td>
            <td>{book.publishedDate}</td>
            <td>{book.authorId}</td>
            <td><button class="btn" onclick={() =>  goto (`/books/${book.id}` )} >Ver Info Libro</button></td>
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

.search-container{
    display: flex;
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

.search-container{
  
}
.buscador{
    border-radius: 5px;
}
</style>



<!-- const input = document.getElementById("search");
    const results = document.getElementById("results"); 


     input.addEventListener("input",async () =>{
        const query = input.value;

        const res = await fetch(`http://localhost:3000/books?q=${query}`)
        const data = await res.json();

        results.innerHTML = ""

    })  */ -->
    