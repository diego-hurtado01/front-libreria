<script lang="ts">
	import { goto } from "$app/navigation";
    import axios from "axios";

    let title = "";
    let description = "";
    let publishedDate = "";
    let authorId = "";

    


async function create(event:Event){
    event.preventDefault

    try{
        const response =  await axios.post ('http://localhost:3000/books',{
            title:title,
            description:description,
            publishedDate:publishedDate,
            authorId:authorId  

        })
        
    alert(response.data.message)
    goto('/books')
    }catch(error){
        alert('No se pudo crear el libro')
        goto('/books')
    }
}

</script>


<h2>New Book</h2>

<form action="" class="form" onsubmit={create}>
   


    <div class="form-group">
        <label for="title">Titulo</label>
        <input type="text" bind:value="{title}">

    </div>


    <div class="form-group">
        <label for="Sinopsis">descripcion</label>
        <input type="text" bind:value="{description}">
    </div>


    <div class="form-group">
        <label for="publishedDate">Fecha de publicacion</label>
        <input type="text" bind:value="{publishedDate}">
    </div>


    <div class="form-group">
        <label for="authorId">Id de autor</label>
        <input type="text" bind:value="{authorId}">
    </div>
   
 <button class="btn" type="submit">Agregar </button>
   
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