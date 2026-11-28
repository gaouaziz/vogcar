<template>
  <div class="overflow-hidden bg-white text-[#102a43]">
    <!-- Hero -->
    <section
      class="relative isolate overflow-hidden bg-[#003f3b] text-white"
    >
      <div
        class="absolute inset-0 -z-10 bg-gradient-to-br from-[#003f3b] via-[#005b54] to-[#008f83]"
      />

      <div
        class="absolute -right-32 -top-32 -z-10 h-96 w-96 rounded-full bg-[#48d5c7]/15 blur-3xl"
      />

      <div
        class="mx-auto grid max-w-7xl items-center gap-12 px-6 py-16 sm:px-8 sm:py-20 lg:grid-cols-2 lg:px-12 lg:py-24"
      >
        <div>
          <span
            class="inline-flex rounded-full border border-white/20 bg-white/10 px-4 py-2 text-sm font-semibold text-[#a7fff3]"
          >
            VOG CAR · Marrakech, Maroc
          </span>

          <h1
            class="mt-6 max-w-2xl text-4xl font-extrabold leading-tight tracking-tight sm:text-5xl lg:text-6xl"
          >
            Location voiture Marrakech :
            <span class="text-[#48d5c7]">
              explorez la ville rouge en toute liberté
            </span>
          </h1>

          <p class="mt-6 max-w-xl text-lg leading-8 text-white/85">
            Vous souhaitez louer une voiture à Marrakech pour vos escapades
            dans la médina, vos excursions vers l'Atlas ou vos déplacements
            professionnels ? Découvrez les véhicules VOG CAR et réservez
            facilement.
          </p>

          <div class="mt-8 flex flex-col gap-4 sm:flex-row">
            <NuxtLink
              to="/list-parc"
              class="inline-flex items-center justify-center rounded-xl bg-[#48d5c7] px-7 py-4 font-bold text-[#003f3b] transition hover:bg-white"
            >
              Découvrir notre parc
              <span
                class="ml-2"
                aria-hidden="true"
              >→</span>
            </NuxtLink>
          </div>

          <div
            class="mt-8 flex flex-wrap gap-x-6 gap-y-3 text-sm text-white/85"
          >
            <span>✓ Véhicules récents et entretenus</span>
            <span>✓ Livraison à Marrakech et aéroport RAK</span>
          </div>
        </div>

        <div class="relative">
          <div
            class="absolute -inset-3 rounded-3xl bg-[#48d5c7]/20 blur-xl"
          />

          <img
            :src="`${config.public.mediaUrl}/images/location-voiture-marrakech.png`"
            alt="Location de voiture à Marrakech avec VOG CAR"
            width="1200"
            height="900"
            fetchpriority="high"
            class="relative aspect-[4/3] w-full rounded-3xl object-cover shadow-2xl"
          >

          <div
            class="absolute -bottom-5 left-4 right-4 rounded-2xl border border-white/70 bg-white p-4 text-[#102a43] shadow-xl sm:left-8 sm:right-8 sm:p-5"
          >
            <p class="text-sm text-gray-500">
              Votre prochaine destination
            </p>
            <p class="mt-1 font-bold">
              Découvrez Marrakech à votre rythme
            </p>
          </div>
        </div>
      </div>
    </section>

    <!-- Intro -->
    <section class="px-6 py-20 sm:px-8 lg:px-12">
      <div class="mx-auto max-w-4xl text-center">
        <p
          class="text-sm font-bold uppercase tracking-[0.2em] text-[#008f83]"
        >
          Votre mobilité à Marrakech
        </p>

        <h2 class="mt-4 text-3xl font-extrabold sm:text-4xl">
          Une location de voiture à Marrakech adaptée à votre séjour
        </h2>

        <p class="mt-6 text-lg leading-8 text-gray-600">
          Marrakech est une destination incontournable du Maroc, entre médina
          classée au patrimoine de l'UNESCO, palaces, souks animés et portes
          d'entrée vers les sommets du Haut Atlas. Disposer d'un véhicule
          vous permet d'explorer la ville et ses environs à votre propre
          rythme, sans dépendre des transports en commun.
        </p>

        <p class="mt-4 leading-8 text-gray-600">
          Que vous soyez touriste, résident ou professionnel en déplacement,
          VOG CAR met à votre disposition un parc automobile varié — citadines
          compactes, SUV confortables ou utilitaires — pour correspondre à
          votre itinéraire et votre budget.
        </p>
      </div>
    </section>

    <!-- Fleet -->
    <section
      id="vehicules"
      class="bg-[#eefaf8] px-6 py-20 sm:px-8 lg:px-12"
    >
      <div class="mx-auto max-w-7xl">
        <div class="mx-auto max-w-3xl text-center">
          <p
            class="text-sm font-bold uppercase tracking-[0.2em] text-[#008f83]"
          >
            Notre parc automobile
          </p>

          <h2 class="mt-4 text-3xl font-extrabold sm:text-4xl">
            Quelle voiture louer à Marrakech ?
          </h2>

          <p class="mt-5 leading-7 text-gray-600">
            Choisissez le véhicule idéal selon votre programme : visites de la
            médina, excursions dans l'Atlas ou transferts professionnels.
          </p>
        </div>

        <div class="mt-12 grid gap-6 sm:grid-cols-2 lg:grid-cols-4">
          <article
            v-for="car in fleet"
            :key="car.name"
            class="group overflow-hidden rounded-2xl border border-gray-100 bg-white shadow-sm transition hover:-translate-y-1 hover:shadow-xl"
          >
            <NuxtLink
              :to="car.href"
              class="block"
            >
              <div class="overflow-hidden bg-gray-100">
                <img
                  :src="car.image"
                  :alt="`${car.name} en location chez VOG CAR à Marrakech`"
                  width="600"
                  height="400"
                  loading="lazy"
                  class="aspect-[4/3] w-full object-cover transition duration-500 group-hover:scale-105"
                >
              </div>

              <div class="p-6">
                <h3 class="text-xl font-bold">
                  {{ car.name }}
                </h3>

                <p class="mt-3 text-sm leading-6 text-gray-600">
                  {{ car.description }}
                </p>

                <span
                  class="mt-5 inline-flex items-center font-bold text-[#008f83]"
                >
                  Découvrir
                  <span
                    class="ml-2"
                    aria-hidden="true"
                  >→</span>
                </span>
              </div>
            </NuxtLink>
          </article>
        </div>

        <div class="mt-10 text-center">
          <NuxtLink
            to="/list-parc"
            class="inline-flex rounded-xl bg-[#008f83] px-8 py-4 font-bold text-white transition hover:bg-[#00766d]"
          >
            Voir tous les véhicules
          </NuxtLink>
        </div>
      </div>
    </section>

    <!-- Destinations from Marrakech -->
    <section class="px-6 py-20 sm:px-8 lg:px-12">
      <div class="mx-auto max-w-7xl">
        <div class="mx-auto max-w-3xl text-center">
          <p
            class="text-sm font-bold uppercase tracking-[0.2em] text-[#008f83]"
          >
            Explorer depuis Marrakech
          </p>

          <h2 class="mt-4 text-3xl font-extrabold sm:text-4xl">
            Les incontournables à visiter en voiture
          </h2>

          <p class="mt-5 leading-7 text-gray-600">
            Avec un véhicule VOG CAR, chaque excursion depuis Marrakech devient
            une aventure mémorable.
          </p>
        </div>

        <div class="mt-12 grid gap-6 sm:grid-cols-2 lg:grid-cols-3">
          <article
            v-for="dest in destinations"
            :key="dest.title"
            class="rounded-2xl border border-gray-100 bg-white p-7 shadow-sm"
          >
            <span
              class="text-3xl"
              aria-hidden="true"
            >{{ dest.icon }}</span>
            <h3 class="mt-4 text-xl font-bold">
              {{ dest.title }}
            </h3>
            <p class="mt-3 text-sm leading-6 text-gray-600">
              {{ dest.description }}
            </p>
            <p class="mt-3 text-xs font-semibold text-[#008f83]">
              {{ dest.distance }}
            </p>
          </article>
        </div>
      </div>
    </section>

    <!-- Benefits -->
    <section class="bg-[#eefaf8] px-6 py-20 sm:px-8 lg:px-12">
      <div
        class="mx-auto grid max-w-7xl items-center gap-12 lg:grid-cols-2"
      >
        <div>
          <p
            class="text-sm font-bold uppercase tracking-[0.2em] text-[#008f83]"
          >
            Pourquoi VOG CAR ?
          </p>

          <h2 class="mt-4 text-3xl font-extrabold sm:text-4xl">
            Votre location de voiture à Marrakech, en toute simplicité
          </h2>

          <p class="mt-5 leading-8 text-gray-600">
            Choisir la bonne voiture de location à Marrakech, c'est assurer
            le succès de votre séjour. Notre équipe vous accompagne de la
            sélection du véhicule jusqu'à la remise des clés.
          </p>

          <div class="mt-8 space-y-5">
            <div class="flex gap-4">
              <span
                class="flex h-11 w-11 shrink-0 items-center justify-center rounded-xl bg-white text-xl text-[#008f83]"
                aria-hidden="true"
              >
                ✓
              </span>
              <div>
                <h3 class="font-bold">
                  Véhicules récents et vérifiés
                </h3>
                <p class="mt-1 text-gray-600">
                  Citadines, SUV et utilitaires en parfait état pour affronter
                  les routes de ville comme les pistes de montagne.
                </p>
              </div>
            </div>

            <div class="flex gap-4">
              <span
                class="flex h-11 w-11 shrink-0 items-center justify-center rounded-xl bg-white text-xl text-[#008f83]"
                aria-hidden="true"
              >
                ✓
              </span>
              <div>
                <h3 class="font-bold">
                  Livraison à l'aéroport Marrakech Menara (RAK)
                </h3>
                <p class="mt-1 text-gray-600">
                  Récupérez votre voiture dès l'atterrissage et commencez
                  votre aventure marocaine sans attendre.
                </p>
              </div>
            </div>

            <div class="flex gap-4">
              <span
                class="flex h-11 w-11 shrink-0 items-center justify-center rounded-xl bg-white text-xl text-[#008f83]"
                aria-hidden="true"
              >
                ✓
              </span>
              <div>
                <h3 class="font-bold">
                  Tarifs transparents, sans mauvaises surprises
                </h3>
                <p class="mt-1 text-gray-600">
                  Contactez-nous pour obtenir un devis précis selon vos dates
                  et le véhicule qui vous convient.
                </p>
              </div>
            </div>
          </div>

          <NuxtLink
            to="/contact"
            class="mt-8 inline-flex rounded-xl bg-[#008f83] px-7 py-4 font-bold text-white transition hover:bg-[#00766d]"
          >
            Contacter VOG CAR
          </NuxtLink>
        </div>

        <div class="relative">
          <img
            :src="`${config.public.mediaUrl}/images/location-voiture-marrakech-benefits.png`"
            alt="VOG CAR — Location de voiture à Marrakech, SUV et citadines disponibles"
            width="1200"
            height="900"
            loading="lazy"
            class="aspect-[4/3] w-full rounded-3xl object-cover shadow-xl"
          >
          <div
            class="absolute -bottom-5 -left-3 rounded-2xl bg-[#003f3b] p-5 text-white shadow-lg sm:-left-5 sm:p-7"
          >
            <p class="text-sm text-white/75">
              Votre mobilité
            </p>
            <p class="mt-1 text-xl font-extrabold">
              À Marrakech et au-delà
            </p>
          </div>
        </div>
      </div>
    </section>

    <!-- Airport CTA -->
    <section class="bg-[#003f3b] px-6 py-20 text-white sm:px-8 lg:px-12">
      <div
        class="mx-auto grid max-w-7xl gap-8 lg:grid-cols-[1fr_auto] lg:items-center"
      >
        <div>
          <p
            class="text-sm font-bold uppercase tracking-[0.2em] text-[#48d5c7]"
          >
            Marrakech Menara Airport (RAK)
          </p>

          <h2 class="mt-4 text-3xl font-extrabold sm:text-4xl">
            Besoin d'une voiture à l'aéroport Marrakech Menara ?
          </h2>

          <p class="mt-5 max-w-3xl leading-8 text-white/80">
            Que vous arriviez pour des vacances, un circuit culturel ou un
            déplacement professionnel, planifiez votre location à l'avance.
            VOG CAR organise la mise à disposition du véhicule dès votre
            arrivée à l'aéroport Menara (RAK), avec un chauffeur si besoin.
          </p>
        </div>

        <NuxtLink
          to="/contact"
          class="inline-flex items-center justify-center rounded-xl bg-[#48d5c7] px-7 py-4 font-bold text-[#003f3b] transition hover:bg-white"
        >
          Préparer mon arrivée
        </NuxtLink>
      </div>
    </section>

    <!-- How it works -->
    <section class="px-6 py-20 sm:px-8 lg:px-12">
      <div class="mx-auto max-w-7xl">
        <div class="text-center">
          <p
            class="text-sm font-bold uppercase tracking-[0.2em] text-[#008f83]"
          >
            Comment procéder ?
          </p>

          <h2 class="mt-4 text-3xl font-extrabold sm:text-4xl">
            Comment réserver votre voiture à Marrakech ?
          </h2>
        </div>

        <div class="mt-12 grid gap-6 md:grid-cols-3">
          <article
            class="rounded-2xl border border-gray-100 p-7 shadow-sm"
          >
            <span
              class="flex h-12 w-12 items-center justify-center rounded-xl bg-[#eefaf8] text-xl font-extrabold text-[#008f83]"
            >
              01
            </span>
            <h3 class="mt-5 text-xl font-bold">
              Choisissez votre véhicule
            </h3>
            <p class="mt-3 leading-7 text-gray-600">
              Parcourez notre parc et sélectionnez le modèle adapté à votre
              programme marrakchi : médina, Atlas ou transfert aéroport.
            </p>
          </article>

          <article
            class="rounded-2xl border border-gray-100 p-7 shadow-sm"
          >
            <span
              class="flex h-12 w-12 items-center justify-center rounded-xl bg-[#eefaf8] text-xl font-extrabold text-[#008f83]"
            >
              02
            </span>
            <h3 class="mt-5 text-xl font-bold">
              Contactez notre équipe
            </h3>
            <p class="mt-3 leading-7 text-gray-600">
              Indiquez vos dates, votre point de prise en charge (aéroport
              Menara ou centre-ville) et les options souhaitées.
            </p>
          </article>

          <article
            class="rounded-2xl border border-gray-100 p-7 shadow-sm"
          >
            <span
              class="flex h-12 w-12 items-center justify-center rounded-xl bg-[#eefaf8] text-xl font-extrabold text-[#008f83]"
            >
              03
            </span>
            <h3 class="mt-5 text-xl font-bold">
              Confirmez et prenez la route
            </h3>
            <p class="mt-3 leading-7 text-gray-600">
              Vérifiez le tarif et les conditions, confirmez votre réservation
              et partez explorer Marrakech et ses environs.
            </p>
          </article>
        </div>
      </div>
    </section>

    <!-- FAQ -->
    <section class="bg-[#eefaf8] px-6 py-20 sm:px-8 lg:px-12">
      <div class="mx-auto max-w-4xl">
        <div class="text-center">
          <p
            class="text-sm font-bold uppercase tracking-[0.2em] text-[#008f83]"
          >
            Questions fréquentes
          </p>

          <h2 class="mt-4 text-3xl font-extrabold sm:text-4xl">
            Tout savoir sur la location de voiture à Marrakech
          </h2>
        </div>

        <div class="mt-10 space-y-4">
          <details
            v-for="faq in faqs"
            :key="faq.question"
            class="group rounded-xl border border-gray-200 bg-white p-5"
          >
            <summary
              class="flex cursor-pointer list-none items-center justify-between gap-4 font-bold"
            >
              {{ faq.question }}
              <span
                class="text-xl text-[#008f83] transition group-open:rotate-45"
                aria-hidden="true"
              >
                +
              </span>
            </summary>

            <p class="mt-4 leading-7 text-gray-600">
              {{ faq.answer }}
            </p>
          </details>
        </div>
      </div>
    </section>

    <!-- Final CTA -->
    <section class="px-6 py-20 sm:px-8 lg:px-12">
      <div
        class="mx-auto max-w-5xl rounded-3xl bg-gradient-to-r from-[#003f3b] to-[#008f83] px-6 py-12 text-center text-white sm:px-12 sm:py-16"
      >
        <h2 class="text-3xl font-extrabold sm:text-4xl">
          Prêt à organiser votre location de voiture à Marrakech ?
        </h2>

        <p class="mx-auto mt-5 max-w-2xl leading-7 text-white/85">
          Contactez VOG CAR pour vérifier la disponibilité de votre véhicule
          et planifier votre prise en charge à Marrakech ou à l'aéroport Menara.
        </p>

        <div class="mt-8 flex flex-col justify-center gap-4 sm:flex-row">
          <NuxtLink
            to="/list-parc"
            class="rounded-xl bg-[#48d5c7] px-7 py-4 font-bold text-[#003f3b] transition hover:bg-white"
          >
            Explorer les véhicules
          </NuxtLink>

          <NuxtLink
            to="/contact"
            class="rounded-xl border border-white/50 px-7 py-4 font-bold text-white transition hover:bg-white/10"
          >
            Nous contacter
          </NuxtLink>
        </div>
      </div>
    </section>
  </div>
