<template>
    <div class="col-12 col-md-6 col-lg-4 mb-4 justify-content-center d-flex">
        <div class="card project-card h-100">
            <img :src="project.image" class="project-image" alt="...">

            <div class="card-body">
                <h5 class="card-title">{{ project.title }}</h5>
                <p class="card-text">
                    {{ project.description }}
                </p>
            </div>
        </div>
    </div>
</template>


<script setup>
import { defineProps } from 'vue';

defineProps({
    project: Object
})

</script>

<style scoped>
.project-card {
  width: 100%;
  border: none;
  border-radius: 18px;
  padding: 1.5rem;
  box-shadow: 0 10px 25px rgba(0, 0, 0, 0.06);
  background: #ffffff;
}

.project-image {
  width: 100%;
  height: 170px;
  object-fit: contain;
  margin-bottom: 1.25rem;
}

.card-title {
  font-weight: 700;
  font-size: 1.05rem;
  color: #1f3d8a;
  margin-bottom: 0.75rem;
}

.card-text {
  font-size: 0.95rem;
  line-height: 1.5;
  color: #4a5670;
}
</style>
