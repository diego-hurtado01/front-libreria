<script lang="ts">
    import axios from "axios";
    import { goto } from "$app/navigation"

   
    let name = "";
    let q = "";

  

    async function create (event:Event){
        
        console.log(name);
       
        try{
            const response = await axios.post("http://localhost:3000/category",{       
            name:name
        })  
        alert(response.data.message)
        console.log(response.data.message);
        console.log();
         goto('/categories')
    }catch(error){
        console.log(error);
        alert("No se pudo crear la categoria")
        goto('/categories')
    }
}

</script>

<h2>New Category</h2>
<form class="form"action="" onsubmit={create} >


      <div class="form-group">
        <label for="name">Nombre</label>
        <input type="text" bind:value={name}>
    </div>


   

<button type="submit" class="btn">Enviar Formulario</button>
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