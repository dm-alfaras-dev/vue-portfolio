<template>
  <nav id="navbar" class="navbar navbar-expand-lg" aria-label="Main Navigation">
    <div class="container">
      <!-- Brand -->
      <a class="navbar-brand" href="#landing">
        <span class="brand-mark">DM</span>
        <span class="brand-name">Dan Michael</span>
        <span class="brand-dot" aria-hidden="true"></span>
      </a>

      <!-- Mobile Toggle (Bootstrap Icons) -->
      <button
        class="navbar-toggler"
        type="button"
        data-bs-toggle="collapse"
        data-bs-target="#navbarSupportedContent"
        aria-controls="navbarSupportedContent"
        aria-expanded="false"
        aria-label="Toggle navigation"
      >
        <i class="bi bi-list icon-open" aria-hidden="true"></i>
        <i class="bi bi-x-lg icon-close" aria-hidden="true"></i>
      </button>

      <!-- Navigation -->
      <div class="collapse navbar-collapse" id="navbarSupportedContent">
        <div class="nav-pill-group mx-lg-auto">
          <ul class="navbar-nav gap-1">
            <li class="nav-item">
              <a class="nav-link" aria-current="page" href="#landing">
                <i class="bi bi-house"></i>
                <span>Home</span>
              </a>
            </li>
            <li class="nav-item">
              <a class="nav-link" href="#about">
                <i class="bi bi-person"></i>
                <span>About</span>
              </a>
            </li>
            <li class="nav-item">
              <a class="nav-link" href="#tools">
                <i class="bi bi-tools"></i>
                <span>Tools</span>
              </a>
            </li>
            <li class="nav-item">
              <a class="nav-link" href="#projects">
                <i class="bi bi-folder2-open"></i>
                <span>Projects</span>
              </a>
            </li>
            <li class="nav-item">
              <a class="nav-link" href="#contact">
                <i class="bi bi-envelope"></i>
                <span>Contact</span>
              </a>
            </li>
          </ul>
        </div>

        <div class="navbar-cta">
          <a href="#contact" class="btn btn-contact">
            <span>Get in Touch</span>
            <i class="bi bi-arrow-up-right"></i>
          </a>
        </div>
      </div>
    </div>
  </nav>
</template>
