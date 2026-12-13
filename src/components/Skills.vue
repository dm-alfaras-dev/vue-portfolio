<script setup>
import { skillCategories } from "../data/skills";
</script>

<template>
  <!-- Skills Section Start -->
  <section
    id="tools"
    class="skills-section d-flex align-items-start align-items-lg-center py-4 py-lg-5"
    aria-label="Technical Skills"
  >
    <div class="container py-lg-3">
      <!-- Section Header -->
      <div class="text-center mx-auto mb-4 mb-lg-5 skills-header">
        <div class="skills-eyebrow d-inline-flex align-items-center gap-2 mb-3">
          <span class="skills-eyebrow-dot" aria-hidden="true"></span>
          <i class="bi bi-cpu"></i>
          <span>SKILLS</span>
        </div>

        <h2 class="skills-title fw-bold mb-2">Technical <span class="skills-accent">Stack &amp; Practices</span></h2>

        <p class="skills-subtitle mb-0">Technologies, platforms, tools, and engineering practices I work with.</p>
      </div>

      <!-- Compact Skills Grid -->
      <div class="row g-3 g-lg-4 align-items-stretch">
        <div v-for="category in skillCategories" :key="category.id" class="col-12 col-md-6">
          <div class="skills-category-card h-100 p-3 p-sm-4 d-flex flex-column">
            <!-- Card Title -->
            <div class="skills-category-header d-flex align-items-center justify-content-between gap-2 pb-3 mb-3">
              <div class="d-flex align-items-center gap-3 min-w-0">
                <span
                  class="skills-category-icon-box d-inline-flex align-items-center justify-content-center flex-shrink-0"
                >
                  <i class="bi" :class="category.icon"></i>
                </span>
                <h3 class="skills-category-title fw-bold mb-0 text-truncate">{{ category.title }}</h3>
              </div>

              <span class="skills-category-count flex-shrink-0">
                {{ category.skills.length }}
              </span>
            </div>

            <!-- Skill Chips -->
            <div class="d-flex flex-wrap gap-2">
              <span
                v-for="skill in category.skills"
                :key="skill.name"
                class="skills-chip d-inline-flex align-items-center gap-2"
              >
                <i class="bi skills-chip-icon" :class="skill.icon"></i>
                <span>{{ skill.name }}</span>
              </span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
  <!-- Skills Section End -->
</template>
