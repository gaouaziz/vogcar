<template>
  <div class="min-h-screen">
    <AppHeader />

    <main>
      <slot />
    </main>

    <AppFooter />

    <a
      :href="whatsappFloatUrl"
      target="_blank"
      rel="noopener noreferrer"
      aria-label="Réserver sur WhatsApp"
      class="wa-float fixed right-4 bottom-4 z-[9999] flex items-center gap-2 rounded-full bg-[#25D366] px-4 py-3 font-semibold text-white no-underline shadow-[0_6px_18px_rgba(0,0,0,0.25)] transition hover:bg-[#1EBE5A]"
    >
      <svg
        viewBox="0 0 32 32"
        width="26"
        height="26"
        fill="#fff"
        aria-hidden="true"
      >
        <path
          d="M16 3a13 13 0 0 0-11.2 19.6L3 29l6.6-1.7A13 13 0 1 0 16 3zm0 23.7c-2 0-3.9-.5-5.6-1.5l-.4-.2-3.9 1 1-3.8-.3-.4A10.7 10.7 0 1 1 16 26.7zm5.9-8c-.3-.2-1.9-.9-2.2-1s-.5-.2-.7.2-.8 1-1 1.2-.4.2-.7 0a8.8 8.8 0 0 1-4.4-3.8c-.3-.6.3-.5 1-1.7.1-.2 0-.4 0-.6l-1-2.4c-.3-.6-.5-.5-.7-.5h-.6c-.2 0-.6.1-.9.4s-1.2 1.1-1.2 2.8 1.2 3.2 1.4 3.5c.2.2 2.4 3.7 5.8 5.1 2.2.9 3 1 4.1.8.7-.1 1.9-.8 2.2-1.5s.3-1.4.2-1.5c-.1-.2-.3-.3-.6-.4z"
        />
      </svg>
      <span>Réserver</span>
    </a>
  </div>
</template>

<script setup lang="ts">
const config = useRuntimeConfig()
const whatsappFloatUrl = `https://wa.me/${config.public.whatsappNumber}?text=${encodeURIComponent(
  'Bonjour VOG CAR, je souhaite louer une voiture'
)}`
</script>

<style scoped>
.wa-float {
  padding-bottom: calc(12px + env(safe-area-inset-bottom));
}

@media (max-width: 480px) {
  .wa-float {
    padding: 14px;
    padding-bottom: calc(14px + env(safe-area-inset-bottom));
  }

  .wa-float span {
    display: none;
  }
}
</style>
