<script setup>
import { ref, onMounted, onUnmounted } from "vue";

const isScrolled = ref(false);

const formName = ref("");
const formEmail = ref("");
const formMessage = ref("");

const sendEmail = () => {
  const subject = encodeURIComponent(
    `New message from ${formName.value || "a visitor"}`,
  );
  const body = encodeURIComponent(
    `Name: ${formName.value}\nEmail: ${formEmail.value}\n\nMessage:\n${formMessage.value}`,
  );
  window.location.href = `mailto:farhan.ramadhan@example.com?subject=${subject}&body=${body}`;

  // Optional: clear form after sending
  formName.value = "";
  formEmail.value = "";
  formMessage.value = "";
};

const handleScroll = () => {
  isScrolled.value = window.scrollY > 50;
};

const setupIntersectionObserver = () => {
  const fadeElements = document.querySelectorAll(".fade-in-up");
  const appearOptions = {
    threshold: 0.15,
    rootMargin: "0px 0px -50px 0px",
  };

  const appearOnScroll = new IntersectionObserver((entries, observer) => {
    entries.forEach((entry) => {
      if (entry.isIntersecting) {
        entry.target.classList.add("appear");
        observer.unobserve(entry.target);
      }
    });
  }, appearOptions);

  fadeElements.forEach((el) => {
    appearOnScroll.observe(el);
  });
};

const setupSmoothScrolling = () => {
  document.querySelectorAll('a[href^="#"]').forEach((anchor) => {
    anchor.addEventListener("click", function (e) {
      const targetId = this.getAttribute("href");
      if (targetId === "#") return;

      const targetElement = document.querySelector(targetId);
      if (targetElement) {
        e.preventDefault();
        targetElement.scrollIntoView({
          behavior: "smooth",
        });
      }
    });
  });
};

onMounted(() => {
  window.addEventListener("scroll", handleScroll);
  handleScroll(); // Initial check
  setupIntersectionObserver();
  setupSmoothScrolling();
});

onUnmounted(() => {
  window.removeEventListener("scroll", handleScroll);
});
</script>

