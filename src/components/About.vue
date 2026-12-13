<script setup>
import { aboutContent } from "../data/about";
</script>

<template>
  <!-- About Section Start -->
  <section
    :id="aboutContent.section.id"
    class="about-section d-flex align-items-start align-items-lg-center py-4 py-lg-5"
    aria-label="About Me"
  >
    <div class="container py-lg-3">
      <!-- Section Header -->
      <div class="text-center mx-auto mb-4 mb-md-5 about-header">
        <div class="about-eyebrow d-inline-flex align-items-center gap-2 mb-3">
          <span class="about-eyebrow-dot" aria-hidden="true"></span>
          <i class="bi" :class="aboutContent.section.badge.icon"></i>
          <span>{{ aboutContent.section.badge.text }}</span>
        </div>

        <h2 class="about-title fw-bold mb-2">
          {{ aboutContent.section.title.lead }}
          <span class="about-accent">{{ aboutContent.section.title.accent }}</span>
        </h2>

        <p class="about-subtitle mb-0">
          {{ aboutContent.section.description }}
        </p>
      </div>

      <!-- Main Grid -->
      <div class="row g-3 g-md-4 align-items-stretch">
        <!-- Identity & Bio Card -->
        <div class="col-12 col-lg-7">
          <div class="about-panel about-panel--elevated h-100 p-3 p-sm-4 p-md-5 d-flex flex-column">
            <div
              class="about-identity-header d-flex flex-column flex-sm-row align-items-sm-center gap-3 pb-3 pb-md-4 mb-3 mb-md-4"
            >
              <div class="about-identity-avatar d-inline-flex align-items-center justify-content-center flex-shrink-0">
                <i class="bi" :class="aboutContent.identity.avatarIcon"></i>
              </div>

              <div class="flex-grow-1">
                <h3 class="about-identity-name fw-bold mb-1">{{ aboutContent.identity.fullName }}</h3>
                <p class="about-identity-role fw-semibold mb-1">{{ aboutContent.identity.headline }}</p>
                <p class="about-identity-location mb-0 d-inline-flex align-items-center gap-1">
                  <i class="bi bi-geo-alt"></i>
                  <span>{{ aboutContent.identity.location }}</span>
                </p>
              </div>

              <span class="about-identity-tag d-none d-sm-inline-flex align-items-center gap-2">
                <span class="about-tag-dot" aria-hidden="true"></span>
                <span>Profile</span>
              </span>
            </div>

            <div class="d-flex flex-column gap-3">
              <p v-for="(paragraph, index) in aboutContent.identity.bio" :key="index" class="about-bio-copy mb-0">
                {{ paragraph }}
              </p>
            </div>
          </div>
        </div>

        <!-- Key Metrics Column -->
        <div class="col-12 col-lg-5">
          <div class="d-flex flex-column gap-3 h-100">
            <div
              v-for="metric in aboutContent.metrics"
              :key="metric.id"
              class="about-metric-tile flex-fill p-3 p-sm-4 d-flex align-items-center gap-3"
            >
              <div class="about-metric-icon-box d-inline-flex align-items-center justify-content-center flex-shrink-0">
                <i class="bi" :class="metric.icon"></i>
              </div>

              <div class="min-w-0">
                <div class="about-metric-value fw-bold mb-1">{{ metric.value }}</div>
                <div class="about-metric-label fw-medium">{{ metric.label }}</div>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- Milestones Row -->
      <div class="row g-3 g-md-4 mt-1">
        <div v-for="item in aboutContent.milestones" :key="item.id" class="col-12 col-md-4">
          <div class="about-milestone-card h-100 p-3 p-sm-4 d-flex flex-column">
            <div class="d-flex align-items-center justify-content-between flex-wrap gap-2 mb-3">
              <span class="about-milestone-badge d-inline-flex align-items-center gap-1">
                <i class="bi" :class="item.icon"></i>
                <span>{{ item.category }}</span>
              </span>

              <span class="about-milestone-period">{{ item.period }}</span>
            </div>

            <h3 class="about-milestone-title fw-bold mb-1">{{ item.title }}</h3>
            <p class="about-milestone-org mb-0">{{ item.organization }}</p>
          </div>
        </div>
      </div>
    </div>
  </section>
  <!-- About Section End -->
</template>
