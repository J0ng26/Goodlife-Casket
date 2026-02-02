<template>
  <v-app>
    <!-- Navigation Bar -->
    <v-app-bar color="#F5F5F5" elevation="1" height="65" app fixed class="custom-app-bar">
      <v-container class="d-flex align-center px-7" max-width="1200">
        <!-- Logo -->
        <div class="d-flex align-center">
          <v-icon size="55" color="primary" class="mr-3">
            <v-img src="@/assets/images/logo.png" alt="Goodlife Casket Factory"></v-img>
          </v-icon>
        </div>

        <v-spacer></v-spacer>
        <div class="d-none d-md-flex align-center">
          <v-btn variant="text" class="text-capitalize text-body-2 mx-2 nav-btn"
            :class="{ 'active-link': activeSection === 'home' }" @click="scrollToSection('home')">
            Home
          </v-btn>

              <v-btn variant="text" class="text-capitalize text-body-2 mx-2 nav-btn"
            :class="{ 'active-link': activeSection === 'about' }" @click="scrollToSection('about')">
            About
          </v-btn>


          <v-btn variant="text" class="text-capitalize text-body-2 mx-2 nav-btn"
            :class="{ 'active-link': activeSection === 'services' }" @click="scrollToSection('services')">
            Services
          </v-btn>

          <v-btn variant="text" class="text-capitalize text-body-2 mx-2 nav-btn"
            :class="{ 'active-link': activeSection === 'features' }" @click="scrollToSection('features')">
            Features
          </v-btn>

          <v-btn variant="text" class="text-capitalize text-body-2 mx-2 nav-btn"
            :class="{ 'active-link': activeSection === 'contact' }" @click="scrollToSection('contact')">
            Contact us
          </v-btn>

          <v-btn variant="outlined" color="primary" class="text-capitalize ml-4 login-btn" size="small">
            <v-icon start>mdi-login</v-icon>
            LOG IN
          </v-btn>
        </div>

        <!-- Mobile Menu Button -->
        <v-app-bar-nav-icon class="d-md-none" @click="drawer = !drawer"></v-app-bar-nav-icon>
      </v-container>
    </v-app-bar>

    <v-navigation-drawer v-model="drawer" temporary location="right" style="
        position: fixed;
        top: 65px;
        height: calc(100% - 65px);
        z-index: 3000;
      ">
      <v-list nav dense>
        <v-list-item title="Home" @click="scrollToSection('home')"></v-list-item>
        <v-list-item title="About" @click="scrollToSection('about')"></v-list-item>
        <v-list-item title="Services" @click="scrollToSection('services')"></v-list-item>
        <v-list-item title="Features" @click="scrollToSection('features')"></v-list-item>
        <v-list-item title="Contact" @click="scrollToSection('contact')"></v-list-item>
      </v-list>
    </v-navigation-drawer>

    <!-- Main Content -->
    <v-main>
      <div id="home" class="banner-container">
        <v-parallax :src="bannerImage" height="600" class="banner-background"></v-parallax>
        <div class="banner-content" data-aos="fade-up">
          <v-container max-width="1200" class="fill-height">
            <v-row align="center" class="fill-height">
              <v-col cols="12" md="8">
                <h1 class="text-h2 font-weight-bold text-white mb-4">
                  Goodlife Casket<br />
                  <span class="text-primary-lighten-1">Factory</span>
                </h1>

                <p class="text-h6 text-white mb-8">
                  A reliable and efficient casket management system designed
                  <br />
                  to simplify operations and inventory control.
                </p>

                <div class="d-flex flex-wrap gap-4">
                  <v-btn color="#F5F5F5" class="text-capitalize px-8" elevation="2">
                    <p style="color: #4a4561">Explore System</p>
                  </v-btn>
                </div>
              </v-col>
            </v-row>
          </v-container>
        </div>
      </div>

     <!-- About Section -->
<v-container
  id="about"
  max-width="1200"
  class="py-16 d-flex flex-column align-center justify-center text-center"
  data-aos="fade-up"