<template>
  <nav class="navbar" :class="{ scrolled: isScrolled }">
    <div class="container nav-content">
      <a href="#" class="logo">FR.</a>
      <div class="nav-links">
        <a href="#about">About</a>
        <a href="#experience">Experience</a>
        <a href="#projects">Projects</a>
        <a href="#contact">Contact</a>
      </div>
      <a
        href="https://drive.google.com/file/d/1O3K334UhfEOGxKWYMK5GGp405sX7Tlqh/view?usp=sharing"
        target="_blank"
        download="Farhan_Ramadhan_Resume.pdf"
        class="btn btn-outline"
        id="resume-btn"
        >Download Resume</a
      >
    </div>
  </nav>

  <main>
    <section class="hero" id="home">
      <div class="container hero-content">
        <div class="hero-text fade-in-up">
          <p class="greeting">Hi, I'm</p>
          <h1 class="name">Farhan Ramadhan</h1>
          <h2 class="title">Software Developer</h2>
          <p class="bio">
            Fullstack developer crafting scalable, high-performance web
            applications—from intuitive frontend experiences to robust backend
            systems.
          </p>
          <div class="hero-actions">
            <a href="#projects" class="btn btn-primary">View My Work</a>
            <a href="#contact" class="btn btn-secondary">Get In Touch</a>
          </div>
        </div>
      </div>
    </section>

    <section class="about" id="about">
      <div class="container">
        <div class="about-grid fade-in-up">
          <div class="about-text">
            <h2 class="section-title fade-in-up">About Me</h2>
            <p>
              I am an experienced Software Developer with a robust focus on Web
              Development. I am proficient in engineering both scalable backend
              systems and intuitive, dynamic frontend interfaces.
            </p>
            <p>
              My passion lies in solving complex problems through elegant code
              and delivering seamless user experiences from database to browser.
            </p>
          </div>
          <div class="skills-box">
            <h3>Tech Stack & Skills</h3>
            <div class="skill-category">
              <h4>Languages</h4>
              <div class="skill-tags">
                <span>Python</span><span>TypeScript</span><span>PHP</span>
                <span>JavaScript</span><span>Java</span><span>Solidity</span>
              </div>
            </div>
            <div class="skill-category">
              <h4>Frameworks</h4>
              <div class="skill-tags">
                <span>Laravel</span><span>Vue.js</span><span>Next.js</span>
              </div>
            </div>
            <div class="skill-category">
              <h4>Databases & Tools</h4>
              <div class="skill-tags">
                <span>MySQL</span><span>PostgreSQL</span><span>Redis</span
                ><span>Git</span><span>Jira</span><span>SVN</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <section class="experience" id="experience">
      <div class="container">
        <h2 class="section-title fade-in-up">Work Experience</h2>
        <div class="timeline">
          <div class="timeline-item fade-in-up">
            <div class="timeline-dot"></div>
            <div class="timeline-content">
              <h3>Front End Developer</h3>
              <span class="timeline-date"
                >August 2025 - Present | Kecerdasan Data Indonesia</span
              >
              <p>
                Developed a SaaS web application from scratch using Vue.js 3,
                focusing on building a scalable and maintainable frontend
                architecture to support long-term product growth. Designed and
                implemented reusable UI components and modular structures to
                accelerate development and ensure consistency across features.
              </p>
            </div>
          </div>
          <div class="timeline-item fade-in-up">
            <div class="timeline-dot"></div>
            <div class="timeline-content">
              <h3>Software Developer</h3>
              <span class="timeline-date"
                >August 2024 - July 2025 | Origin Wiracipta Lestari</span
              >
              <p>
                Developed and deployed an end-to-end ERP system for plantation
                management, covering core modules such as inventory, purchasing,
                billing, payments, and financial transactions, and successfully
                supported multiple companies in migrating from legacy ERP
                platforms.
              </p>
            </div>
          </div>
          <div class="timeline-item fade-in-up">
            <div class="timeline-dot"></div>
            <div class="timeline-content">
              <h3>Software Engineer Intern</h3>
              <span class="timeline-date"
                >April 2024 - July 2024 | Berani Digital ID</span
              >
              <p>
                Assisted in developing and maintaining web application features
                using modern frontend technologies, while collaborating with
                senior developers to learn and apply best practices in software
                development and code structure.
              </p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <section class="projects" id="projects">
      <div class="container">
        <h2 class="section-title fade-in-up">Featured Projects</h2>
        <div class="project-grid">
          <div class="project-card fade-in-up">
            <div class="project-image">
              <img src="./assets/chu-project.png" alt="Inventory System" />
            </div>
            <div class="project-info">
              <h3>Enterprise Inventory System</h3>
              <p>
                A robust inventory management system designed for complex supply
                chain operations. It features comprehensive modules for stock
                management, purchasing, invoicing, and sales reporting, enabling
                real-time visibility and data-driven decision making.
              </p>
              <div class="project-tech">
                <span>Vue.js</span><span>Laravel</span><span>MySQL</span>
              </div>
            </div>
          </div>
          <div class="project-card fade-in-up">
            <div class="project-image">
              <img src="./assets/luxy.png" alt="Real-time Analytics Platform" />
            </div>
            <div class="project-info">
              <h3>Luxy - Decentralized Asset Tokenization</h3>
              <p>
                A Web3 decentralized application that enables real-world asset
                tokenization and digital ownership distribution. Luxy allows
                assets to be converted into tradable tokens, unlocking liquidity
                and fractional ownership through blockchain technology.
              </p>
              <div class="project-tech">
                <span>Next.js</span><span>Solidity</span>
              </div>
              <a
                href="https://luxy-ui.vercel.app/"
                target="_blank"
                class="project-link"
              >
                View Project
                <svg
                  width="16"
                  height="16"
                  viewBox="0 0 24 24"
                  fill="none"
                  stroke="currentColor"
                  stroke-width="2"
                  stroke-linecap="round"
                  stroke-linejoin="round"
                >
                  <path
                    d="M18 13v6a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V8a2 2 0 0 1 2-2h6"
                  ></path>
                  <polyline points="15 3 21 3 21 9"></polyline>
                  <line x1="10" y1="14" x2="21" y2="3"></line>
                </svg>
              </a>
            </div>
          </div>
          <div class="project-card fade-in-up">
            <div class="project-image">
              <img
                src="./assets/sharp-mapping.png"
                alt="Financial Management API"
              />
            </div>
            <div class="project-info">
              <h3>Sharp Mapping Website</h3>
              <p>
                A professional company profile website developed for a heavy
                equipment industry business. The platform showcases services,
                product offerings, and company expertise with a focus on
                clarity, performance, and strong brand presentation.
              </p>
              <div class="project-tech">
                <span>Laravel</span><span>MySQL</span>
              </div>
              <a
                href="https://sharpmapping.com/"
                target="_blank"
                class="project-link"
              >
                View Project
                <svg
                  width="16"
                  height="16"
                  viewBox="0 0 24 24"
                  fill="none"
                  stroke="currentColor"
                  stroke-width="2"
                  stroke-linecap="round"
                  stroke-linejoin="round"
                >
                  <path
                    d="M18 13v6a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V8a2 2 0 0 1 2-2h6"
                  ></path>
                  <polyline points="15 3 21 3 21 9"></polyline>
                  <line x1="10" y1="14" x2="21" y2="3"></line>
                </svg>
              </a>
            </div>
          </div>
        </div>
      </div>
    </section>

    <section class="contact" id="contact">
      <div class="container fade-in-up">
        <div class="contact-header">
          <div class="contact-badge">
            <svg
              width="14"
              height="14"
              viewBox="0 0 24 24"
              fill="none"
              stroke="currentColor"
              stroke-width="2"
              stroke-linecap="round"
              stroke-linejoin="round"
            >
              <path
                d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z"
              ></path>
            </svg>
            COMMUNICATION
          </div>
          <h2 class="section-title centralized">
            Let's <span class="highlight">Connect</span>
          </h2>
          <p class="contact-subtitle">
            Have a project in mind or just want to say hi? I'm always open to
            discussing new opportunities and creative ideas.
          </p>
        </div>

        <div class="contact-layout">
          <div class="contact-form-container">
            <h3>Send a Message</h3>
            <p class="form-desc">I'll get back to you within 24 hours.</p>
            <form class="contact-form">
              <div class="form-group">
                <label
                  ><svg
                    width="14"
                    height="14"
                    viewBox="0 0 24 24"
                    fill="none"
                    stroke="currentColor"
                    stroke-width="2"
                    stroke-linecap="round"
                    stroke-linejoin="round"
                  >
                    <path d="M20 21v-2a4 4 0 0 0-4-4H8a4 4 0 0 0-4 4v2"></path>
                    <circle cx="12" cy="7" r="4"></circle>
                  </svg>
                  YOUR NAME</label
                >
                <input type="text" placeholder="John Doe" v-model="formName" />
              </div>
              <div class="form-group">
                <label
                  ><svg
                    width="14"
                    height="14"
                    viewBox="0 0 24 24"
                    fill="none"
                    stroke="currentColor"
                    stroke-width="2"
                    stroke-linecap="round"
                    stroke-linejoin="round"
                  >
                    <path
                      d="M4 4h16c1.1 0 2 .9 2 2v12c0 1.1-.9 2-2 2H4c-1.1 0-2-.9-2-2V6c0-1.1.9-2 2-2z"
                    ></path>
                    <polyline points="22,6 12,13 2,6"></polyline>
                  </svg>
                  YOUR EMAIL</label
                >
                <input
                  type="email"
                  placeholder="john@example.com"
                  v-model="formEmail"
                />
              </div>
              <div class="form-group">
                <label
                  ><svg
                    width="14"
                    height="14"
                    viewBox="0 0 24 24"
                    fill="none"
                    stroke="currentColor"
                    stroke-width="2"
                    stroke-linecap="round"
                    stroke-linejoin="round"
                  >
                    <path
                      d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z"
                    ></path>
                  </svg>
                  YOUR MESSAGE</label
                >
                <textarea
                  rows="4"
                  placeholder="Tell me about your project..."
                  v-model="formMessage"
                ></textarea>
              </div>
              <button
                type="button"
                class="btn btn-primary btn-block"
                @click="sendEmail"
              >
                SEND MESSAGE
                <svg
                  width="16"
                  height="16"
                  viewBox="0 0 24 24"
                  fill="none"
                  stroke="currentColor"
                  stroke-width="2"
                  stroke-linecap="round"
                  stroke-linejoin="round"
                  style="margin-left: 8px"
                >
                  <line x1="22" y1="2" x2="11" y2="13"></line>
                  <polygon points="22 2 15 22 11 13 2 9 22 2"></polygon>
                </svg>
              </button>
            </form>
          </div>

          <div class="contact-info-container">
            <div class="info-header">
              <svg
                width="18"
                height="18"
                viewBox="0 0 24 24"
                fill="none"
                stroke="var(--accent-color)"
                stroke-width="2"
                stroke-linecap="round"
                stroke-linejoin="round"
              >
                <line x1="22" y1="2" x2="11" y2="13"></line>
                <polygon points="22 2 15 22 11 13 2 9 22 2"></polygon>
              </svg>
              <h3>Direct Contact</h3>
            </div>

            <div class="info-cards">
              <div class="info-card">
                <div class="info-icon">
                  <svg
                    width="20"
                    height="20"
                    viewBox="0 0 24 24"
                    fill="none"
                    stroke="currentColor"
                    stroke-width="2"
                    stroke-linecap="round"
                    stroke-linejoin="round"
                  >
                    <path
                      d="M4 4h16c1.1 0 2 .9 2 2v12c0 1.1-.9 2-2 2H4c-1.1 0-2-.9-2-2V6c0-1.1.9-2 2-2z"
                    ></path>
                    <polyline points="22,6 12,13 2,6"></polyline>
                  </svg>
                </div>
                <div class="info-details">
                  <span>EMAIL</span>
                  <p>farhanram71@gmail.com</p>
                </div>
              </div>

              <div class="info-card">
                <div class="info-icon">
                  <svg
                    width="20"
                    height="20"
                    viewBox="0 0 24 24"
                    fill="none"
                    stroke="currentColor"
                    stroke-width="2"
                    stroke-linecap="round"
                    stroke-linejoin="round"
                  >
                    <path
                      d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6 19.79 19.79 0 0 1-3.07-8.67A2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72 12.84 12.84 0 0 0 .7 2.81 2 2 0 0 1-.45 2.11L8.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45 12.84 12.84 0 0 0 2.81.7A2 2 0 0 1 22 16.92z"
                    ></path>
                  </svg>
                </div>
                <div class="info-details">
                  <span>PHONE</span>
                  <p>+62 851 5693 0678</p>
                </div>
              </div>

              <div class="info-card">
                <div class="info-icon">
                  <svg
                    width="20"
                    height="20"
                    viewBox="0 0 24 24"
                    fill="none"
                    stroke="currentColor"
                    stroke-width="2"
                    stroke-linecap="round"
                    stroke-linejoin="round"
                  >
                    <path
                      d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0 1 18 0z"
                    ></path>
                    <circle cx="12" cy="10" r="3"></circle>
                  </svg>
                </div>
                <div class="info-details">
                  <span>LOCATION</span>
                  <p>Jakarta, Indonesia</p>
                </div>
              </div>
            </div>

            <div class="social-header">
              <h3>Social Presence</h3>
            </div>
            <div class="social-links">
              <a href="https://github.com/hanvee" class="social-btn">
                <img
                  src="./assets/github-logo.png"
                  alt="Github"
                  class="social-icon-img"
                />
              </a>
              <a
                href="https://www.linkedin.com/in/farhanram"
                class="social-btn"
              >
                <img
                  src="./assets/linkedin.png"
                  alt="LinkedIn"
                  class="social-icon-img"
                />
              </a>
              <a href="https://t.me/hanvee16" class="social-btn">
                <img
                  src="./assets/telegram.png"
                  alt="Telegram"
                  class="social-icon-img"
                />
              </a>
            </div>
          </div>
        </div>
      </div>
    </section>
  </main>

  <footer>
    <div class="container">
      <p>&copy; 2026 Farhan Ramadhan. Built with passion and code.</p>
    </div>
  </footer>
</template>

<style scoped>
header {
  line-height: 1.5;
}

.logo {
  display: block;
  margin: 0 auto 2rem;
}

@media (min-width: 1024px) {
  header {
    display: flex;
    place-items: center;
    padding-right: calc(var(--section-gap) / 2);
  }

  .logo {
    margin: 0 2rem 0 0;
  }

  header .wrapper {
    display: flex;
    place-items: flex-start;
    flex-wrap: wrap;
  }
}
</style>
