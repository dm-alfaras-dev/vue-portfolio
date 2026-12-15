<script setup>
import { projects } from "../data/projects";

const isDisabledProject = (project) => [4, 5, 6].includes(project.id);
</script>

<template>
  <!-- Projects Section Start -->
  <section
    id="projects"
    class="projects-section d-flex align-items-start align-items-lg-center py-4 py-lg-5"
    aria-label="Featured Projects"
  >
    <div class="container py-lg-3">
      <!-- Section Header -->
      <div class="text-center mx-auto mb-4 mb-md-5 projects-header">
        <div class="projects-eyebrow d-inline-flex align-items-center gap-2 mb-3">
          <span class="projects-eyebrow-dot" aria-hidden="true"></span>
          <i class="bi bi-folder2-open"></i>
          <span>PROJECTS</span>
        </div>

        <h2 class="projects-title fw-bold mb-2">Featured <span class="projects-accent">Work</span></h2>

        <p class="projects-subtitle mb-0">
          Selected full-stack, front-end, and web applications I have built across training and personal projects.
        </p>
      </div>

      <!-- Projects Grid -->
      <div class="row g-3 g-md-4 align-items-stretch">
        <div v-for="project in projects" :key="project.id" class="col-12 col-md-6 col-lg-4">
          <article class="projects-card h-100 p-3 p-sm-4 d-flex flex-column justify-content-between gap-4">
            <div>
              <!-- Card Header -->
              <div class="projects-card-header d-flex align-items-center justify-content-between gap-2 pb-3 mb-3">
                <div class="projects-icon-box d-inline-flex align-items-center justify-content-center flex-shrink-0">
                  <i class="bi" :class="project.icon"></i>
                </div>

                <span class="projects-type-badge">
                  {{ project.type }}
                </span>
              </div>

              <!-- Project Title & Description -->
              <h3 class="projects-card-title fw-bold mb-2">{{ project.title }}</h3>
              <p class="projects-desc mb-0">
                {{ project.description }}
              </p>
            </div>

            <div class="d-flex flex-column gap-3">
              <!-- Tech Chips -->
              <div class="d-flex flex-wrap gap-2">
                <span
                  v-for="tech in project.stack"
                  :key="tech.name"
                  class="projects-stack-chip d-inline-flex align-items-center gap-1"
                >
                  <i class="bi projects-stack-chip-icon" :class="tech.icon"></i>
                  <span>{{ tech.name }}</span>
                </span>
              </div>

              <!-- Project Actions -->
              <div class="projects-actions d-flex flex-wrap gap-2 pt-3">
                <template v-if="isDisabledProject(project)">
                  <button
                    type="button"
                    disabled
                    aria-disabled="true"
                    class="btn projects-btn-primary btn-sm px-3 fw-semibold d-inline-flex align-items-center gap-1"
                  >
                    <i class="bi bi-box-arrow-up-right"></i>
                    <span>Live Demo</span>
                  </button>

                  <button
                    type="button"
                    disabled
                    aria-disabled="true"
                    class="btn projects-btn-secondary btn-sm px-3 fw-semibold d-inline-flex align-items-center gap-1"
                  >
                    <i class="bi bi-code-slash"></i>
                    <span>Source Code</span>
                  </button>
                </template>

                <template v-else>
                  <a
                    :href="project.liveUrl"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="btn projects-btn-primary btn-sm px-3 fw-semibold d-inline-flex align-items-center gap-1"
                  >
                    <i class="bi bi-box-arrow-up-right"></i>
                    <span>Live Demo</span>
                  </a>

                  <a
                    :href="project.repoUrl"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="btn projects-btn-secondary btn-sm px-3 fw-semibold d-inline-flex align-items-center gap-1"
                  >
                    <i class="bi bi-code-slash"></i>
                    <span>Source Code</span>
                  </a>
                </template>
              </div>
            </div>
          </article>
        </div>
      </div>
    </div>
  </section>
  <!-- Projects Section End -->
</template>
