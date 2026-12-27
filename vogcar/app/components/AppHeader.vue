<template>
  <header
    class="fixed top-0 z-50 w-full border-b border-gray-100 bg-white/95 backdrop-blur-sm"
  >
    <div
      class="mx-auto flex h-20 max-w-7xl items-center justify-between px-6 lg:px-8"
    >
      <!-- ========================================================= -->
      <!-- Logo -->
      <!-- ========================================================= -->
      <NuxtLink
        to="/"
        class="flex items-center"
        @click="closeMenu"
      >
        <img
          :src="`${config.public.mediaUrl}${config.public.logoPath}`"
          alt="VOG CAR - Location de voitures"
          class="h-14 w-auto"
        >
      </NuxtLink>

      <!-- ========================================================= -->
      <!-- Desktop navigation -->
      <!-- ========================================================= -->
      <nav class="hidden items-center gap-7 lg:flex">
        <!-- Accueil -->
        <NuxtLink
          to="/"
          class="py-7 text-sm transition hover:text-[#008f83]"
          exact-active-class="border-b-2 border-[#008f83] font-semibold text-[#008f83]"
        >
          Accueil
        </NuxtLink>

        <!-- Location Casablanca -->
        <NuxtLink
          to="/location-voiture-casablanca"
          class="py-7 text-sm transition hover:text-[#008f83]"
          active-class="border-b-2 border-[#008f83] font-semibold text-[#008f83]"
        >
          Location Casablanca
        </NuxtLink>

        <!-- Liste de parc -->
        <NuxtLink
          to="/list-parc"
          class="py-7 text-sm transition hover:text-[#008f83]"
          active-class="border-b-2 border-[#008f83] font-semibold text-[#008f83]"
        >
          Liste de parc
        </NuxtLink>

        <!-- ===================================================== -->
        <!-- Nos solutions -->
        <!-- ===================================================== -->
        <div
          class="relative"
          @mouseenter="isSolutionsOpen = true"
          @mouseleave="isSolutionsOpen = false"
        >
          <button
            type="button"
            class="flex items-center gap-1 py-7 text-sm transition hover:text-[#008f83]"
            :class="
              isSolutionsActive
                ? 'font-semibold text-[#008f83]'
                : 'text-[#102a43]'
            "
            aria-haspopup="true"
            :aria-expanded="isSolutionsOpen"
            @click="toggleSolutions"
          >
            <span>Nos solutions</span>

            <svg
              xmlns="http://www.w3.org/2000/svg"
              class="h-4 w-4 transition-transform duration-200"
              :class="{ 'rotate-180': isSolutionsOpen }"
              fill="none"
              viewBox="0 0 24 24"
              stroke="currentColor"
              stroke-width="2"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                d="M19 9l-7 7-7-7"
              />
            </svg>
          </button>

          <!-- Dropdown -->
          <Transition
            enter-active-class="transition duration-150 ease-out"
            enter-from-class="translate-y-2 opacity-0"
            enter-to-class="translate-y-0 opacity-100"
            leave-active-class="transition duration-100 ease-in"
            leave-from-class="translate-y-0 opacity-100"
            leave-to-class="translate-y-2 opacity-0"
          >
            <div
              v-if="isSolutionsOpen"
              class="absolute left-1/2 top-full w-72 -translate-x-1/2 rounded-2xl border border-gray-100 bg-white p-2 shadow-xl"
            >
              <!-- Dropdown arrow -->
              <div
                class="absolute -top-1.5 left-1/2 h-3 w-3 -translate-x-1/2 rotate-45 border-l border-t border-gray-100 bg-white"
              />

              <!-- Citroën Ami -->
              <NuxtLink
                to="/citroen-ami"
                class="group relative z-10 flex items-center gap-3 rounded-xl px-4 py-3.5 transition hover:bg-[#eefaf8]"
                @click="closeMenu"
              >
                <div
                  class="flex h-11 w-11 shrink-0 items-center justify-center rounded-xl bg-[#eefaf8] text-[#008f83] transition group-hover:bg-[#008f83] group-hover:text-white"
                >
                  <svg
                    xmlns="http://www.w3.org/2000/svg"
                    class="h-5 w-5"
                    fill="none"
                    viewBox="0 0 24 24"
                    stroke="currentColor"
                    stroke-width="2"
                  >
                    <path
                      stroke-linecap="round"
                      stroke-linejoin="round"
                      d="M5 17h14M7 17a2 2 0 100-4 2 2 0 000 4zm10 0a2 2 0 100-4 2 2 0 000 4zM5 13l1.5-5h11L20 13M8 8l1-3h6l1 3"
                    />
                  </svg>
                </div>

                <div>
                  <p
                    class="text-sm font-semibold text-[#102a43] transition group-hover:text-[#008f83]"
                  >
                    Citroën Ami
                  </p>

                  <p class="mt-0.5 text-xs text-gray-500">
                    Publicité mobile
                  </p>
                </div>
              </NuxtLink>

              <!-- Fiat Scudo -->
              <NuxtLink
                to="/fiat-scudo"
                class="group relative z-10 flex items-center gap-3 rounded-xl px-4 py-3.5 transition hover:bg-[#eefaf8]"
                @click="closeMenu"
              >
                <div
                  class="flex h-11 w-11 shrink-0 items-center justify-center rounded-xl bg-[#eefaf8] text-[#008f83] transition group-hover:bg-[#008f83] group-hover:text-white"
                >
                  <svg
                    xmlns="http://www.w3.org/2000/svg"
                    class="h-5 w-5"
                    fill="none"
                    viewBox="0 0 24 24"
                    stroke="currentColor"
                    stroke-width="2"
                  >
                    <path
                      stroke-linecap="round"
                      stroke-linejoin="round"
                      d="M3 17h18M5 17V8a2 2 0 012-2h8l4 4v7M8 17a2 2 0 100-4 2 2 0 000 4zm9 0a2 2 0 100-4 2 2 0 000 4z"
                    />
                  </svg>
                </div>

                <div>
                  <p
                    class="text-sm font-semibold text-[#102a43] transition group-hover:text-[#008f83]"
                  >
                    Fiat Scudo
                  </p>

                  <p class="mt-0.5 text-xs text-gray-500">
                    Transport de groupe
                  </p>
                </div>
              </NuxtLink>

              <!-- Renault Express -->
              <NuxtLink
                to="/renault-express"
                class="group relative z-10 flex items-center gap-3 rounded-xl px-4 py-3.5 transition hover:bg-[#eefaf8]"
                @click="closeMenu"
              >
                <div
                  class="flex h-11 w-11 shrink-0 items-center justify-center rounded-xl bg-[#eefaf8] text-[#008f83] transition group-hover:bg-[#008f83] group-hover:text-white"
                >
                  <svg
                    xmlns="http://www.w3.org/2000/svg"
                    class="h-5 w-5"
                    fill="none"
                    viewBox="0 0 24 24"
                    stroke="currentColor"
                    stroke-width="2"
                  >
                    <path
                      stroke-linecap="round"
                      stroke-linejoin="round"
                      d="M8.25 18.75a1.5 1.5 0 0 1-3 0m3 0a1.5 1.5 0 0 0-3 0m3 0h6m.75 0a1.5 1.5 0 0 1-3 0m3 0a1.5 1.5 0 0 0-3 0m3 0h3.515a1 1 0 0 0 .93-.63l1.171-3.123A1 1 0 0 0 21 14.25v-3a1 1 0 0 0-1-1h-4.32a1 1 0 0 1-.832-.445L13.14 7.27A1 1 0 0 0 12.31 6.75H3.75a1 1 0 0 0-1 1v6.5a1 1 0 0 0 1 1h4.5"
                    />
                  </svg>
                </div>

                <div>
                  <p
                    class="text-sm font-semibold text-[#102a43] transition group-hover:text-[#008f83]"
                  >
                    Renault Express
                  </p>

                  <p class="mt-0.5 text-xs text-gray-500">
                    Transport de marchandises
                  </p>
                </div>
              </NuxtLink>
            </div>
          </Transition>
        </div>

        <!-- À propos -->
        <NuxtLink
          to="/about"
          class="py-7 text-sm transition hover:text-[#008f83]"
          active-class="border-b-2 border-[#008f83] font-semibold text-[#008f83]"
        >
          À propos
        </NuxtLink>

        <!-- Contacts -->
        <NuxtLink
          to="/contact"
          class="py-7 text-sm transition hover:text-[#008f83]"
          active-class="border-b-2 border-[#008f83] font-semibold text-[#008f83]"
        >
          Contacts
        </NuxtLink>
      </nav>

      <!-- ========================================================= -->
      <!-- Desktop right section -->
      <!-- ========================================================= -->
      <div class="hidden items-center gap-5 xl:flex">
        <!-- Price -->
        <div class="text-right leading-tight">
          <span
            class="block text-[11px] font-bold uppercase tracking-wider text-[#102a43]/60"
          >
            Meilleur tarif
          </span>

          <p class="text-xs font-semibold text-[#102a43]">
            À partir de

            <span
              class="whitespace-nowrap text-lg font-extrabold text-[#008f83]"
            >
              199 Dh

              <span class="text-xs font-semibold text-[#102a43]/70">
                /jour
              </span>
            </span>
          </p>
        </div>

        <!-- Avatar + contact -->
        <div class="flex items-center gap-3">
          <!-- Avatar -->
          <img
            :src="`${config.public.mediaUrl}/images/aziz-gaou.png`"
            alt="Aziz Gaou"
            class="h-10 w-10 rounded-full border-2 border-[#008f83] object-cover shadow-sm"
          >

          <!-- Phone -->
          <a
            :href="`tel:+${config.public.whatsappNumber}`"
            aria-label="Appeler VOG CAR"
            class="flex items-center gap-2 rounded-full bg-[#008f83] px-4 py-3 text-sm font-semibold text-white shadow-sm transition hover:bg-[#00766d]"
          >
            <!-- Phone icon -->
            <svg
              xmlns="http://www.w3.org/2000/svg"
              class="h-4 w-4"
              fill="none"
              viewBox="0 0 24 24"
              stroke="currentColor"
              stroke-width="2"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                d="M3 5a2 2 0 012-2h3.28a2 2 0 011.94 1.515l.58 2.32a2 2 0 01-.45 1.83L8.21 10.79a16.05 16.05 0 006.99 6.99l2.125-2.14a2 2 0 011.83-.45l2.32.58A2 2 0 0123 17.72V21a2 2 0 01-2 2h-1C10.268 23 1 13.732 1 3V2a2 2 0 012-2z"
              />
            </svg>

            <span>
              {{ config.public.textNumber }}
            </span>
          </a>

          <!-- WhatsApp -->
          <a
            :href="`https://wa.me/${config.public.whatsappNumber}`"
            target="_blank"
            rel="noopener noreferrer"
            aria-label="Contacter VOG CAR sur WhatsApp"
            class="flex h-11 w-11 items-center justify-center rounded-full bg-[#25D366] text-white shadow-sm transition hover:bg-[#1ebe5d]"
          >
            <svg
              xmlns="http://www.w3.org/2000/svg"
              viewBox="0 0 24 24"
              fill="currentColor"
              class="h-5 w-5"
              aria-hidden="true"
            >
              <path
                d="M20.52 3.48A11.86 11.86 0 0012.04 0C5.48 0 .13 5.35.13 11.91c0 2.1.55 4.15 1.59 5.96L.03 24l6.27-1.64a11.9 11.9 0 005.73 1.46h.01c6.56 0 11.91-5.35 11.91-11.91 0-3.18-1.24-6.17-3.43-8.43ZM12.04 21.82h-.01a9.9 9.9 0 01-5.04-1.38l-.36-.21-3.72.98.99-3.63-.23-.37a9.88 9.88 0 01-1.52-5.3c0-5.48 4.46-9.94 9.95-9.94 2.65 0 5.14 1.03 7.02 2.92a9.88 9.88 0 012.91 7.03c0 5.48-4.46 9.94-9.94 9.94Zm5.45-7.44c-.3-.15-1.77-.87-2.05-.97-.27-.1-.47-.15-.67.15-.2.3-.77.97-.94 1.17-.17.2-.35.22-.65.07-.3-.15-1.25-.46-2.38-1.47-.88-.79-1.47-1.77-1.64-2.07-.17-.3-.02-.46.13-.61.13-.13.3-.35.45-.52.15-.17.2-.3.3-.5.1-.2.05-.37-.02-.52-.07-.15-.67-1.62-.92-2.22-.24-.58-.49-.5-.67-.51h-.57c-.2 0-.52.07-.8.37-.27.3-1.05 1.03-1.05 2.5s1.08 2.9 1.23 3.1c.15.2 2.12 3.24 5.14 4.55.72.31 1.28.5 1.72.64.72.23 1.37.2 1.88.12.58-.09 1.77-.72 2.02-1.42.25-.7.25-1.3.17-1.42-.07-.12-.27-.2-.57-.35Z"
              />
            </svg>
          </a>
        </div>
      </div>

      <!-- ========================================================= -->
      <!-- Mobile menu button -->
      <!-- ========================================================= -->
      <button
        type="button"
        class="flex h-11 w-11 items-center justify-center rounded-xl bg-[#eefaf8] text-[#102a43] transition hover:bg-[#008f83] hover:text-white lg:hidden"
        :aria-expanded="isMenuOpen"
        aria-controls="mobile-menu"
        aria-label="Ouvrir le menu"
        @click="toggleMenu"
      >
        <!-- Hamburger -->
        <svg
          v-if="!isMenuOpen"
          xmlns="http://www.w3.org/2000/svg"
          class="h-6 w-6"
          fill="none"
          viewBox="0 0 24 24"
          stroke="currentColor"
          stroke-width="2"
        >
          <path
            stroke-linecap="round"
            stroke-linejoin="round"
            d="M4 6h16M4 12h16M4 18h16"
          />
        </svg>

        <!-- Close -->
        <svg
          v-else
          xmlns="http://www.w3.org/2000/svg"
          class="h-6 w-6"
          fill="none"
          viewBox="0 0 24 24"
          stroke="currentColor"
          stroke-width="2"
        >
          <path
            stroke-linecap="round"
            stroke-linejoin="round"
            d="M6 18L18 6M6 6l12 12"
          />
        </svg>
      </button>
    </div>

    <!-- =========================================================== -->
    <!-- MOBILE MENU -->
    <!-- =========================================================== -->
    <Transition
      enter-active-class="transition duration-200 ease-out"
      enter-from-class="translate-y-[-10px] opacity-0"
      enter-to-class="translate-y-0 opacity-100"
      leave-active-class="transition duration-150 ease-in"
      leave-from-class="translate-y-0 opacity-100"
      leave-to-class="translate-y-[-10px] opacity-0"
    >
      <div
        v-if="isMenuOpen"
        id="mobile-menu"
        class="border-t border-gray-100 bg-white shadow-xl lg:hidden"
      >
        <nav class="mx-auto max-w-7xl px-6 py-5">
          <div class="flex flex-col gap-1">
            <!-- Accueil -->
            <NuxtLink
              to="/"
              class="rounded-xl px-4 py-3.5 text-sm font-semibold text-[#102a43] transition hover:bg-[#eefaf8] hover:text-[#008f83]"
              exact-active-class="bg-[#eefaf8] text-[#008f83]"
              @click="closeMenu"
            >
              Accueil
            </NuxtLink>

            <!-- Location Casablanca -->
            <NuxtLink
              to="/location-voiture-casablanca"
              class="rounded-xl px-4 py-3.5 text-sm font-semibold text-[#102a43] transition hover:bg-[#eefaf8] hover:text-[#008f83]"
              active-class="bg-[#eefaf8] text-[#008f83]"
              @click="closeMenu"
            >
              Location Casablanca
            </NuxtLink>

            <!-- Liste de parc -->
            <NuxtLink
              to="/list-parc"
              class="rounded-xl px-4 py-3.5 text-sm font-semibold text-[#102a43] transition hover:bg-[#eefaf8] hover:text-[#008f83]"
              active-class="bg-[#eefaf8] text-[#008f83]"
              @click="closeMenu"
            >
              Liste de parc
            </NuxtLink>

            <!-- ================================================= -->
            <!-- Nos solutions - Mobile -->
            <!-- ================================================= -->
            <div>
              <button
                type="button"
                class="flex w-full items-center justify-between rounded-xl px-4 py-3.5 text-sm font-semibold text-[#102a43] transition hover:bg-[#eefaf8] hover:text-[#008f83]"
                :class="
                  isSolutionsOpen
                    ? 'bg-[#eefaf8] text-[#008f83]'
                    : ''
                "
                :aria-expanded="isSolutionsOpen"
                @click="toggleSolutions"
              >
                <span>Nos solutions</span>

                <svg
                  xmlns="http://www.w3.org/2000/svg"
                  class="h-5 w-5 transition-transform duration-200"
                  :class="{ 'rotate-180': isSolutionsOpen }"
                  fill="none"
                  viewBox="0 0 24 24"
                  stroke="currentColor"
                  stroke-width="2"
                >
                  <path
                    stroke-linecap="round"
                    stroke-linejoin="round"
                    d="M19 9l-7 7-7-7"
                  />
                </svg>
              </button>

              <!-- Mobile submenu -->
              <Transition
                enter-active-class="transition duration-150 ease-out"
                enter-from-class="translate-y-[-5px] opacity-0"
                enter-to-class="translate-y-0 opacity-100"
                leave-active-class="transition duration-100 ease-in"
                leave-from-class="translate-y-0 opacity-100"
                leave-to-class="translate-y-[-5px] opacity-0"
              >
                <div
                  v-if="isSolutionsOpen"
                  class="mt-1 space-y-1 pl-4"
                >
                  <!-- Citroën Ami -->
                  <NuxtLink
                    to="/citroen-ami"
                    class="flex items-center gap-3 rounded-xl px-4 py-3 text-sm text-[#102a43] transition hover:bg-[#eefaf8] hover:text-[#008f83]"
                    active-class="bg-[#eefaf8] font-semibold text-[#008f83]"
                    @click="closeMenu"
                  >
                    <span
                      class="flex h-9 w-9 shrink-0 items-center justify-center rounded-lg bg-[#eefaf8] text-[#008f83]"
                    >
                      <svg
                        xmlns="http://www.w3.org/2000/svg"
                        class="h-4 w-4"
                        fill="none"
                        viewBox="0 0 24 24"
                        stroke="currentColor"
                        stroke-width="2"
                      >
                        <path
                          stroke-linecap="round"
                          stroke-linejoin="round"
                          d="M5 17h14M7 17a2 2 0 100-4 2 2 0 000 4zm10 0a2 2 0 100-4 2 2 0 000 4zM5 13l1.5-5h11L20 13M8 8l1-3h6l1 3"
                        />
                      </svg>
                    </span>

                    <span>
                      <span class="block font-semibold">
                        Citroën Ami
                      </span>

                      <span class="block text-xs text-gray-500">
                        Publicité mobile
                      </span>
                    </span>
                  </NuxtLink>

                  <!-- Fiat Scudo -->
                  <NuxtLink
                    to="/fiat-scudo"
                    class="flex items-center gap-3 rounded-xl px-4 py-3 text-sm text-[#102a43] transition hover:bg-[#eefaf8] hover:text-[#008f83]"
                    active-class="bg-[#eefaf8] font-semibold text-[#008f83]"
                    @click="closeMenu"
                  >
                    <span
                      class="flex h-9 w-9 shrink-0 items-center justify-center rounded-lg bg-[#eefaf8] text-[#008f83]"
                    >
                      <svg
                        xmlns="http://www.w3.org/2000/svg"
                        class="h-4 w-4"
                        fill="none"
                        viewBox="0 0 24 24"
                        stroke="currentColor"
                        stroke-width="2"
                      >
                        <path
                          stroke-linecap="round"
                          stroke-linejoin="round"
                          d="M3 17h18M5 17V8a2 2 0 012-2h8l4 4v7M8 17a2 2 0 100-4 2 2 0 000 4zm9 0a2 2 0 100-4 2 2 0 000 4z"
                        />
                      </svg>
                    </span>

                    <span>
                      <span class="block font-semibold">
                        Fiat Scudo
                      </span>

                      <span class="block text-xs text-gray-500">
                        Transport de groupe
                      </span>
                    </span>
                  </NuxtLink>
                </div>
              </Transition>
            </div>

            <!-- À propos -->
            <NuxtLink
              to="/about"
              class="rounded-xl px-4 py-3.5 text-sm font-semibold text-[#102a43] transition hover:bg-[#eefaf8] hover:text-[#008f83]"
              active-class="bg-[#eefaf8] text-[#008f83]"
              @click="closeMenu"
            >
              À propos
            </NuxtLink>

            <!-- Contacts -->
            <NuxtLink
              to="/contact"
              class="rounded-xl px-4 py-3.5 text-sm font-semibold text-[#102a43] transition hover:bg-[#eefaf8] hover:text-[#008f83]"
              active-class="bg-[#eefaf8] text-[#008f83]"
              @click="closeMenu"
            >
              Contacts
            </NuxtLink>
          </div>

          <!-- ================================================= -->
          <!-- Mobile contact buttons -->
          <!-- ================================================= -->
          <div class="mt-4 space-y-2 border-t border-gray-100 pt-4">
            <!-- Phone -->
            <a
              :href="`tel:+${config.public.whatsappNumber}`"
              class="flex w-full items-center justify-center gap-3 rounded-xl bg-[#008f83] px-5 py-3.5 text-sm font-bold text-white transition hover:bg-[#00766d]"
              @click="closeMenu"
            >
              <!-- Phone icon -->
              <svg
                xmlns="http://www.w3.org/2000/svg"
                class="h-5 w-5 shrink-0"
                fill="none"
                viewBox="0 0 24 24"
                stroke="currentColor"
                stroke-width="2"
              >
                <path
                  stroke-linecap="round"
                  stroke-linejoin="round"
                  d="M3 5a2 2 0 012-2h3.28a2 2 0 011.94 1.515l.58 2.32a2 2 0 01-.45 1.83L8.21 10.79a16.05 16.05 0 006.99 6.99l2.125-2.14a2 2 0 011.83-.45l2.32.58A2 2 0 0123 17.72V21a2 2 0 01-2 2h-1C10.268 23 1 13.732 1 3V2a2 2 0 012-2z"
                />
              </svg>

              <span>
                Appeler : {{ config.public.textNumber }}
              </span>
            </a>

            <!-- WhatsApp -->
            <a
              :href="`https://wa.me/${config.public.whatsappNumber}`"
              target="_blank"
              rel="noopener noreferrer"
              class="flex w-full items-center justify-center gap-3 rounded-xl bg-[#25D366] px-5 py-3.5 text-sm font-bold text-white transition hover:bg-[#1ebe5d]"
              @click="closeMenu"
            >
              <!-- WhatsApp icon -->
              <svg
                xmlns="http://www.w3.org/2000/svg"
                viewBox="0 0 24 24"
                fill="currentColor"
                class="h-5 w-5 shrink-0"
                aria-hidden="true"
              >
                <path
                  d="M20.52 3.48A11.86 11.86 0 0012.04 0C5.48 0 .13 5.35.13 11.91c0 2.1.55 4.15 1.59 5.96L.03 24l6.27-1.64a11.9 11.9 0 005.73 1.46h.01c6.56 0 11.91-5.35 11.91-11.91 0-3.18-1.24-6.17-3.43-8.43ZM12.04 21.82h-.01a9.9 9.9 0 01-5.04-1.38l-.36-.21-3.72.98.99-3.63-.23-.37a9.88 9.88 0 01-1.52-5.3c0-5.48 4.46-9.94 9.95-9.94 2.65 0 5.14 1.03 7.02 2.92a9.88 9.88 0 012.91 7.03c0 5.48-4.46 9.94-9.94 9.94Zm5.45-7.44c-.3-.15-1.77-.87-2.05-.97-.27-.1-.47-.15-.67.15-.2.3-.77.97-.94 1.17-.17.2-.35.22-.65.07-.3-.15-1.25-.46-2.38-1.47-.88-.79-1.47-1.77-1.64-2.07-.17-.3-.02-.46.13-.61.13-.13.3-.35.45-.52.15-.17.2-.3.3-.5.1-.2.05-.37-.02-.52-.07-.15-.67-1.62-.92-2.22-.24-.58-.49-.5-.67-.51h-.57c-.2 0-.52.07-.8.37-.27.3-1.05 1.03-1.05 2.5s1.08 2.9 1.23 3.1c.15.2 2.12 3.24 5.14 4.55.72.31 1.28.5 1.72.64.72.23 1.37.2 1.88.12.58-.09 1.77-.72 2.02-1.42.25-.7.25-1.3.17-1.42-.07-.12-.27-.2-.57-.35Z"
                />
              </svg>

              <span>
                WhatsApp : {{ config.public.textNumber }}
              </span>
            </a>
          </div>
        </nav>
      </div>
    </Transition>
  </header>
</template>

<script setup lang="ts">
import { computed, ref } from 'vue'

const config = useRuntimeConfig()

const isMenuOpen = ref(false)
const isSolutionsOpen = ref(false)

const toggleMenu = () => {
  isMenuOpen.value = !isMenuOpen.value

  if (!isMenuOpen.value) {
    isSolutionsOpen.value = false
  }
}

const toggleSolutions = () => {
  isSolutionsOpen.value = !isSolutionsOpen.value
}

const closeMenu = () => {
  isMenuOpen.value = false
  isSolutionsOpen.value = false
}

const route = useRoute()

const isSolutionsActive = computed(() => {
  return (
    route.path === '/citroen-ami'
    || route.path === '/fiat-scudo'
  )
})
</script>
