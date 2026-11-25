<!-- Workbench: the department rail under the hero: every department with its own image on a round plate. -->
<template>
  <nav v-if="cats.length" :aria-label="t('wb.hdr.departments', 'Departments')" class="wrap wb-rail">
    <router-link v-for="c in cats" :key="c.id" :to="catTo(c)">
      <span class="wb-pic"><img v-if="catImg(c, 256)" :src="catImg(c, 256)" alt="" loading="lazy" /></span>
      <b><bdi>{{ catTitle(c) }}</bdi></b>
    </router-link>
  </nav>
</template>

<script>
import wbHome from "./wb-home";

export default { name: "WbRail", mixins: [wbHome] };
</script>
