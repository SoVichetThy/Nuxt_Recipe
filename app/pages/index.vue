<script setup lang="ts"></script>

<template>
  <div>
    <main>
      <section class="bg-[#f1f1f1]">
        <div
          class="container flex flex-col lg:flex-row items-center py-20 gap-10"
        >
          <div class="flex-1 order-2 lg:order-1 text-center lg:text-left">
            <h1 class="text-4xl lg:text-6xl font-extrabold mb-6 text-balance">
              Master the Kitchen with Ease: Unleash Your Inner Chef Today!
            </h1>
            <p class="text-xl lg:text-2xl mb-8 text-balance">
              Discover recipes helping you to find the easiest way to cook.
            </p>
            <button
              class="px-4 py-2 text-white self-start bg-orange-500 hover:bg-orange-600 rounded-md text-lg cursor-pointer"
            >
              Browse Recipes
            </button>
          </div>
          <div class="flex-1 order-1 lg:order-2">
            <NuxtImg
              size="xs: 100vw sm: 100vw"
              src="/nuxt-course-hero.png"
              densities="x1"
              format="webp"
              alt=""
            />
          </div>
        </div>
      </section>
    </main>
  </div>
</template>
