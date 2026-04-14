
<script lang="ts">
    import { onMount } from 'svelte'
    import axios from 'axios';

    
    let name = $state("") 
   

    const props = $props();
    let data = props.data;
    let id = data.id;

    let category:any = {};

       
        

    async function cargarCategoria(){
       const response = await axios.get(`http://localhost:3000/category/${id}`);
        category = response.data;
       
        console.log(category);

        name = category.name     
    }


    const updateCategory = async () => {
    try {
    const response = await axios.patch(
      `http://localhost:3000/category/${id}`,
      {
        name:name,

      }
    );

    console.log(response.data);
  } catch (error) {
    console.error(error);
  }
};

updateCategory();


    onMount(async ()=> {
        try{
            await cargarCategoria()
        }catch(error){
            console.log(category);
        }
    });
        
    

</script>

<h2>Info de Categoria</h2>

<form action="" class="form" >
<div class="form-group">
     <label for="name">Nombre</label>
    <input type="text" bind:value={name} id="name">
</div>



<button type="submit" onclick={() => updateCategory()} class="btn">Enviar Formulario</button>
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