<template>
  <!-- Landing Section Start -->
  <section
    id="landing"
    class="landing-hero d-flex align-items-start align-items-lg-center py-4 py-lg-5"
    aria-label="Introduction"
  >
    <div class="container py-lg-3">
      <div class="row gy-4 gy-lg-5 align-items-center justify-content-between">
        <!-- Hero Text Column -->
        <div class="col-12 col-lg-7 order-2 order-lg-1 text-center text-lg-start">
          <div class="landing-eyebrow d-inline-flex align-items-center gap-2 mb-3">
            <span class="landing-eyebrow-dot" aria-hidden="true"></span>
            <i class="bi bi-terminal"></i>
            <span>HELLO, I'M</span>
          </div>

          <h1 class="landing-title fw-bold mb-2">Dan Michael <span class="landing-accent">Alfaras</span></h1>

          <h2 class="landing-role fw-semibold mb-3">Full Stack Web Developer</h2>

          <p class="landing-copy mb-3">
            Welcome to my portfolio! I build clean, responsive, and user-focused web applications with Vue.js, React,
            and dependable backend functionality.
          </p>

          <p class="landing-copy mb-4">
            I enjoy turning practical ideas into smooth digital products while continuously learning and improving my
            skills.
          </p>

          <!-- Highlight Strip -->
          <div class="row g-2 g-sm-3 mb-4 text-start">
            <div class="col-12 col-sm-4">
              <div class="landing-highlight-tile h-100">
                <i class="bi bi-layers landing-highlight-icon"></i>
                <div>
                  <span class="landing-highlight-label d-block">Core Stack</span>
                  <span class="landing-highlight-value">MEVN, React &amp; PHP/MySQL</span>
                </div>
              </div>
            </div>

            <div class="col-12 col-sm-4">
              <div class="landing-highlight-tile h-100">
                <i class="bi bi-mortarboard landing-highlight-icon"></i>
                <div>
                  <span class="landing-highlight-label d-block">Academic Standing</span>
                  <span class="landing-highlight-value">Magna Cum Laude</span>
                </div>
              </div>
            </div>

            <div class="col-12 col-sm-4">
              <div class="landing-highlight-tile h-100">
                <i class="bi bi-geo-alt landing-highlight-icon"></i>
                <div>
                  <span class="landing-highlight-label d-block">Based In</span>
                  <span class="landing-highlight-value">Taguig City, PH</span>
                </div>
              </div>
            </div>
          </div>

          <!-- Action Buttons -->
          <div class="d-flex flex-column flex-sm-row justify-content-center justify-content-lg-start gap-3">
            <a href="#projects" class="btn landing-btn-primary btn-lg px-4 fw-semibold">
              <span>View My Work</span>
              <i class="bi bi-arrow-right ms-2"></i>
            </a>

            <a href="#contact" class="btn landing-btn-secondary btn-lg px-4 fw-semibold">
              <i class="bi bi-envelope me-2"></i>
              <span>Contact Me</span>
            </a>
          </div>
        </div>

        <!-- Hero Visual Column -->
        <div class="col-12 col-lg-5 order-1 order-lg-2">
          <div class="landing-portrait-frame position-relative mx-auto">
            <div class="landing-portrait-backdrop" aria-hidden="true"></div>

            <div class="landing-portrait-card position-relative overflow-hidden">
              <img
                class="landing-portrait-img w-100 h-100 object-fit-cover object-top d-block"
                src="/images/me.jpeg"
                alt="Dan Michael Alfaras"
                fetchpriority="high"
              />

              <div class="landing-portrait-caption d-flex align-items-center justify-content-between">
                <span class="landing-status-pill d-inline-flex align-items-center gap-2">
                  <span class="landing-status-pulse" aria-hidden="true"></span>
                  <span>Available for Opportunities</span>
                </span>
                <i class="bi bi-code-slash text-white-50"></i>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
  <!-- Landing Section End -->
</template>