</template>

<script setup lang="ts">
const config = useRuntimeConfig()

const fleet = [
  {
    name: 'Citadines',
    description:
      'Idéales pour circuler dans les ruelles de la médina de Marrakech et vos déplacements urbains quotidiens.',
    image: `${config.public.mediaUrl}/images/cars/dacia-duster.png`,
    href: '/list-parc'
  },
  {
    name: 'Berlines',
    description:
      'Confort et espace pour vos déplacements entre Marrakech et les autres villes marocaines.',
    image: `${config.public.mediaUrl}/images/cars/hyundai-santa-fe.png`,
    href: '/list-parc'
  },
  {
    name: 'SUV & 4x4',
    description:
      'Parfaits pour les excursions dans le Haut Atlas, Ouarzazate ou les pistes de l\'Agafay.',
    image: `${config.public.mediaUrl}/images/cars/volkswagen-touareg.png`,
    href: '/list-parc'
  },
  {
    name: 'Utilitaires',
    description:
      'Solutions de transport pour les professionnels et les déménagements entre Marrakech et Casablanca.',
    image: `${config.public.mediaUrl}/images/cars/fiat-scudo-2025-automatique.jpg`,
    href: '/renault-express'
  }
]

const destinations = [
  {
    icon: '🏔️',
    title: 'Vallée de l\'Ourika & Haut Atlas',
    description:
      'À seulement 1h de Marrakech, les cascades de Setti Fatma et les villages berbères vous attendent. Un SUV est recommandé pour les pistes.',
    distance: '≈ 60 km — 1h de route'
  },
  {
    icon: '🏜️',
    title: 'Désert de l\'Agafay',
    description:
      'Un désert minéral à seulement 30 minutes de la ville. Bivouac, quad et lever de soleil inoubliable, accessible en SUV ou berline.',
    distance: '≈ 30 km — 35 min de route'
  },
  {
    icon: '🏰',
    title: 'Aït Benhaddou & Ouarzazate',
    description:
      'Le ksar classé UNESCO et la capitale du cinéma africain, au pied du col du Tichka. Une escapade d\'une journée depuis Marrakech.',
    distance: '≈ 200 km — 3h de route'
  },
  {
    icon: '🌊',
    title: 'Essaouira — La Cité des Alizés',
    description:
      'La ville bleue et blanche sur l\'Atlantique, célèbre pour ses remparts, son port de pêche et ses vents pour le kitesurf.',
    distance: '≈ 180 km — 2h30 de route'
  },
  {
    icon: '🌿',
    title: 'Vallée du Draa',
    description:
      'Palmeraies luxuriantes, kasbahs et paysages désertiques. Un voyage dans le temps vers le Grand Sud marocain.',
    distance: '≈ 310 km — 4h de route'
  },
  {
    icon: '🕌',
    title: 'Médina & Palais de Marrakech',
    description:
      'Jardin Majorelle, Place Jemaa El-Fna, Palais Bahia, Musée de Marrakech — explorez la ville à votre rythme.',
    distance: 'Centre-ville — dès votre arrivée'
  }
]

