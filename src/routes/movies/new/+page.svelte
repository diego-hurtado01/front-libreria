<script lang="ts">
	import { goto } from "$app/navigation";
    import axios from "axios";

    let title = "";
    let sinopsis = "";
    let categoryId = "";


async function create(){
    try{
        const response =  await axios.post ('http://localhost:3000/movies',{
            title:title,
            sinopsis:sinopsis,
            categoryId:categoryId
        })
    alert(response.data.message)
    goto('/')
    }catch(error){
        alert('No se pudo crear la pelicula')
    }
}

</script>


<h2>New Movie</h2>
<form action="" class="form" onsubmit={create}>


    <div class="form-group">
        <label for="title">Titulo</label>
        <input type="text" bind:value="{title}">

    </div>


    <div class="form-group">
        <label for="Sinopsis">Sinopsis</label>
        <input type="text" bind:value="{sinopsis}">
    </div>

    <div class="form-group">
        <label for="Category">Categoria</label>
        <input type="text" bind:value="{categoryId}" >
        
    </div>
 <button class="btn" type="submit">Agregar</button>
   
</form>


    <style>
    .form{
        background: #fff;
        padding: 30px;
        border-radius: 10px;
        width: 300px;

    }
    .form-group{
        display: flex;
        flex-direction: column;
        margin-bottom: 10px;
    }
    input{
        padding: 10px;
        border-radius: 5px;
        border:1px solid #ccc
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
</style>