<script setup>
import { computed } from 'vue'

const props = defineProps({ section: { type: String, required: true } })

const documents = {
  mentions: {
    title: 'Mentions légales',
    intro: 'Informations sur le projet May’Cult, son édition et son hébergement.',
    notice: 'May’Cult a été créé à titre personnel. Le nom complet et les coordonnées de la personne qui édite le site restent à renseigner avant publication officielle.',
    sections: [
      {
        title: 'Éditeur du site',
        paragraphs: ['May’Cult est une plateforme participative consacrée à la documentation, à la préservation et au partage du patrimoine culturel mahorais. Le site a été créé à titre personnel.'],
        items: [
          'Éditeur : personne physique créatrice du site, agissant à titre personnel.',
          'Nom complet et adresse de l’éditeur : à compléter.',
          'Directeur ou directrice de la publication : créateur du site, identité à compléter.',
          'Numéro d’immatriculation : à préciser si applicable.',
        ],
      },
      {
        title: 'Hébergement technique',
        paragraphs: ['Le dépôt décrit un frontend publié avec GitHub Pages, ainsi qu’une API Node.js et une base MariaDB hébergées chez Alwaysdata. Les coordonnées légales et les adresses des hébergeurs sont à ajouter par le responsable du site avant publication officielle.'],
        items: [
          'Frontend : GitHub Pages — mavoumiii.github.io/maycult.',
          'API et base de données : Alwaysdata — maycult.alwaysdata.net et mysql-maycult.alwaysdata.net.',
          'Coordonnées complètes des hébergeurs : à confirmer auprès des prestataires.',
        ],
      },
      {
        title: 'Contact',
        paragraphs: ['L’adresse actuellement affichée par le site est contact@maycult.yt. Le responsable doit confirmer qu’elle est opérationnelle et qu’elle peut recevoir les demandes relatives au site et aux données personnelles.'],
      },
      {
        title: 'Contenus et propriété intellectuelle',
        paragraphs: ['Les récits et médias proposés par les membres sont soumis à une modération avant publication. Les sources et les droits des œuvres restent à respecter : la présence d’un contenu sur May’Cult ne signifie pas qu’il est libre de réutilisation. Les conditions précises de réutilisation des contributions doivent être confirmées par le porteur du projet.'],
      },
    ],
  },
  confidentialite: {
    title: 'Politique de confidentialité',
    intro: 'Cette page décrit les données manipulées par les formulaires et services actuellement présents dans May’Cult.',
    notice: 'Le site est créé à titre personnel. Le nom de la personne responsable, les bases juridiques et les durées de conservation doivent encore être confirmés avant publication officielle.',
    sections: [
      {
        title: 'Responsable et contact',
        paragraphs: ['May’Cult a été créé à titre personnel. La personne qui exploite le site et décide de l’usage des données est à identifier comme responsable de traitement. Le rôle des personnes qui modèrent les contributions et peuvent accéder aux données doit être précisé. L’adresse actuellement affichée est contact@maycult.yt, à confirmer.'],
      },
      {
        title: 'Données traitées et finalités',
        items: [
          'Compte membre : prénom, nom, adresse e-mail et mot de passe transformé en empreinte sécurisée. Ces informations servent à créer et sécuriser le compte.',
          'Contribution culturelle : catégorie, type, titre, village, récit et liens vers des médias. Ces données sont associées au compte pour recevoir, modérer et, après validation, publier la contribution.',
          'Proposition d’événement : titre, date, lieu, description et lien d’image, associés au compte du membre pour la modération et l’éventuelle publication à l’agenda.',
          'Modération : statut, dates de soumission et de décision, ainsi que les informations nécessaires aux comptes administrateurs.',
          'Session : un jeton d’authentification est conservé dans le stockage de session du navigateur pour maintenir la connexion.',
        ],
      },
      {
        title: 'Publication et destinataires',
        paragraphs: ['Les propositions sont accessibles aux personnes autorisées à les modérer. Après validation, les contenus et événements sont rendus accessibles aux visiteurs. Le nom du contributeur peut être associé à son profil ou à sa contribution. Ne transmettez pas de données personnelles concernant d’autres personnes sans autorisation.'],
        items: ['Les données de compte et les contenus sont traités par l’API et la base de données hébergées chez Alwaysdata.', 'Le site statique est publié avec GitHub Pages. Les coordonnées des prestataires, la localisation des données et les éventuels transferts hors de l’Espace économique européen restent à vérifier auprès des fournisseurs.', 'Les lecteurs vidéo ou audio externes peuvent transmettre des données au fournisseur concerné lorsqu’un contenu multimédia est ouvert.'],
      },
      {
        title: 'Contact et durée de conservation',
        paragraphs: ['La page Contact ne collecte pas de données dans un formulaire. Son lien e-mail ouvre votre logiciel de messagerie; le message est alors traité par les services utilisés par l’expéditeur et le destinataire.', 'Aucune durée automatique de conservation n’est définie dans le projet. Le responsable doit fixer les durées applicables aux comptes, propositions, contributions refusées et journaux techniques, puis les publier ici.'],
      },
      {
        title: 'Vos droits',
        paragraphs: ['Selon la réglementation applicable, vous pouvez demander l’accès à vos données, leur rectification ou leur effacement, et exercer les autres droits prévus par le RGPD. Adressez votre demande au responsable de traitement via une adresse de contact confirmée. Vous pouvez également saisir la CNIL.'],
      },
    ],
  },
  cookies: {
    title: 'Cookies et stockage',
    intro: 'May’Cult n’intègre actuellement ni outil de mesure d’audience ni traceur publicitaire dans son code.',
    notice: 'Les lecteurs multimédias externes peuvent appliquer leurs propres règles de stockage. Leur configuration et les obligations de consentement doivent être vérifiées avant la mise en ligne définitive.',
    sections: [
      {
        title: 'Stockage de la connexion',
        paragraphs: ['Pour garder une session membre ou administrateur ouverte, le site conserve un jeton dans le stockage de session (sessionStorage) du navigateur. Ce mécanisme n’est pas un cookie. Le jeton est supprimé à la déconnexion et le stockage de session est normalement effacé à la fermeture de l’onglet ou de la session du navigateur.'],
      },
      {
        title: 'Cookies et mesure d’audience',
        paragraphs: ['Le code du site ne crée pas de cookie de mesure d’audience ou de publicité et aucun outil d’analyse n’est configuré. Le site ne propose donc pas de bannière de consentement pour ces catégories dans sa version actuelle.'],
      },
      {
        title: 'Lecteurs multimédias externes',
        paragraphs: ['Certains contenus peuvent intégrer un lecteur YouTube, Vimeo ou SoundCloud. Le lecteur est chargé uniquement lorsque vous ouvrez la fiche d’un contenu concerné. Le fournisseur tiers peut alors recevoir des informations techniques concernant votre navigateur et appliquer sa propre politique de cookies et de confidentialité. Évitez d’ouvrir ces lecteurs si vous ne souhaitez pas contacter ces services.'],
      },
    ],
  },
}

const document = computed(() => documents[props.section] || documents.mentions)
</script>

<template>
  <main class="page-shell p-4 p-lg-5">
    <span class="badge rounded-pill eyebrow mb-3">Informations légales · Mise à jour : 26 novembre 2026</span>
    <h1 class="fw-bold mb-2">{{ document.title }}</h1>
    <p class="text-secondary mb-4">{{ document.intro }}</p>
    <div class="alert alert-warning border-0 shadow-sm" role="note">{{ document.notice }}</div>
    <div class="row g-3">
      <section v-for="sectionItem in document.sections" :key="sectionItem.title" class="col-12">
        <article class="card border-0 shadow-sm p-4">
          <h2 class="h5 fw-bold">{{ sectionItem.title }}</h2>
          <p v-for="paragraph in sectionItem.paragraphs" :key="paragraph" class="text-secondary mb-2">{{ paragraph }}</p>
          <ul v-if="sectionItem.items" class="text-secondary mb-0">
            <li v-for="item in sectionItem.items" :key="item" class="mb-2">{{ item }}</li>
          </ul>
        </article>
      </section>
    </div>
  </main>
</template>