>
  <!-- Title -->
  <v-row class="justify-center mb-10">
    <v-col cols="12">
      <h2 class="section-title mb-3">What is Goodlife Casket Factory?</h2>
    </v-col>
  </v-row>

  <!-- Cards -->
  <v-row
    class="d-flex justify-center align-center text-center"
    align="stretch"
  >
    <!-- Who We Are -->
    <v-col cols="12" md="4" class="d-flex justify-center" data-aos="fade-right">
      <v-card class="pa-6 text-center" elevation="2" rounded="xl">
        <h3 class="text-h5 font-weight-bold mb-3 section-title">Who We Are</h3>
        <p class="text-body-1 section-subtitle">
          Goodlife Casket Factory is a professional casket manufacturing
          company dedicated to producing high-quality caskets with dignity
          and craftsmanship. We serve funeral homes, families, and service
          providers with premium products and reliable service.
        </p>
      </v-card>
    </v-col>

    <!-- Our Mission -->
    <v-col cols="12" md="4" class="d-flex justify-center" data-aos="fade-up">
      <v-card class="pa-6 text-center" elevation="2" rounded="xl">
        <h3 class="text-h5 font-weight-bold mb-3 section-title">Our Mission</h3>
        <p class="text-body-1 section-subtitle">
          To provide families with dignified, beautiful caskets while
          maintaining the highest standards of quality and service. We believe
          in honoring every life with products that reflect care, respect,
          and excellence.
        </p>
      </v-card>
    </v-col>

    <!-- Why This System -->
    <v-col cols="12" md="4" class="d-flex justify-center" data-aos="fade-left">
      <v-card class="pa-6 text-center" elevation="2" rounded="xl">
        <h3 class="text-h5 font-weight-bold mb-3 section-title">Why This System?</h3>
        <p class="text-body-1 section-subtitle">
          As our factory grew, managing orders, production, and inventory
          became increasingly complex. We built this comprehensive management
          system to streamline operations, ensure quality control, and provide
          transparency from order to delivery.
        </p>
      </v-card>
    </v-col>
  </v-row>
