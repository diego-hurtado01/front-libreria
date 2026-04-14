<script lang="ts">
	import { goto } from "$app/navigation";
    import axios from "axios";

    let name = ""
    let nationality = "";
    let birthDate = ""
    let edad = "";

    async function create(event:Event){
        event.preventDefault();
        console.log(name);
        console.log(nationality);
        console.log(birthDate);
        console.log(edad);
    
    try{
        const response = await axios.post('http://localhost:3000/authors',{ 
            name:name,
            nationality:nationality,
            birthDate:birthDate,
            edad:edad  
        })
    alert("Autor Creado")         
    goto('/authors')
    }catch(error){
    alert("No se pudo crear")
    }
}
</script>



<h2>Nuevo Autor</h2>

<form action="" class="form" onsubmit={create}>
<div class="form-group">
     <label for="name">Nombre</label>
    <input type="text" bind:value={name}>
</div>

<div class="form-group">
    <label for="nationality">Nacionalidad</label>
    <input type="text" bind:value={nationality}>
</div>

<div class="form-group">

    <label for="birthDate">Fecha de nacimiento</label>
    <input type="date" name="" id="" bind:value={birthDate}>
</div>

<div class="form-group">
    <label for="edad">Edad</label>
    <input type="number" name="" id=""bind:value={edad}>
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