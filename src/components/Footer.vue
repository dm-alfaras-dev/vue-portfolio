<template>
  <footer id="footer" class="footer mt-auto" aria-label="Footer Navigation">
    <div class="container">
      <div class="row gy-4 align-items-start">
        <!-- Brand & Bio -->
        <div class="col-12 col-lg-5 text-center text-lg-start">
          <a href="#landing" class="footer-brand">
            <span class="footer-brand-mark">DM</span>
            <span>Dan Michael Alfaras</span>
          </a>
          <p class="footer-role">Full Stack Web Developer</p>
          <p class="footer-summary">
            Focused on clean architecture, responsive UI, and reliable end-to-end web development.
          </p>
        </div>

        <!-- Navigation -->
        <div class="col-12 col-sm-6 col-lg-4 text-center text-lg-start">
          <h2 class="footer-heading">Navigation</h2>
          <ul class="footer-nav-list">
            <li>
              <a href="#landing">
                <i class="bi bi-house"></i>
                <span>Home</span>
              </a>
            </li>
            <li>
              <a href="#about">
                <i class="bi bi-person"></i>
                <span>About</span>
              </a>
            </li>
            <li>
              <a href="#tools">
                <i class="bi bi-tools"></i>
                <span>Tools</span>
              </a>
            </li>
            <li>
              <a href="#projects">
                <i class="bi bi-folder2-open"></i>
                <span>Projects</span>
              </a>
            </li>
            <li>
              <a href="#contact">
                <i class="bi bi-envelope"></i>
                <span>Contact</span>
              </a>
            </li>
          </ul>
        </div>

        <!-- Social Links -->
        <div class="col-12 col-sm-6 col-lg-3 text-center text-lg-end">
          <h2 class="footer-heading">Connect</h2>
          <div class="footer-socials">
            <a
              href="https://www.linkedin.com/in/dm-alfaras/"
              target="_blank"
              rel="noopener noreferrer"
              class="footer-social-link"
            >
              <i class="bi bi-linkedin"></i>
              <span>LinkedIn</span>
              <i class="bi bi-arrow-up-right arrow-icon"></i>
            </a>
            <a
              href="https://github.com/dm-alfaras-dev"
              target="_blank"
              rel="noopener noreferrer"
              class="footer-social-link"
            >
              <i class="bi bi-github"></i>
              <span>GitHub</span>
              <i class="bi bi-arrow-up-right arrow-icon"></i>
            </a>
            <a href="mailto:your-email@gmail.com" class="footer-social-link">
              <i class="bi bi-envelope-fill"></i>
              <span>Gmail</span>
              <i class="bi bi-arrow-up-right arrow-icon"></i>
            </a>
          </div>
        </div>
      </div>

      <div class="footer-divider"></div>

      <div class="footer-bottom d-flex flex-column flex-md-row align-items-center justify-content-between gap-2">
        <p class="mb-0">&copy; 2026 Dan Michael Alfaras. All Rights Reserved.</p>
        <a href="#landing" class="back-to-top">
          <span>Back to top</span>
          <i class="bi bi-arrow-up"></i>
        </a>
      </div>
    </div>
  </footer>
</template>
