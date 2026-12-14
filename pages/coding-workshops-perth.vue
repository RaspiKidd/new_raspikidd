<template>
    <div class="relative bg-gray-100">
        <Header />
        <main class="overflow-hidden py-24 sm:py-32">
            <div class="mx-auto max-w-7xl px-6 lg:px-8">
                <div class="mx-auto grid max-w-2xl grid-cols-1 gap-x-8 gap-y-16 sm:gap-y-20 lg:mx-0 lg:max-w-none lg:grid-cols-2">
                    <div class="lg:pr-8 lg:pt-4">
                        <!-- HERO -->
                        <div class="lg:max-w-lg text-gray-700">
                            <h1 class="text-pretty text-3xl font-semibold tracking-tight text-brand-dark sm:text-4xl md:text-5xl lg:text-4xl xl:text-5xl"> 
                                Turn Screen Time into Skill Time
                            </h1>
                            <h2 class="mt-2 text-3xl font-extrabold tracking-tight text-emerald-800 sm:text-4xl">
                                Beginner micro:bit coding workshops for kids aged 8 to 16, in Perth.
                            </h2>
                            <p class="leading-relaxed mt-3 max-w-2xl mx-auto text-xl text-gray-700 sm:mt-4">
                                Does your child spend hours on a screen? Give that time a purpose. Each workshop 
                                is a hands-on, one-hour session where your child builds real micro:bit projects 
                                that light up, move and make sounds. No experience needed, just curiosity.
                            </p>
                            <!--<p class="leading-relaxed mt-3 max-w-2xl mx-auto text-xl text-gray-700 sm:mt-4">
                                Does your child spend hours on a screen? Give that time a purpose. Over six weeks, 
                                your child will build real micro:bit projects that light up, roll dice and count 
                                steps.
                            </p> -->

                            <!-- DATES & TIMES -->
                            <div class="mt-8 flow-root">
                                <div class="-mx-4 -my-2 overflow-x-auto sm:-mx-6 lg:-mx-8">
                                    <div class="inline-block min-w-full py-2 align-middle sm:px-6 lg:px-8">
                                        <table class="relative min-w-full divide-y divide-gray-500">
                                            <thead>
                                                <tr>
                                                    <th scope="col" class="py-3.5 pr-3 pl-4 text-lg text-left font-semibold text-brand-dark sm:pl-0">
                                                        Week
                                                    </th>
                                                    <th scope="col" class="px-3 py-3.5 text-left text-lg font-semibold text-brand-dark">
                                                        Date
                                                    </th>
                                                    <th scope="col" class="px-3 py-3.5 text-left text-lg font-semibold text-brand-dark">
                                                        Time
                                                    </th>
                                                </tr>
                                            </thead>
                                            <tbody class="divide-y divide-gray-200">
                                                <tr v-for="week in workshops" :key="week.id">
                                                    <td class="py-4 pr-3 pl-4 font-medium whitespace-nowrap text-gray-900 sm:pl-0">
                                                        {{ week.id }}
                                                    </td>
                                                    <td class="px-3 py-4 whitespace-nowrap text-gray-900">
                                                        {{ week.date }}
                                                    </td>
                                                    <td class="px-3 py-4 whitespace-nowrap text-gray-900">
                                                        {{ week.time }}
                                                    </td>
                                                </tr>
                                            </tbody>
                                        </table>
                                    </div>
                                </div>
                            </div>
                            <p class="leading-relaxed mt-3 max-w-2xl mx-auto text-xl text-gray-700 sm:mt-4">
                                Each Session will last 1 hour on a <b class="text-brand-dark">Wednesday</b> at Perth Creative Exchange.
                            </p>
                           
                        </div>
                    </div>
                    <!-- IMAGE -->
                    <div class="relative mt-6 lg:mt-0 lg:min-h-[30rem]">
                        <img src="/images/Classes.jpeg" alt="Classes" class="w-full h-auto object-cover object-top rounded-xl shadow-xl ring-1 ring-gray-400/10 lg:absolute lg:inset-0 lg:h-full" />
                    </div>
                </div>
                <!-- SESSIONS -->
                <section id="sessions" class="bg-sage/50 py-16 sm:py-24">
                    <div class="mx-auto max-w-6xl px-4 sm:px-6 lg:px-8">
                        <div class="mx-auto max-w-2xl text-center">
                            <h2 class="mt-2 text-3xl font-extrabold tracking-tight text-emerald-800 sm:text-4xl">
                                The Six Sessions
                            </h2>
                            <p class="mt-4 text-lg text-slate-600">
                                Each session stands on its own, so your child can join one or all six.
                                Every session has a beginner route and a stretch route, so children can
                                work at their own pace.
                            </p>
                        </div>

                        <ul class="mt-12 grid gap-8 sm:grid-cols-2 lg:grid-cols-3">
                            <li
                                v-for="session in sessions"
                                :key="session.number"
                                class="flex flex-col rounded-2xl border border-slate-200 bg-white p-6 shadow-sm transition duration-200 hover:-translate-y-1 hover:shadow-lg"
                            >
                                <span class="inline-flex w-fit items-center rounded-full bg-emerald-50 px-3 py-1 text-sm font-semibold text-emerald-700">
                                    Session {{ session.number }}
                                </span>

                                <h3 class="mt-2 text-2xl font-extrabold tracking-tight text-sky-700 sm:text-3xl pt-8">
                                    {{ session.title }}
                                </h3>

                                <p class="mt-3 text-slate-600">
                                    {{ session.summary }}
                                </p>

                                <dl class="mt-5 space-y-3 text-sm">
                                    <div>
                                        <dt class="font-semibold text-slate-900">Beginner route</dt>
                                        <dd class="text-slate-600">{{ session.beginner }}</dd>
                                    </div>
                                    <div>
                                        <dt class="font-semibold text-slate-900">Stretch route</dt>
                                        <dd class="text-slate-600">{{ session.stretch }}</dd>
                                    </div>
                                </dl>

                                <p class="mt-auto border-t border-slate-100 pt-5 text-sm text-slate-700">
                                    <span class="font-semibold">Your child will make:</span>
                                    {{ session.makes }}
                                </p>
                            </li>
                        </ul>
                        <!-- PRICING -->
                        <div class="mt-12 grid gap-6 sm:grid-cols-2 sm:mx-auto sm:max-w-3xl">
                            <!-- Single session -->
                            <div class="flex flex-col rounded-2xl border border-slate-200 bg-white p-6 text-center shadow-sm">
                                <h3 class="text-lg font-semibold text-slate-900">
                                    Single session
                                </h3>
                                <p class="mt-2 text-slate-600">
                                    Come along to an individual session.
                                </p>
                                <p class="mt-4 text-3xl font-bold text-slate-900">
                                    £15
                                    <span class="text-base font-normal text-slate-500">
                                        per week
                                    </span>
                                </p>

                                <label for="week-select" class="mt-6 text-left text-sm font-semibold text-slate-900">
                                    Choose your week
                                </label>
                                <select
                                    id="week-select"
                                    v-model="selectedWeek"
                                    class="mt-2 w-full rounded-lg border border-slate-300 bg-white px-3 py-2.5 text-slate-900 focus:border-emerald-500 focus:outline-none focus:ring-2 focus:ring-emerald-500"
                                >
                                    <option value="" disabled>
                                        Select a session
                                    </option>
                                    <option v-for="week in validWeeks" :key="week.url" :value="week.url">
                                        {{ week.label }}
                                    </option>
                                </select>

                                <a
                                    :href="selectedWeek || undefined"
                                    :aria-disabled="!selectedWeek"
                                    :class="[
                                        'mt-4 inline-flex items-center justify-center rounded-full border-2 border-emerald-600 px-6 py-3 text-base font-semibold text-emerald-700 transition',
                                        selectedWeek ? 'hover:bg-emerald-50' : 'pointer-events-none opacity-50'
                                    ]"
                                >
                                    Book a single session
                                </a>
                            </div>

                            <!-- Full block -->
                            <div class="relative flex flex-col rounded-2xl border-2 border-emerald-600 bg-white p-6 text-center shadow-md">
                                <span class="absolute -top-3 left-1/2 -translate-x-1/2 rounded-full bg-emerald-600 px-3 py-1 text-xs font-semibold text-white">
                                    Save £15
                                </span>
                                <h3 class="mt-2 text-2xl font-extrabold tracking-tight text-sky-700 sm:text-3xl pt-8">
                                    Full six-week block
                                </h3>
                                <p class="mt-2 text-slate-600">
                                    Come along to all six sessions.
                                </p>
                                <p class="mt-4 text-3xl font-bold text-slate-900">
                                    £75
                                </p>
                                <a
                                    href="https://buy.stripe.com/6oU3cpfdz5LA7R7cf11VK08"
                                    class="mt-6 inline-flex items-center justify-center rounded-full bg-emerald-600 px-6 py-3 text-base font-semibold text-white shadow-sm transition hover:bg-emerald-700 focus:outline-none focus-visible:ring-2 focus-visible:ring-emerald-500 focus-visible:ring-offset-2"
                                >
                                    Book the full block
                                </a>
                            </div>
                        </div>

                        <p class="mt-6 text-center text-sm text-slate-500">
                            Only 4 places per session. Book early to secure your spot.
                        </p>
                    </div>
                </section>

                <!-- HOW BOOKINGS WORK -->
                 <h2 class="mt-2 text-3xl font-extrabold tracking-tight text-emerald-800 sm:text-4xl pt-8">
                    How Booking Works
                </h2>
                <dl class="mt-10 max-w-xl space-y-8 text-base leading-7 lg:max-w-none">
                    <div class="relative ml-8 pl-9 text-xl">
                        <span class="absolute left-1 top-1 flex h-6 w-6 items-center justify-center rounded-full bg-brand text-sm font-bold text-white">1</span>
                        <dt class="inline text-gray-900">
                            Choose a single session or the full six-week block.
                        </dt>
                    </div>
                    <div class="relative ml-8 pl-9 text-xl">
                        <span class="absolute left-1 top-1 flex h-6 w-6 items-center justify-center rounded-full bg-brand text-sm font-bold text-white">2</span>
                        <dt class="inline text-gray-700">
                            Pay securely, and add your child’s name and age.
                        </dt>
                    </div>
                    <div class="relative ml-8 pl-9 text-xl">
                        <span class="absolute left-1 top-1 flex h-6 w-6 items-center justify-center rounded-full bg-brand text-sm font-bold text-white">3</span>
                        <dt class="inline text-gray-700">
                            Check your inbox for a confirmation and a short welcome questionnaire.
                        </dt>
                    </div>
                </dl>
                
                <p class="relative mt-3 max-w-2xl mx-auto text-xl text-gray-700 sm:mt-4">
                    Before you book, please read our 
                    <a href="/legal/terms" class="text-brand hover:text-brand-dark" target="_blank">
                        Terms of Booking
                    </a> 
                    and 
                    <a href="/legal/cancellation-policy" class="text-brand hover:text-brand-dark" target="_blank">
                        Cancellation and Refund Policy
                    </a>. 
                    You can also find our Privacy Notice and Safeguarding Policy below.
                </p>
                <p class="relative mt-3 max-w-2xl mx-auto text-xl text-gray-700 sm:mt-4">
                    Not sure yet? Call 
                    <a class="text-brand hover:text-brand-dark" href="tel:07848692935">
                        <b>07848 692 935</b>
                    </a> 
                    or 
                    <a href="https://wa.me/447848692935" target="_blank" class="text-brand hover:text-brand-dark">
                        <b>WhatsApp</b>
                    </a> 
                    for a quick chat. There’s no pressure, and you don’t need to book first.
                </p>
                
                <!-- WHY PARENTS CHOOSE US -->
                <h2 class="mt-6 text-3xl font-extrabold tracking-tight text-emerald-800 sm:text-4xl">
                    Why Parents Choose Us:
                </h2>
                <dl class="mt-10 max-w-xl space-y-8 text-xl leading-7 lg:max-w-none">
                    <div class="relative ml-8 pl-9 text-xl">
                        <dt class="inline text-gray-700">
                            <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" 
                                stroke-width="2" stroke="currentColor" class="absolute left-1 top-1 h-6 w-7 text-brand">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M9 12.75 11.25 15 15 9.75M21 12c0 1.268-.63 2.39-1.593 3.068a3.745 3.745 0 0 1-1.043 3.296 3.745 3.745 0 0 1-3.296 1.043A3.745 3.745 0 0 1 12 21c-1.268 0-2.39-.63-3.068-1.593a3.746 3.746 0 0 1-3.296-1.043 3.745 3.745 0 0 1-1.043-3.296A3.745 3.745 0 0 1 3 12c0-1.268.63-2.39 1.593-3.068a3.745 3.745 0 0 1 1.043-3.296 3.746 3.746 0 0 1 3.296-1.043A3.746 3.746 0 0 1 12 3c1.268 0 2.39.63 3.068 1.593a3.746 3.746 0 0 1 3.296 1.043 3.746 3.746 0 0 1 1.043 3.296A3.745 3.745 0 0 1 21 12Z" />
                            </svg>
                            <b> No experience needed. </b> Your child doesn’t need any coding knowledge, and
                            neither do you.
                        </dt>
                    </div>
                    <div class="relative ml-8 pl-9 text-xl">
                        <dt class="inline text-gray-700">
                            <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" 
                                stroke-width="2" stroke="currentColor" class="absolute left-1 top-1 h-6 w-7 text-brand">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M9 12.75 11.25 15 15 9.75M21 12c0 1.268-.63 2.39-1.593 3.068a3.745 3.745 0 0 1-1.043 3.296 3.745 3.745 0 0 1-3.296 1.043A3.745 3.745 0 0 1 12 21c-1.268 0-2.39-.63-3.068-1.593a3.746 3.746 0 0 1-3.296-1.043 3.745 3.745 0 0 1-1.043-3.296A3.745 3.745 0 0 1 3 12c0-1.268.63-2.39 1.593-3.068a3.745 3.745 0 0 1 1.043-3.296 3.746 3.746 0 0 1 3.296-1.043A3.746 3.746 0 0 1 12 3c1.268 0 2.39.63 3.068 1.593a3.746 3.746 0 0 1 3.296 1.043 3.746 3.746 0 0 1 1.043 3.296A3.745 3.745 0 0 1 21 12Z" />
                            </svg>
                            <b> Confidence from making things. </b> Every project is one they built themselves, 
                            and they can show it off at home.
                        </dt>
                    </div>
                    <div class="relative ml-8 pl-9 text-xl">
                        <dt class="inline text-gray-700">
                            <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" 
                                stroke-width="2" stroke="currentColor" class="absolute left-1 top-1 h-6 w-7 text-brand">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M9 12.75 11.25 15 15 9.75M21 12c0 1.268-.63 2.39-1.593 3.068a3.745 3.745 0 0 1-1.043 3.296 3.745 3.745 0 0 1-3.296 1.043A3.745 3.745 0 0 1 12 21c-1.268 0-2.39-.63-3.068-1.593a3.746 3.746 0 0 1-3.296-1.043 3.745 3.745 0 0 1-1.043-3.296A3.745 3.745 0 0 1 3 12c0-1.268.63-2.39 1.593-3.068a3.745 3.745 0 0 1 1.043-3.296 3.746 3.746 0 0 1 3.296-1.043A3.746 3.746 0 0 1 12 3c1.268 0 2.39.63 3.068 1.593a3.746 3.746 0 0 1 3.296 1.043 3.746 3.746 0 0 1 1.043 3.296A3.745 3.745 0 0 1 21 12Z" />
                            </svg>
                            <b> Simple pricing. </b> Pay per session, or save £15 with the full block.
                        </dt>
                    </div>
                    <div class="relative ml-8 pl-9 text-xl">
                        <dt class="inline text-gray-700">
                            <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" 
                                stroke-width="2" stroke="currentColor" class="absolute left-1 top-1 h-6 w-7 text-brand">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M9 12.75 11.25 15 15 9.75M21 12c0 1.268-.63 2.39-1.593 3.068a3.745 3.745 0 0 1-1.043 3.296 3.745 3.745 0 0 1-3.296 1.043A3.745 3.745 0 0 1 12 21c-1.268 0-2.39-.63-3.068-1.593a3.746 3.746 0 0 1-3.296-1.043 3.745 3.745 0 0 1-1.043-3.296A3.745 3.745 0 0 1 3 12c0-1.268.63-2.39 1.593-3.068a3.745 3.745 0 0 1 1.043-3.296 3.746 3.746 0 0 1 3.296-1.043A3.746 3.746 0 0 1 12 3c1.268 0 2.39.63 3.068 1.593a3.746 3.746 0 0 1 3.296 1.043 3.746 3.746 0 0 1 1.043 3.296A3.745 3.745 0 0 1 21 12Z" />
                            </svg>
                            <b> Small, friendly groups. </b> With only 4 places per session, every child gets time with the tutor.
                        </dt>
                    </div>
                </dl>
            </div>
        </main>
        <div>
      <h2 class="px-10 mt-5 text-pretty text-3xl font-extrabold tracking-tight text-emerald-800 sm:text-4xl">
        Testimonials
      </h2>
      <TestimonialsSection tag="workshops" variant="compact" heading="What parents and partners say" />
    </div>
        <Footer />
    </div>
  </template>

  <script setup>
  const workshops = [
    { id: 1, date: '13-01-2027', time: '5:00 PM - 6:00 PM' },
    { id: 2, date: '20-01-2027', time: '5:00 PM - 6:00 PM' },
    { id: 3, date: '27-01-2027', time: '5:00 PM - 6:00 PM' },
    { id: 4, date: '03-02-2027', time: '5:00 PM - 6:00 PM' },
    { id: 5, date: '10-02-2027', time: '5:00 PM - 6:00 PM' },
    { id: 6, date: '17-02-2027', time: '5:00 PM - 6:00 PM' }
]

  /* SESSION CARDS */
  const sessions = [
  {
    number: 1,
    title: 'Light Up Your Idea',
    summary: 'Connect an LED and make it blink, then bring your idea to life.',
    beginner: 'Make a light blink on and off.',
    stretch: 'Build a traffic light with a repeating pattern.',
    makes: 'A traffic light, or a light-up card',
  },
  {
    number: 2,
    title: 'Press to Play',
    summary: 'Build a homemade button and use it to control a light.',
    beginner: 'Press button A to light an LED.',
    stretch: 'Make a two-player reaction game where the first to press wins.',
    makes: 'A reaction game and a foil switch',
  },
  {
    number: 3,
    title: 'Make Some Noise',
    summary: 'Get the micro:bit singing and make sounds for a game.',
    beginner: 'Play a tone when a button is pressed.',
    stretch: 'Program a short tune or a sound effect.',
    makes: 'A tune, or a cardboard instrument',
  },
  {
    number: 4,
    title: 'Tilt and Tell',
    summary: 'Use movement to change what happens on the screen.',
    beginner: 'Tilt the micro:bit to change the picture.',
    stretch: 'Build a tilt-controlled marble maze.',
    makes: 'A spirit level, or a marble maze',
  },
  {
    number: 5,
    title: 'Robot Arm Moves',
    summary: 'Make a motor move on command and design what it moves.',
    beginner: 'Sweep the servo from side to side on a button press.',
    stretch: 'Program the servo to follow a sequence, such as waving.',
    makes: 'A cardboard arm or pop-up creature',
  },
  {
    number: 6,
    title: 'Robot Buggy',
    summary: 'Build a robot that drives, turns and stops on command.',
    beginner: 'Drive forward on button A and stop on button B.',
    stretch: 'Program turns, or try driving a square or a zigzag.',
    makes: 'A decorated robot buggy',
  },
]

