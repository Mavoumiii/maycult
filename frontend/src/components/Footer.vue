<script setup>
const props = defineProps({ adminMode: { type: Boolean, default: false } })
const emit = defineEmits(['navigate'])
const currentYear = new Date().getFullYear()

const linkGroups = [
  {
    title: 'Découvrir',
    links: [
      { label: 'Explorer la bibliothèque', page: 'explorer' },
      { label: 'Lieux de mémoire', page: 'lieux-memoire' },
      { label: 'Agenda culturel', page: 'evenements' },
      { label: 'Quiz', page: 'quiz' },
    ],
  },
  {
    title: 'Participer',
    links: [
      { label: 'Contribuer', page: 'contribuer' },
      { label: 'Proposer un événement', page: 'proposer-evenement' },
      { label: 'Diaspora', page: 'diaspora' },
    ],
  },
  {
    title: 'Le projet',
    links: [
      { label: 'À propos & charte', page: 'apropos' },
      { label: 'Nous contacter', page: 'contact' },
    ],
  },
  {
    title: 'Informations légales',
    links: [
      { label: 'Mentions légales', page: 'mentions-legales' },
      { label: 'Confidentialité', page: 'confidentialite' },
      { label: 'Cookies et stockage', page: 'cookies' },
    ],
  },
]
</script>

<template>
  <footer class="site-footer footer-custom" :class="{ 'admin-footer': props.adminMode }">
    <div v-if="props.adminMode" class="container footer-admin">
      <span class="brand footer-brand" aria-label="Logo May’Cult">
        <span class="brand-mark"><img src="../assets/img/logomayCult.png" alt="Logo May’Cult"></span>
      </span>
      <small>© {{ currentYear }} May’Cult</small>
    </div>

    <div v-else class="container">
      <div class="footer-main">
        <div class="footer-identity">
          <button class="brand footer-brand" aria-label="Retour à l’accueil" @click="emit('navigate', 'accueil')">
            <span class="brand-mark"><img src="../assets/img/logomayCult.png" alt="Logo May’Cult"></span>
          </button>
          <p>Préserver et partager le patrimoine culturel mahorais.</p>
        </div>

        <nav class="footer-navigation" aria-label="Navigation de pied de page">
          <section v-for="group in linkGroups" :key="group.title" class="footer-group">
            <h2>{{ group.title }}</h2>
            <ul>
              <li v-for="link in group.links" :key="link.page">
                <button class="footer-link" @click="emit('navigate', link.page)">{{ link.label }}</button>
              </li>
            </ul>
          </section>

        </nav>
      </div>

      <div class="footer-bottom">
        <small>© {{ currentYear }} May’Cult · Tous droits réservés</small>
        <button class="footer-link" @click="emit('navigate', 'contact')">Contact</button>
      </div>
    </div>
  </footer>
</template>
