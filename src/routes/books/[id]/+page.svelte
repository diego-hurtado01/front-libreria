<script lang="ts">
    import { onMount } from 'svelte'
    import axios from 'axios';
	import { form } from '$app/server';


    let title = $state("")
    let description = $state("");
    let publishedDate = $state("")
    let authorId = $state("");
    let authors:any[] = []; 
    
    const props = $props();
    let data = props.data;
    let id = data.id;

    let book:any = {};
    let author:any = {};

    
    
    async function cargarAutores() {
    const response = await axios.get(`http://localhost:3000/authors/`);
    authors = response.data.authors;

    console.log('Autores cargados:', authors);
}

    async function cargarLibro(){
        const response = await axios.get(`http://localhost:3000/books/${id}`);
        
        book = response.data;
    
        title = book.title
        description = book.description
        publishedDate = book.publishedDate
        authorId = book.author.id + "";
        console.log(authorId);
    }

     const updateBook = async () => {
    try {
    const response = await axios.patch(
      `http://localhost:3000/books/${id}`,
      {
        title:title,
        description:description,
        publishedDate:publishedDate,
        authorId: Number(authorId)
       

      }
    );

    console.log(response.data);
  } catch (error) {
    console.error(error);
  }
};

    onMount(async ()=> {
        try{
            await cargarAutores()
            await cargarLibro()
        }catch(error){
            console.log(book);
        }
        
    });
        
    

</script>

<h2> Info de Autor </h2>


<!-- svelte-ignore component_name_lowercase -->
<form class="form" >
<div class="form-group">
     <label for="title">Titulo</label>
    <input type="text" bind:value={title} id="title">
</div>

<div class="form-group">
    <label for="nationality">Nacionalidad</label>
    <input type="text" bind:value={description} id="nationality">
</div>

<div class="form-group">

    <label for="publishedDate">Fecha de publicacion </label>
    <input type="date" bind:value={publishedDate} id="birthDate">
</div>

<div class="form-group">
    <label for="autor">Nombre autor</label>
   
   
   <select bind:value={authorId} class="select">
    <option class="options">selecciona autor</option>

    {#each authors as author}
        <option value={author.authorId}>
            {author.name} 
        </option>
    {/each}
</select>

<p>Seleccionado: {authorId}</p>
        


</div>


<button type="button" onclick={() => updateBook()} class="btn">
    Actualizar Libro
</button>    
</form>

<style>

    .btn {
    display: flex;
    justify-content: end;
    background-color: #3d78ff;
    border-radius: 5px;
    padding: 10px 20px;
    font-size: 16px;
    cursor:pointer   
}

</style>