const weeklyLinks = [
  { label: 'Week 1: Light Up Your Idea (Wed 13 Jan)', url: 'https://buy.stripe.com/4gMeV7d5r8XM3AR6UH1VK02' },
  { label: 'Week 2: Press to Play (Wed 20 Jan)', url: 'https://buy.stripe.com/eVq28l9Tfgqe7R73Iv1VK03' },
  { label: 'Week 3: Make Some Noise (Wed 27 Jan)', url: 'https://buy.stripe.com/eVq9AN4yVgqefjz3Iv1VK04' },
  { label: 'Week 4: Tilt and Tell (Wed 3 Feb)', url: 'https://buy.stripe.com/7sY6oBghDc9Yb3jen91VK05' },
  { label: 'Week 5: Robot Arm Moves (Wed 10 Feb)', url: 'https://buy.stripe.com/fZu28l8Pb2zognD0wj1VK06' },
  { label: 'Week 6: Robot Buggy (Wed 17 Feb)', url: 'https://buy.stripe.com/6oUbIVfdzb5UgnDa6T1VK07' },
]
const selectedWeek = ref('')
const validWeeks = weeklyLinks.filter(w => !w.url.includes('REPLACE_'))

    useHead({
      title: 'Children\'s STEM Classes Near Perth, Scotland | RaspiKidd',
      meta: [
        { name: 'description', content: 'Book a hands-on STEM workshop for your child in Perthshire. Sessions for ages 8–16 covering coding, electronics and more. Small groups, expert tutors.' },
        { property: 'og:description', content: 'Book a hands-on STEM workshop for your child in Perthshire. Sessions for ages 8–16 covering coding, electronics and more. Small groups, expert tutors.' },
        { property: 'og:image', content: '/images/Classes.jpg' },
        { property: 'og:url', content: 'https://raspikidd.com/coding-workshops-perth' },
        { property: 'og:type', content: 'website' },
        //{ property: 'robots', content: 'index, follow' }
        ]
    });
    useSeoMeta({
      title: 'Children\'s STEM Classes Near Perth, Scotland | RaspiKidd',
      ogTitle: 'Children\'s STEM Classes Near Perth, Scotland | RaspiKidd'
    });
  </script>