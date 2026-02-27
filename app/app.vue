<template>
  <div>
    <NuxtRouteAnnouncer />
    <span>Test OG-Image</span>
  </div>
</template>
<script setup>
defineOgImage('BlogPost.takumi', {
  title: 'Hi! 👋'
})
</script>