const faqs = [
  {
    question: 'Comment louer une voiture à Marrakech avec VOG CAR ?',
    answer:
      'Consultez notre parc automobile, sélectionnez le véhicule adapté à votre programme, puis contactez VOG CAR par téléphone ou WhatsApp pour confirmer la disponibilité et préparer votre réservation à Marrakech.'
  },
  {
    question: 'VOG CAR livre-t-il la voiture à l\'aéroport Marrakech Menara (RAK) ?',
    answer:
      'Oui, nous organisons la mise à disposition du véhicule directement à l\'aéroport Marrakech Menara. Communiquez votre numéro de vol et votre heure d\'arrivée lors de votre prise de contact afin que nous coordonnions la remise.'
  },
  {
    question: 'Peut-on louer un SUV pour visiter le Haut Atlas depuis Marrakech ?',
    answer:
      'Absolument. Nous disposons de SUV et de véhicules adaptés aux routes et pistes de montagne du Haut Atlas. N\'hésitez pas à nous préciser votre itinéraire pour que nous vous recommandions le véhicule le plus approprié.'
  },
  {
    question: 'Est-il possible de louer une voiture à Marrakech pour un aller simple vers Casablanca ?',
    answer:
      'Contactez notre équipe pour discuter des modalités d\'un trajet en aller simple entre Marrakech et Casablanca. Nous étudions chaque demande au cas par cas selon la disponibilité et la durée de location.'
  },
  {
    question: 'Quels documents sont nécessaires pour louer une voiture à Marrakech ?',
    answer:
      'En règle générale, un permis de conduire valide et une pièce d\'identité ou passeport sont requis. Pour les touristes étrangers, le permis international peut être demandé. Contactez-nous avant votre réservation pour connaître les justificatifs exacts selon votre situation.'
  },
  {
    question: 'Quels sont les tarifs pour une location de voiture à Marrakech ?',
    answer:
      'Les tarifs varient selon le modèle choisi, la durée de location et les options incluses. Contactez VOG CAR pour obtenir un devis personnalisé adapté à votre séjour à Marrakech.'
  }
]