</v-container>


      <v-container id="services" max-width="1200" class="pa-10" data-aos="fade-up">
        <v-row class="text-center mb-10">
          <v-col cols="12">
            <h2 class="section-title mb-3">Our Services</h2>
            <p class="section-subtitle">
              Comprehensive solutions designed to meet the unique needs of
               and casket suppliers.
            </p>
          </v-col>
        </v-row>

        <v-row class="d-flex justify-center g-6" align="stretch">
          <!-- Inventory Management -->
          <v-col cols="12" md="4" class="d-flex" data-aos="fade-right">
            <v-card class="service-card pa-6 text-center" elevation="2">
              <v-avatar size="60" class="mb-4" color="primary-lighten-5">
                <v-icon size="32" color="primary">mdi-cube-outline</v-icon>
              </v-avatar>
              <h3 class="service-title mb-2">Inventory Management</h3>
              <p class="service-text">
                Track and manage casket inventory with real-time updates
                and automated alerts.
              </p>
            </v-card>
          </v-col>

          <!-- Order Processing -->
          <v-col cols="12" md="4" class="d-flex" data-aos="fade-up">
            <v-card class="service-card pa-6 text-center" elevation="2">
              <v-avatar size="60" class="mb-4" color="primary-lighten-5">
                <v-icon size="32" color="primary">mdi-clipboard-list-outline</v-icon>
              </v-avatar>
              <h3 class="service-title mb-2">Order Processing</h3>
              <p class="service-text">
                Streamline order workflows from initial request to final
                delivery with complete documentation.
              </p>
            </v-card>
          </v-col>

          <!-- Analytics & Reports -->
          <v-col cols="12" md="4" class="d-flex" data-aos="fade-left">
            <v-card class="service-card pa-6 text-center" elevation="2">
              <v-avatar size="60" class="mb-4" color="primary-lighten-5">
                <v-icon size="32" color="primary">mdi-chart-line</v-icon>
              </v-avatar>
              <h3 class="service-title mb-2">Analytics & Reports</h3>
              <p class="service-text">
                Gain insights into inventory trends, sales patterns, and
                operational efficiency.
              </p>
            </v-card>
          </v-col>
        </v-row>
      </v-container>

      <!-- Stats Section -->
      <v-container fluid class="py-12 stats-section" data-aos="fade-up">
        <v-row justify="center" class="text-center text-white">
          <v-col cols="12" md="3">
            <div class="stat-item">
              <v-avatar size="70" class="mb-4" color="white" variant="tonal">
                <v-icon size="40">mdi-warehouse</v-icon>
              </v-avatar>
              <h2 class="text-h6 font-weight-bold mb-2">Inventory Updates</h2>
            </div>
          </v-col>


          <v-col cols="12" md="3">
            <div class="stat-item">
              <v-avatar size="70" class="mb-4" color="white" variant="tonal">
                <v-icon size="40">mdi-trending-up</v-icon>
              </v-avatar>
              <h2 class="text-h6 font-weight-bold mb-2">Uptime Guaranteed</h2>
            </div>
          </v-col>

          <v-col cols="12" md="3">
            <div class="stat-item">
              <v-avatar size="70" class="mb-4" color="white" variant="tonal">
                <v-icon size="40">mdi-cog-outline</v-icon>
              </v-avatar>
              <h2 class="text-h6 font-weight-bold mb-2">Production Tracking</h2>
            </div>
          </v-col>
        </v-row>
      </v-container>

      <!-- Features Section -->

      <v-container fluid class="py-16 features-section">
        <v-container id="features" max-width="1200">
          <v-row align="center" justify="space-between">
            <!-- Left Column (Text) -->
            <v-col cols="12" md="6" data-aos="slide-right">
              <h2 class="text-h4 font-weight-bold mb-4 section-title">
                Powerful Dashboard, Simple Interface
              </h2>

              <p class="text-body-1 mb-6 section-subtitle">
               Get complete visibility into your operations with intuitive charts, 
               real-time data, and actionable insights.
              </p>

              <!-- Features Checklist -->
              <v-list density="compact" class="pa-0 bg-colorss">
                <v-list-item v-for="(feature, index) in features" :key="index" class="px-0">
                  <template #prepend>
                    <v-icon color="success" class="me-3">mdi-check-circle</v-icon>
                  </template>
                  <v-list-item-title class="text-body-1 section-subtitle">{{
                    feature
                    }}</v-list-item-title>
                </v-list-item>
              </v-list>
            </v-col>

            <!-- Right Column (Image) -->
            <v-col cols="12" md="5" class="d-flex justify-center" data-aos="slide-left">
              <v-img src="@/assets/images/chart.png" alt="Business Management System" max-width="600" height="300px"
                class="rounded-xl elevation-3 bounce-animation" contain></v-img>
            </v-col>
          </v-row>
        </v-container>
      </v-container>

      <v-container max-width="1200" class="pa-10">
        <v-row class="text-center mb-10" data-aos="fade-up">
          <v-col cols="12">
            <h2 class="section-title mb-3">The Smart Choice for Casket Production Efficiency</h2>
            <p class="section-subtitle">
              Transform manufacturing operations with measurable improvements in efficiency, quality,
             and profitability. Here's what you can expect.
            </p>
          </v-col>
        </v-row>

        <v-row class="d-flex justify-center g-6" align="stretch">
          <!-- Inventory Management -->
          <v-col cols="12" md="4" class="d-flex" data-aos="fade-right">
            <v-card class="service-card pa-6 text-center" elevation="2">
              <v-avatar size="60" class="mb-4" color="primary-lighten-5">
                <v-icon size="32" color="primary">mdi-chart-line</v-icon>
              </v-avatar>
              <h3 class="service-title mb-2">Increase Efficiency by 40%</h3>
              <p class="service-text">
                Eliminate manual processes and paperwork. Automated workflows reduce 
                production time and minimize errors across all departments.
              </p>
            </v-card>
          </v-col>

          <!-- Order Processing -->
          <v-col cols="12" md="4" class="d-flex" data-aos="fade-up">
            <v-card class="service-card pa-6 text-center" elevation="2">
              <v-avatar size="60" class="mb-4" color="primary-lighten-5">
                <v-icon size="32" color="primary">mdi-clock-outline</v-icon>
              </v-avatar>
              <h3 class="service-title mb-2">Save 10+ Hours Weekly</h3>
              <p class="service-text">
                Stop chasing down production status and inventory counts. Real-time
                 dashboards give instant visibility into all operations.
              </p>
            </v-card>
          </v-col>

          <!-- Analytics & Reports -->
          <v-col cols="12" md="4" class="d-flex" data-aos="fade-left">
            <v-card class="service-card pa-6 text-center" elevation="2">
              <v-avatar size="60" class="mb-4" color="primary-lighten-5">
                <v-icon size="32" color="primary">mdi-currency-usd</v-icon>
              </v-avatar>
              <h3 class="service-title mb-2">Reduce Material Waste</h3>
              <p class="service-text">
              Precise inventory tracking and usage reports help identify waste patterns and optimize 
              material ordering to cut costs.
              </p>
            </v-card>
          </v-col>

          <!-- Analytics & Reports -->
          <v-col cols="12" md="4" class="d-flex" data-aos="fade-right">
            <v-card class="service-card pa-6 text-center" elevation="2">
              <v-avatar size="60" class="mb-4" color="primary-lighten-5">
                <v-icon size="32" color="primary">mdi-account-group</v-icon>
              </v-avatar>
              <h3 class="service-title mb-2">Improve Team Coordination</h3>
              <p class="service-text">
                Keep sales, production, and delivery teams synchronized. Everyone 
                works from the same real-time information.
              </p>
            </v-card>
          </v-col>

          <!-- Analytics & Reports -->
          <v-col cols="12" md="4" class="d-flex" data-aos="fade-up">
            <v-card class="service-card pa-6 text-center" elevation="2">
              <v-avatar size="60" class="mb-4" color="primary-lighten-5">
                <v-icon size="32" color="primary">mdi-poll</v-icon>
              </v-avatar>
              <h3 class="service-title mb-2">Data-Driven Decisions</h3>
              <p class="service-text">
                Access detailed analytics on production speed, material costs, sales trends,
                 and profitability by casket type or time period.
              </p>
            </v-card>
          </v-col>

          <!-- Analytics & Reports -->
          <v-col cols="12" md="4" class="d-flex" data-aos="fade-left">
            <v-card class="service-card pa-6 text-center" elevation="2">
              <v-avatar size="60" class="mb-4" color="primary-lighten-5">
                <v-icon size="32" color="primary"> mdi-shield-outline</v-icon>
              </v-avatar>
              <h3 class="service-title mb-2">Maintain Quality Standards</h3>
              <p class="service-text">
                Built-in quality checkpoints ensure every casket meets your standards. 
                Complete documentation for compliance and client confidence.
              </p>
            </v-card>
          </v-col>
        </v-row>
      </v-container>

     <!-- Contact CTA Section -->
