<template lang="pug">
.content
    .posts
        template(v-for="article, index in data.articles" :key="article.title")
            .post(v-if='article.content')
                    .title
                        h3 {{ article.title }}
                    .description(style='font-size: 17px;') {{ article.description }}

                    .author(v-if='article.author' style='font-size: 15px;') Author:{{ article.author }}
                    .content
                        p {{ article.content }}
                    .source(style='font-size: 15px;') Source:{{ article.source.name }}
                    .GoTo(style='filter: grayscale(100%)')
                        a(:href="article.url" target="_blank") Read More
                    .image(v-if="article.urlToImage")
                        img(:src="article.urlToImage" :alt="article.title")

</template>

<script setup lang="ts">
const data = await $fetch(
  "https://newsapi.org/v2/top-headlines?country=us&apiKey=8c18865136ab4aa1b77b5bdfa864c8c3",
  {
    method: "GET",
  },
);
console.log(data);
</script>
<style>
img {
  max-width: 300px;
  height: auto;
  border: solid;
}
.posts {
  column-count: 4;
  column-width: 300px;
  column-gap: 30px;
}
.image {
  text-align: center;
  filter: grayscale(100%);
}
.post {
  break-inside: avoid;
  margin-bottom: 30px;
  border-right: solid 2px;
  margin: 20px -15.5px;
  padding: 15px;
  position: relative;
  text-align: center;
  overflow: hidden;
  &::after {
    content: "";
    display: block;
    bottom: 0;
    background: #000;
    width: 80%;
    height: 1px;
    left: 50%;
    transform: translateX(-50%);
    position: absolute;
  }
}
body {
  background-color: #fcfaf6;
}
</style>
