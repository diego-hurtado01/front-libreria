
<script lang="ts">
    import { onMount } from "svelte";
    import axios from "axios";
	import { goto } from "$app/navigation";

    let categories:any[] = $state([]);
    let page = 1;
    let total = 0;
    let q = ""
    const limit = 5;


     async function cargarCategorias (){
        try{
            const response = await axios.get(`http://localhost:3000/category?q=${q}&page=${page}&limit=${limit}`)           
            categories = response.data.categories;
            total = response.data.total
            console.log(total);
        }catch(error){
            console.log("error al cargar categorias", error);
        }
    }

     function next(){
            if (page * limit < total){
            page += 1;
            cargarCategorias();
        }
    }

    function anterior() {
        if (page > 1) {
            page -= 1;
            cargarCategorias();
        }
    }
     
    onMount(async () => {        
        try {
        await cargarCategorias();
         } catch (error) {
            console.error("Error al cargar categorias:", error);
        }
    }); 

    function buscar(){
        page = 1
        cargarCategorias();
    }

</script>


<input type="text" class="buscador" bind:value={q} placeholder="Search..." oninput={buscar}>
<!-- <button onclick={buscar} class="btn">Buscar</button> -->

<h2>Tabla de categorias</h2>

<button class="btn">
    <a href="/categories/new">Nueva Categoria</a>
</button>

<table>
    <thead>
        <tr>
            <th>Id</th>
            <th>Categoria</th>
            <th></th>
        </tr>
    </thead>

    <tbody>
        {#each categories as categoria}
            <tr>
                <td>{categoria.id}</td>
                <td>{categoria.name}</td> 
                <td><button class="btn" onclick={() =>  goto(`/categories/${categoria.id}` )}>Ver categoria</button></td>
            </tr>
            
        {/each}
    </tbody>
</table>

<div class="btns-container">

    
    <button onclick={anterior} class="btn" >Anterior</button>
    
    
    <button onclick={next} class="btn"  > Siguiente</button>
    
</div>


<style> 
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