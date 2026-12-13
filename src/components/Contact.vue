<script setup>
import { ref, onMounted, onBeforeUnmount } from "vue";
import { Notyf } from "notyf";
import axios from "axios";
import "notyf/notyf.min.css";

const notyf = new Notyf();
const WEB3FORM_ACCESS_KEY = "d5770afc-3565-49ea-a740-41f304c6aabc";
const SITE_KEY = "6LfbukYuAAAAAHe4wx9jpjoD2lygejB-IDsGPDL9";

const first_name = ref("");
const last_name = ref("");
const email = ref("");
const phone = ref("");
const subject = ref("");
const company = ref("");
const message = ref("");
const isLoading = ref(false);

const recaptchaContainer = ref(null);
const recaptchaWidgetId = ref(null);
const recaptchaToken = ref("");
let recaptchaInterval = null;

// Callback called by reCAPTCHA when successful
function onRecaptchaSuccess(token) {
  recaptchaToken.value = token;
}

// Callback when expired
function onRecaptchaExpired() {
  recaptchaToken.value = "";
}

// Function to render the reCAPTCHA widget
function renderRecaptcha() {
  if (!window.grecaptcha) {
    console.error("reCAPTCHA not loaded");
    return;
  }

  recaptchaWidgetId.value = window.grecaptcha.render(recaptchaContainer.value, {
    sitekey: SITE_KEY,
    size: "normal",
    callback: onRecaptchaSuccess,
    "expired-callback": onRecaptchaExpired,
  });
}

// Function to reset reCAPTCHA
function resetRecaptcha() {
  if (recaptchaWidgetId.value !== null && window.grecaptcha) {
    window.grecaptcha.reset(recaptchaWidgetId.value);
    recaptchaToken.value = "";
  }
}

const submitForm = async () => {
  if (!recaptchaToken.value) {
    notyf.error("Please verify that you are not a robot.");
    return;
  }

  isLoading.value = true;

  try {
    const response = await axios.post(
      "https://api.web3forms.com/submit",
      {
        access_key: WEB3FORM_ACCESS_KEY,
        first_name: first_name.value,
        last_name: last_name.value,
        email: email.value,
        phone: phone.value,
        subject: subject.value,
        company: company.value,
        message: message.value,
      },
      {
        headers: {
          "Content-Type": "application/json",
          Accept: "application/json",
        },
      },
    );

    const result = response.data;

    if (result.success) {
      notyf.success("Message Sent!");
      first_name.value = "";
      last_name.value = "";
      email.value = "";
      phone.value = "";
      subject.value = "";
      company.value = "";
      message.value = "";
      resetRecaptcha();
    }
  } catch (e) {
    notyf.error("Failed to send email!");
  } finally {
    isLoading.value = false;
  }
};

onMounted(() => {
  recaptchaInterval = setInterval(() => {
    if (window.grecaptcha && window.grecaptcha.render) {
      renderRecaptcha();
      clearInterval(recaptchaInterval);
    }
  }, 100);
});

onBeforeUnmount(() => {
  if (recaptchaInterval) {
    clearInterval(recaptchaInterval);
  }
});
</script>

