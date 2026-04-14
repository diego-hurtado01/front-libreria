
<script lang="ts">
    import { onMount } from 'svelte'
    import axios from 'axios';

    
    
    let name = $state("")
    let nationality = $state("");
    let birthDate = $state("")
    let edad = $state("");
    
    
    const props = $props();
    let data = props.data;
    let id = data.id;

    let author:any = {};

       
        

    async function cargarAutor(){
        const response = await axios.get(`http://localhost:3000/authors/${id}`);
        author = response.data;
      
        
        name = author.name
        nationality = author.nationality
        edad = author.edad
        birthDate = author.birthDate

    }
     
       const actualizarAutor = async () => {
    try {
    const response = await axios.patch(
      `http://localhost:3000/authors/${id}`,
      {
        name:name,
        nationality:nationality,
        edad:edad,
        birthDate:birthDate
      }
    );

    console.log(response.data);
  } catch (error) {
    console.error(error);
  }
};


    onMount(async ()=> {
        try{
            await cargarAutor()
        }catch(error){
            console.log(author);
        }
    });
        
    

</script>

<h2>Info de Autor</h2>

<form action="" class="form" >
<div class="form-group">
     <label for="name">Nombre</label>
    <input type="text" bind:value={name} id="name">
</div>

<div class="form-group">
    <label for="nationality">Nacionalidad</label>
    <input type="text" bind:value={nationality} id="nationality">
</div>

<div class="form-group">

    <label for="birthDate">Fecha de nacimiento</label>
    <input type="date" bind:value={birthDate} id="birthDate">
</div>

<div class="form-group">
    <label for="edad">Edad</label>
    <input type="number" bind:value={edad} id="edad">
</div>

<button type="submit" class="btn" onclick={()=> actualizarAutor()}>Enviar Formulario</button>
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