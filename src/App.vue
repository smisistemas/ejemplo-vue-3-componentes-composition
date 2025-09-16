<script setup>
import {ref, computed, onMounted} from "vue";

import BlogPost from "./components/BlogPost.vue";
import BotonCounter from "./components/BotonCounter.vue";
import PaginatePost from "./components/PaginatePost.vue";
import LoadingSpinner from "./components/LoadingSpinner.vue";

const posts = ref([]);

const favorito = ref('');
const postXPage = 10;
const inicio = ref(0)
const fin=ref(postXPage)
const loading = ref(true)

const next = () =>{
  inicio.value += postXPage
  fin.value += postXPage
}
const prev = () => {
  inicio.value -= postXPage
  fin.value -= postXPage
}

const cambiarFavorito = (title) => {
  favorito.value = title
} 

const maxLargo = computed(() => posts.length)  

// onMounted(async() => {
//   try{
//     const res = await fetch("https://jsonplaceholder.typicode.com/posts");
//     posts.value = await res.json();
//   }
//   catch (error){
//     console.log(error);
//   }
//   finally{
//     setTimeout(() => {
//       loading.value = false;
//     },2000
//     )
//   }
// }
// )

// fetch("https://jsonplaceholder.typicode.com/posts")
//   .then(res => res.json())
//   .then(data => posts.value = data)
//   .finally(() => {
//     setTimeout(() => {
//       loading.value = false;
//     },2000
//     )
//   }
//  )

const fetchData = async () => {
  try{
    const res = await fetch("https://jsonplaceholder.typicode.com/posts");
    posts.value = await res.json();
  }
  catch (error){
    console.log(error);
  }
  finally{
    setTimeout(() => {
      loading.value = false;
    },2000
    )
  }
}

fetchData();

 </script>


<template>
  <LoadingSpinner v-if="loading" />
  <div class="container" v-else>
    <h1>App</h1>
    <h2>Mi post favorito: {{ favorito }}</h2>

    <PaginatePost 
      @next="next" 
      @prev="prev" 
      :inicio="inicio" 
      :fin="fin" 
      :maxLargo="maxLargo"
      class="mb-2"/>

    <BlogPost 
    v-for="post in posts.slice(inicio,fin)"
    :key="post.id"
    :title="post.title" 
    :id="post.id" 
    :body="post.body"
    @cambiarFavoritoNombre = "cambiarFavorito"
    class="mb-2"
    ></BlogPost>
    
</div>
</template>