<template>
  <!-- Contact Section Start -->
  <section
    id="contact"
    class="contact-section d-flex align-items-start align-items-lg-center py-4 py-lg-5"
    aria-label="Contact Me"
  >
    <div class="container py-lg-3">
      <!-- Section Header -->
      <div class="text-center mx-auto mb-4 mb-md-5 contact-header">
        <div class="contact-eyebrow d-inline-flex align-items-center gap-2 mb-3">
          <span class="contact-eyebrow-dot" aria-hidden="true"></span>
          <i class="bi bi-envelope"></i>
          <span>CONTACT</span>
        </div>

        <h2 class="contact-title fw-bold mb-2">Get in <span class="contact-accent">Touch</span></h2>

        <p class="contact-subtitle mb-0">
          Have a project, role opportunity, or question? Send a message and I will get back to you.
        </p>
      </div>

      <!-- Contact Form Card -->
      <div class="row justify-content-center">
        <div class="col-12 col-lg-9 col-xl-8">
          <div class="contact-card p-3 p-sm-4 p-md-5">
            <div
              class="contact-card-top d-flex align-items-center justify-content-between gap-3 pb-3 pb-md-4 mb-3 mb-md-4"
            >
              <div class="d-flex align-items-center gap-3">
                <span class="contact-icon-box d-inline-flex align-items-center justify-content-center flex-shrink-0">
                  <i class="bi bi-send-check"></i>
                </span>
                <div>
                  <h3 class="contact-card-title fw-bold mb-1">Send a Direct Message</h3>
                  <p class="contact-card-note mb-0">Fields marked as required help me respond with full context.</p>
                </div>
              </div>
              <span class="contact-status d-none d-sm-inline-flex align-items-center gap-2">
                <span class="contact-status-dot" aria-hidden="true"></span>
                <span>Open</span>
              </span>
            </div>

            <form @submit.prevent="submitForm">
              <!-- First Name & Last Name -->
              <div class="row g-3 mb-3">
                <div class="col-12 col-md-6">
                  <label for="first-name" class="form-label contact-label">First Name</label>
                  <input
                    type="text"
                    class="form-control form-control-lg contact-input"
                    id="first-name"
                    name="first_name"
                    placeholder="Enter your first name"
                    required
                    v-model="first_name"
                  />
                </div>
                <div class="col-12 col-md-6">
                  <label for="last-name" class="form-label contact-label">Last Name</label>
                  <input
                    type="text"
                    class="form-control form-control-lg contact-input"
                    id="last-name"
                    name="last_name"
                    placeholder="Enter your last name"
                    required
                    v-model="last_name"
                  />
                </div>
              </div>

              <!-- Email & Phone -->
              <div class="row g-3 mb-3">
                <div class="col-12 col-md-6">
                  <label for="email" class="form-label contact-label">Email</label>
                  <input
                    type="email"
                    class="form-control form-control-lg contact-input"
                    id="email"
                    name="email"
                    placeholder="email@example.com"
                    required
                    v-model="email"
                  />
                </div>
                <div class="col-12 col-md-6">
                  <label for="phone" class="form-label contact-label">Phone Number</label>
                  <input
                    type="tel"
                    class="form-control form-control-lg contact-input"
                    id="phone"
                    name="phone"
                    placeholder="09123456789"
                    required
                    v-model="phone"
                  />
                </div>
              </div>

              <!-- Subject & Company -->
              <div class="row g-3 mb-3">
                <div class="col-12 col-md-6">
                  <label for="subject" class="form-label contact-label">Subject</label>
                  <input
                    type="text"
                    class="form-control form-control-lg contact-input"
                    id="subject"
                    name="subject"
                    placeholder="What is this about?"
                    required
                    v-model="subject"
                  />
                </div>
                <div class="col-12 col-md-6">
                  <label for="company" class="form-label contact-label">
                    Company / Organization
                    <span class="contact-optional">(Optional)</span>
                  </label>
                  <input
                    type="text"
                    class="form-control form-control-lg contact-input"
                    id="company"
                    name="company"
                    placeholder="Company name"
                    v-model="company"
                  />
                </div>
              </div>

              <!-- Message -->
              <div class="mb-4">
                <label for="message" class="form-label contact-label">Message</label>
                <textarea
                  class="form-control form-control-lg contact-input contact-textarea"
                  id="message"
                  name="message"
                  rows="5"
                  placeholder="Enter your message"
                  required
                  v-model="message"
                ></textarea>
              </div>

              <!-- reCAPTCHA Widget -->
              <div class="d-flex justify-content-center mb-4">
                <div class="contact-recaptcha-box p-2" ref="recaptchaContainer"></div>
              </div>

              <!-- Submit Button -->
              <button
                type="submit"
                class="btn contact-submit-btn btn-lg w-100 fw-semibold d-inline-flex align-items-center justify-content-center gap-2"
                :disabled="isLoading"
              >
                <span v-if="isLoading" class="spinner-border spinner-border-sm" role="status" aria-hidden="true"></span>
                <i v-else class="bi bi-send"></i>
                <span>{{ isLoading ? "Sending..." : "Submit" }}</span>
              </button>
            </form>
          </div>
        </div>
      </div>
    </div>
  </section>
  <!-- Contact Section End -->
</template>
