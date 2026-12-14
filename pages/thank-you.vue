<template>
  <section class="bg-slate-50 py-16 sm:py-24">
    <div class="mx-auto max-w-4xl px-4 sm:px-6 lg:px-8">
      <router-link to="/" class="mb-10 flex justify-center">
        <img
          src="/RaspiKidd-whiteline.png"
          alt="RaspiKidd"
          class="h-12 w-auto sm:h-14"
        />
      </router-link>
      <!-- Confirmation -->
      <div class="text-center">
        <span class="inline-flex items-center rounded-full bg-emerald-50 px-3 py-1 text-sm font-semibold text-emerald-700">
          Booking received
        </span>
        <h1 class="mt-4 text-3xl font-bold tracking-tight text-slate-900 sm:text-4xl">
          Thank you for booking!
        </h1>
        <p class="mt-4 text-lg text-slate-600">
          We're looking forward to welcoming your child to the workshops.
        </p>
      </div>

      <!-- Next steps -->
      <ol class="mt-12 grid gap-6 sm:grid-cols-3">
        <li
          v-for="(step, index) in nextSteps"
          :key="step.title"
          class="rounded-2xl border border-slate-200 bg-white p-6 shadow-sm"
        >
          <span class="flex h-8 w-8 items-center justify-center rounded-full bg-emerald-600 text-sm font-semibold text-white">
            {{ index + 1 }}
          </span>
          <h2 class="mt-4 text-lg font-semibold text-slate-900">{{ step.title }}</h2>
          <p class="mt-2 text-sm text-slate-600">{{ step.body }}</p>
        </li>
      </ol>

      <!-- Paperwork -->
      <div class="mt-12 rounded-2xl border border-slate-200 bg-white p-6 shadow-sm sm:p-8">
        <h2 class="text-xl font-semibold text-slate-900">Your paperwork</h2>
        <p class="mt-2 text-slate-600">
          Please choose the option that matches your family. You only need to complete the full form once.
        </p>

        <div class="mt-6 grid gap-6 sm:grid-cols-2">
          <div class="flex flex-col rounded-xl bg-slate-50 p-5">
            <h3 class="font-semibold text-slate-900">New to RaspiKidd?</h3>
            <p class="mt-2 flex-1 text-sm text-slate-600">
              Complete the welcome questionnaire and photo permission form for your child.
            </p>
            <a
              :href="NEW_FAMILY_FORM"
              target="_blank"
              rel="noopener"
              class="mt-5 inline-flex items-center justify-center rounded-full bg-emerald-600 px-5 py-2.5 text-sm font-semibold text-white shadow-sm transition hover:bg-emerald-700 focus:outline-none focus-visible:ring-2 focus-visible:ring-emerald-500 focus-visible:ring-offset-2"
            >
              Complete the welcome form
            </a>
          </div>

          <div class="flex flex-col rounded-xl bg-slate-50 p-5">
            <h3 class="font-semibold text-slate-900">Already attended?</h3>
            <p class="mt-2 flex-1 text-sm text-slate-600">
              Confirm your details are still up to date. This takes under a minute.
            </p>
            <a
              :href="RETURNING_FAMILY_FORM"
              target="_blank"
              rel="noopener"
              class="mt-5 inline-flex items-center justify-center rounded-full border-2 border-emerald-600 px-5 py-2.5 text-sm font-semibold text-emerald-700 transition hover:bg-emerald-50 focus:outline-none focus-visible:ring-2 focus-visible:ring-emerald-500 focus-visible:ring-offset-2"
            >
              Confirm my details
            </a>
          </div>
        </div>
      </div>

      <!-- Questions -->
      <div class="mt-12 text-center">
        <h2 class="text-xl font-semibold text-slate-900">Questions?</h2>
        <p class="mt-2 text-slate-600">
          Call or message us any time. We're happy to help.
        </p>
        <div class="mt-4 flex flex-col items-center justify-center gap-3 sm:flex-row">
          <a
            :href="`tel:${PHONE.replace(/\s/g, '')}`"
            class="text-base font-semibold text-emerald-700 hover:text-emerald-800"
          >
            Call {{ PHONE }}
          </a>
          <span class="hidden text-slate-300 sm:inline">|</span>
          <a
            :href="WHATSAPP"
            target="_blank"
            rel="noopener"
            class="text-base font-semibold text-emerald-700 hover:text-emerald-800"
          >
            WhatsApp us
          </a>
        </div>
      </div>

      <!-- Back link -->
      <div class="mt-12 text-center">
        <router-link
          :to="WORKSHOPS_PAGE"
          class="text-sm font-medium text-slate-500 hover:text-slate-700"
        >
          &larr; Back to the workshops page
        </router-link>
      </div>
    </div>
  </section>
</template>

<script setup>
// Replace these with your Google Form links
const NEW_FAMILY_FORM = 'https://forms.gle/6dbnhaLiPjzHXnds8'
const RETURNING_FAMILY_FORM = 'https://forms.gle/AwT8UL4NSJC43tVU7'
const WORKSHOPS_PAGE = '/coding-workshops-perth'
const PHONE = '07848 692 935'
const WHATSAPP = 'https://wa.me/447848692935'

const nextSteps = [
  {
    title: 'Check your inbox',
    body: 'Stripe has sent your receipt. Keep it for your records.',
  },
  {
    title: 'Complete the paperwork',
    body: 'Choose the option below that matches your family. This only takes a few minutes.',
  },
  {
    title: 'Add the dates to your calendar',
    body: 'Sessions run on Wednesdays from 5:00 PM to 6:00 PM at Perth Creative Exchange, Stormont Street, from 13 January to 17 February 2027.',
  },
]
</script>