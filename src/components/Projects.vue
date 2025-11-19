<script setup>
import { computed } from 'vue';

import ProjectCard from './ProjectCard.vue';
import projectsData from '../data/projects.json';

const projects = computed(() => {
    return projectsData
})

</script>

<template>
    <section id="projects">
        <div class="container py-5">
            <div class="row">
                <div class="col-12 text-center mb-4">
                    <h1 class="project-title">My Projects</h1>
                </div>
            </div>

            <div class="row justify-content-center">
                <ProjectCard
                    v-for="project in projects" 
                    :key="project.id" 
                    :project="project"
                />
            </div>
        </div>
    </section>
</template>

<style scoped>
.projects-section {
  background-color: #e4ebff; /* or your preferred light blue */
}

.projects-title {
  font-size: 2.5rem;
  font-weight: 800;
  color: #1f3d8a;
}
</style>