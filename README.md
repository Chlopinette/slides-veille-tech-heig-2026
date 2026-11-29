# Laboratoire Veille Technologique (LabVeilTech 2026)

Organiser sa formation continue, se tenir au courant des prochaines tendances et anticiper les grands changements dans son domaine de prédilection.

Le livrable est un **blog** traitant de votre domaine de veille, généré avec un SSG (Hugo), hébergé sur GitHub et publié via GitHub Actions :

- 3 articles (analyse des signaux dénichés) + 1 article (explication du système d'écoute mis en place)
- Une page « À propos » qui explique votre domaine, ce qui vous lie à ce domaine (Ikigai), les taxonomies et le choix du SSG

## Critères d'évaluation

### 20 % — Compréhension et argumentation

- ✅ Un mini-test vérifie la compréhension des notions théoriques vues en cours.
- ✅ Les réponses montrent la capacité à mobiliser une information issue de sa veille pour argumenter et situer une entreprise ou un signal par rapport à un domaine professionnel.
- ✅ L’argumentation relie le signal à la conclusion avancée et distingue ce qu’il permet — ou non — d’affirmer.

### 70 % — Contenu du blog et démarche de veille

- ✅ Le domaine de veille est défini et relié aux intérêts professionnels de l’étudiant·e.
- ✅ La page « À propos » explique le domaine, les taxonomies retenues et leur utilité pour organiser la veille.
- ✅ Le système de veille est décrit concrètement : sources d’écoute, choix des sources et méthode de suivi.
- ✅ Les articles portant sur le domaine s’appuient sur des sources citées.
- ✅ Les articles expliquent l’intérêt des informations retenues pour le domaine et indiquent quand — ou dans quel contexte — elles pourraient être utiles.
- ✅ L’analyse ne se limite pas au résumé : elle met le signal en relation avec le domaine et apporte un regard personnel et argumenté.

### 10 % — Réalisation technique et restitution

- ✅ Le site est généré avec un générateur de site statique (SSG).
- ✅ Le choix de la solution permet d’aborder la frugalité et la longévité du site.
- ✅ Le thème et la présentation sont cohérents avec le domaine de veille et facilitent la restitution des informations.
- ✅ Le site est hébergé sur GitHub et sa génération est automatisée avec GitHub Actions, pour expérimenter concrètement un pipeline CI/CD.

### 0 % — Activités formatives, non notées

- ✅ La présentation orale spontanée d’un signal sert à s’entraîner à le repérer et à le présenter ; elle n’entre pas dans la note.
- ✅ L’exercice sur l’utilisation des LLM sert à sensibiliser à leur usage pour apprendre ; il n’entre pas dans la note non plus.

## Programme du laboratoire

### Cours 1 — 30 novembre

**Programme**
- Introduction au laboratoire
- 🎯 Définition du domaine
- Premier élément de veille

**Objectifs**
- Avoir défini son domaine avec précision
- Approfondir son domaine

**Definition of Done**
- Ikigai rempli
- Fiche de domaine remplie

### Cours 2 — 7 décembre

**À rendre pour ce cours**
- Ikigai réalisé et décrit
- Fiche de domaine complétée
- Trouver 2 signaux

**Programme**
- Système d'écoute
- 🎚 Workflow de tri
- 🗃 Classement
- Attention aux pièges « filter bubble » et « echo chamber »
- Outils d'écoute

**Objectifs**
- Comprendre le système d'écoute
- Mettre en place un premier système
- PR sur la présentation
- Présentation orale

**Definition of Done**
- Description du système d'écoute
- Description du système pour trier les signaux
- Définition du classement (catégories, tags)
- Liste des canaux et émetteur·ices
- PR de slides

### Cours 3 — 14 décembre

**À rendre pour ce cours**
- Liste des canaux et émetteur·ices
- Définition du classement
- Première description de votre système
- Trouver 3 signaux
- Avoir trouvé un signal d'une entreprise phare du domaine

**Programme**
- Évaluation écrite
- Mise en place de votre site statique
- GitHub Actions, GitHub Pages
- Enjeux

**Objectifs**
- Comprendre les enjeux de la dette technique
- Mettre en place le site Hugo

**Definition of Done**
- Site en place

### Cours 4 — 11 janvier

**À rendre pour ce cours**
- Site Hugo et pipeline de publication

**Programme**
- ⏳ L'épreuve du temps

**Objectifs**
- Comprendre les vitesses d'évolution technologique
- Avoir des clés de lecture des courbes d'évolution

### Cours 5 — 18 janvier

**Programme**
- 💡 Exploitation des signaux
- Du temps pour les livrables du cours

**Objectifs**
- Connaître les types d'expérimentation
- Comprendre leurs avantages et enjeux

## Les 6 étapes de la veille technologique

1. 🎯 **Le domaine** — Choisir et délimiter le domaine à surveiller, en lien avec ce qui vous motive (Ikigai) et votre futur métier. Un domaine précis rend la veille utile et gérable.
2. 📡 **Système d'écoute** — Identifier les canaux (online/offline) et les émetteur·ices fiables, puis mettre en place les outils pour capter les signaux. Varier les sources pour éviter les pièges de la bulle de filtre et de la chambre d'écho.
3. 🎚 **Workflow de tri** — Définir un processus pour sélectionner rapidement les signaux pertinents parmi le bruit, dès la réception.
4. 🗃 **Classement** — Organiser les signaux retenus (catégories, tags, hiérarchie) pour les retrouver et les relier : une forme de gestion personnelle des connaissances (PKM).
5. ⏳ **L'épreuve du temps** — Prendre du recul sur les signaux : comprendre les vitesses d'évolution technologique et lire les courbes d'évolution pour distinguer tendance de fond et effet de mode.
6. 💡 **Exploitation** — Transformer les signaux en valeur : les analyser, les partager (blog) et les expérimenter pour en tirer un avantage dans son domaine.

## Consulter le lab

- Ouvrir `index.html` : page d'accueil du lab (description, critères d'évaluation, programme)
- Les slides de chaque cours : `lab_1.html` à `lab_5.html` (+ `lab_2_oral.html` pour les présentations orales)
- Depuis les slides, le lien « 🧪 Lab veille tech » en bas à gauche ramène à la page d'accueil
- Envie de dépenser plus d'énergie ? Utilisez JavaScript :
  - installer [bun](https://bun.sh), puis
  - `bun install`
  - `bun start`
  - aller sur localhost/