<v-container
  id="contact"
  fluid
  class="py-16 contact-cta text-center"
  style="background: linear-gradient(135deg, #4a4561); color: white"
>
  <v-row justify="center" data-aos="fade-up">
    <v-col cols="12" md="8">
      <h2 class="text-h3 font-weight-bold mb-4">Ready to Get Started?</h2>
      <p class="text-h6 mb-10">
        Transform your casket management operations today. Contact us to
        schedule a personalized demo.
      </p>
    </v-col>
  </v-row>

  <!-- Centered Contact Form -->
  <v-row justify="center" data-aos="fade-up">
    <v-col cols="12" md="6" lg="5">
      <v-card color="transparent" flat>
        <v-form>
          <v-text-field
            label="Full Name"
            outlined
            dense
            color="white"
            class="mb-4"
            hide-details
          ></v-text-field>

          <v-text-field
            label="Email Address"
            outlined
            dense
            color="white"
            class="mb-4"
            hide-details
          ></v-text-field>

          <v-textarea
            label="Message"
            outlined
            color="white"
            rows="4"
            auto-grow
            hide-details
          ></v-textarea>

          <v-btn
            color="white"
            class="mt-6 text-primary font-weight-medium px-10 py-4 rounded-pill elevation-3"
            type="submit"
          >
            Submit
          </v-btn>
        </v-form>
      </v-card>
    </v-col>
  </v-row>
</v-container>




     <!-- Footer Section -->
