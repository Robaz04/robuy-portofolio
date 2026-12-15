<template>
  <!-- About Section -->
  <section
    id="about"
    class="scroll-section w-full py-stack-lg relative"
  >
    <div class="mb-stack-md flex items-center space-x-4">
      <h2
        class="font-headline-md text-headline-sm md:text-headline-md text-on-surface font-semibold"
      >
        About Me
      </h2>
      <div class="h-px bg-primary flex-grow max-w-xs opacity-50" />
    </div>
    <div class="grid grid-cols-1 md:grid-cols-2 gap-12 items-center">
      <div
        class="space-y-6 text-on-surface-variant font-body-md text-body-md leading-relaxed"
      >
        <p>
          I am Robby, a Computer Science undergraduate at Universitas Padjadjaran and full-stack developer with hands-on industry experience from an internship at RIMBA House, where I migrated four transaction modules of a logistics ERP from Lumen to Node.js, building REST APIs with Express.js, Sequelize, and MySQL and integrating with Accurate Online. Skilled in end-to-end web development, from responsive interfaces with React, Next.js, Vue.js, and Nuxt.js to backend services with Node.js, Laravel, and CodeIgniter.
        </p>
        <p>
          Experienced in building resilient and maintainable systems, including layered architecture, draft-and-resubmit sync flows, and row-level locking, as well as fixing production bugs across the stack and working in Agile Scrum teams with code reviews and QA testing. A proactive learner eager to contribute to impactful products while continuously growing as a software engineer.
        </p>
        <div class="grid grid-cols-1 sm:grid-cols-3 gap-4 pt-4">
          <div class="glass-card p-4 rounded-lg text-center">
            <span class="material-symbols-outlined text-primary text-3xl mb-2">school</span>
            <h3 class="font-label-md text-label-md text-on-surface mb-1">
              CS Student
            </h3>
            <p class="text-xs text-on-surface-variant">
              Continuous learner
            </p>
          </div>
          <div class="glass-card p-4 rounded-lg text-center">
            <span class="material-symbols-outlined text-primary text-3xl mb-2">psychology</span>
            <h3 class="font-label-md text-label-md text-on-surface mb-1">
              Curious
            </h3>
            <p class="text-xs text-on-surface-variant">
              Exploring new tech
            </p>
          </div>
          <div class="glass-card p-4 rounded-lg text-center">
            <span class="material-symbols-outlined text-primary text-3xl mb-2">construction</span>
            <h3 class="font-label-md text-label-md text-on-surface mb-1">
              Builder
            </h3>
            <p class="text-xs text-on-surface-variant">
              Turning ideas to code
            </p>
          </div>
        </div>
      </div>
      <!-- Abstract Terminal/Code Visual -->
      <div class="relative w-full aspect-square max-w-md mx-auto">
        <div
          class="absolute inset-0 bg-gradient-to-br from-primary/10 to-transparent border border-primary/20 rounded-full animate-pulse blur-sm"
        />
        <div
          class="absolute inset-4 bg-surface-container/50 border border-outline-variant/30 rounded-full backdrop-blur-md flex items-center justify-center flex-col p-8 text-center overflow-hidden"
        >
          <NuxtImg
            src="images/profile/foto1.webp"
            alt="Foto Portofolio"
            class="w-full h-full object-cover rounded-full"
          />
        </div>
      </div>
    </div>
  </section>
</template>