useSeoMeta({
  title: 'Location Voiture Marrakech : Tarifs & Devis | VOG CAR',
  description:
    'Location de voiture à Marrakech au meilleur prix avec VOG CAR. Citadines, SUV et utilitaires récents. Livraison aéroport Menara RAK & excursions Atlas.',

  ogTitle: 'Location Voiture Marrakech : Tarifs & Devis | VOG CAR',
  ogDescription:
    'Location de voiture à Marrakech au meilleur prix avec VOG CAR. Citadines, SUV et utilitaires récents. Livraison aéroport Menara RAK & excursions Atlas.',
  ogType: 'website',
  ogUrl: `${config.public.siteUrl}/location-voiture-marrakech`,
  ogImage: `${config.public.mediaUrl}/images/location-voiture-marrakech.png`,
  ogImageAlt: 'VOG CAR - Location de voitures à Marrakech',

  twitterCard: 'summary_large_image',
  twitterTitle: 'Location Voiture Marrakech : Tarifs & Devis | VOG CAR',
  twitterDescription:
    'Location de voiture à Marrakech au meilleur prix avec VOG CAR. Citadines, SUV et utilitaires récents. Livraison aéroport Menara RAK & excursions Atlas.',
  twitterImage: `${config.public.mediaUrl}/images/location-voiture-marrakech.png`
})

useHead({
  link: [
    {
      rel: 'canonical',
      href: `${config.public.siteUrl}/location-voiture-marrakech`
    }
  ],
  script: [
    {
      type: 'application/ld+json',
      innerHTML: JSON.stringify({
        '@context': 'https://schema.org',
        '@type': 'BreadcrumbList',
        'itemListElement': [
          {
            '@type': 'ListItem',
            'position': 1,
            'name': 'Accueil',
            'item': `${config.public.siteUrl || 'https://www.vogcar.site'}/`
          },
          {
            '@type': 'ListItem',
            'position': 2,
            'name': 'Location voiture Marrakech',
            'item': `${config.public.siteUrl || 'https://www.vogcar.site'}/location-voiture-marrakech`
          }
        ]
      })
    },
    {
      type: 'application/ld+json',
      innerHTML: JSON.stringify({
        '@context': 'https://schema.org',
        '@type': 'FAQPage',
        'mainEntity': faqs.map(faq => ({
          '@type': 'Question',
          'name': faq.question,
          'acceptedAnswer': {
            '@type': 'Answer',
            'text': faq.answer
          }
        }))
      })
    }
  ]
})
</script>