<v-footer color="#4b2d68" class="text-white pt-10 pb-6" padless>
  <v-container>
    <v-row>
      <!-- Logo & Description -->
      <v-col cols="12" md="4" class="mb-6 mb-md-0">
        <div class="d-flex align-center mb-3">
          <v-img
            src="@/assets/images/logo.png"
            alt="Goodlife Logo"
            max-width="60"
            class="me-3 rounded"
            contain
          ></v-img>

          <div>
            <h3 class="text-h6 font-weight-bold mb-1">
              Goodlife Casket Factory
            </h3>
            <span class="text-body-2">Management System</span>
          </div>
        </div>

        <p class="text-body-2">
          Professional casket manufacturing and inventory management
          system, delivering excellence with dignity.
        </p>
      </v-col>

      <!-- Quick Links -->
      <v-col cols="6" md="4">
        <h4 class="text-subtitle-1 font-weight-bold mb-3">Quick Links</h4>
        <ul class="list-none pa-0">
          <li class="mb-2">
            <a href="/" class="text-white text-decoration-none">Home</a>
          </li>
          <li class="mb-2">
            <a href="/features" class="text-white text-decoration-none">Features</a>
          </li>
          <li class="mb-2">
            <a href="/system" class="text-white text-decoration-none">System</a>
          </li>
          <li>
            <a href="/contact" class="text-white text-decoration-none">Contact</a>
          </li>
        </ul>
      </v-col>

      <!-- Contact Info -->
      <v-col cols="12" md="4">
        <h4 class="text-subtitle-1 font-weight-bold mb-3">Contact Us</h4>
        <div class="d-flex align-center mb-2">
          <v-icon class="me-2">mdi-email-outline</v-icon>
          <span>goodlifecasket@gmail.com</span>
        </div>
        <div class="d-flex align-center mb-2">
          <v-icon class="me-2">mdi-phone</v-icon>
          <span>(082) 333 1809</span>
        </div>
        <div class="d-flex align-center">
          <v-icon class="me-2">mdi-map-marker-outline</v-icon>
          <span>Goodlife Bldg., National Hi-Way, San Jose, Digos City</span>
        </div>
      </v-col>
    </v-row>

    <!-- Divider -->
    <v-divider class="my-6" color="white" opacity="0.3"></v-divider>

    <!-- Footer Bottom -->
    <div class="text-center text-body-2">
      © 2025 Goodlife Casket Factory. All rights reserved.
    </div>
  </v-container>
</v-footer>

    </v-main>
  </v-app>
</template>
<script setup>
import { ref, onMounted, onUnmounted, watch, nextTick } from "vue";
import { useRoute, useRouter } from "vue-router";
import bannerImage from "@/assets/images/CasketHome.jpg";
import AOS from "aos";
import "aos/dist/aos.css";

const route = useRoute();
const router = useRouter();

// --- Scrollspy + Navigation ---
const activeSection = ref("home");
const drawer = ref(false);
const sections = ["home", "about", "services", "features", "contact"];

// ✅ Smooth scroll helper
const smoothScrollTo = (targetY, duration = 800) => {
  const startY = window.scrollY;
  const diff = targetY - startY;
  let startTime;

  const step = (timestamp) => {
    if (!startTime) startTime = timestamp;
    const time = timestamp - startTime;
    const percent = Math.min(time / duration, 1);
    // easeInOutCubic for smooth effect
    const easing =
      percent < 0.5
        ? 4 * percent * percent * percent
        : 1 - Math.pow(-2 * percent + 2, 3) / 2;

    window.scrollTo(0, startY + diff * easing);

    if (time < duration) {
      requestAnimationFrame(step);
    }
  };

  requestAnimationFrame(step);
};

// ✅ Scroll to section with offset
const scrollToSection = (id) => {
  const section = document.getElementById(id);
  if (section) {
    drawer.value = false; // close mobile drawer if open
    const yOffset = -120; // adjust for navbar height
    const y = section.getBoundingClientRect().top + window.scrollY + yOffset;
    smoothScrollTo(y); // use the smooth function
  }
};

// ✅ Scrollspy tracking
const handleScroll = () => {
  let current = "";
  sections.forEach((id) => {
    const section = document.getElementById(id);
    if (section) {
      const sectionTop = section.offsetTop - 160;
      if (window.scrollY >= sectionTop) {
        current = id;
      }
    }
  });
  if (current) activeSection.value = current;
};

// --- Features list ---
const features = [
  "Sales Analytics",
  "Production Overview",
  "Inventory Management",
  "Quality Control"
];

// --- Lifecycle hooks ---
onMounted(() => {
  // Initialize AOS
  AOS.init({
    duration: 1500,
    once: false,
    mirror: true,
    offset: 120,
  });

  // Add scrollspy listener
  window.addEventListener("scroll", handleScroll);
});

onUnmounted(() => {
  window.removeEventListener("scroll", handleScroll);
});

// Re-initialize AOS when route changes
watch(route, async () => {
  await nextTick();
  AOS.refresh();
});
</script>

<style scoped>
@import "@/styles/style.css";
</style>
