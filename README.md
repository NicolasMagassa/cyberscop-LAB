<div align="center">
  <img src="readmeai/assets/logos/purple.svg" width="30%" alt="Project Logo"/>

  # `CyberScope Lab`

  *Un laboratoire et portfolio technique dédié à la cybersécurité, la gouvernance (GRC), le cloud et la sécurité de l'IA.*

  *Développé avec les outils et technologies suivants :*

font-end
  HTML
  CSS
  JAVASCRIPT
  TAILWIND CSS
back-end
  PYTHON script (maintenance des liens) scripts Python autonomes conçus pour automatiser des modifications répétitives ou globales sur l'ensemble de tes pages HTML statiques.

  NODE JS
  NPM
</div>

---

## Table des matières
- [Présentation générale](#présentation-générale)
- [Fonctionnalités](#fonctionnalités)
- [Structure du projet](#structure-du-projet)
- [Prise en main](#prise-en-main)
  - [Prérequis](#prérequis)
  - [Installation & Lancement](#installation--lancement)
- [Utilisation](#utilisation)
- [Tests](#tests)
- [Feuille de route](#feuille-de-route)
- [Contribution](#contribution)
- [Licence](#licence)
- [Remerciements](#remerciements)

---

## Présentation générale
**CyberScope Lab** est un espace de travail personnel et une plateforme de démonstration de compétences axée sur la sécurité offensive, défensive et la gouvernance. Ce projet met en avant l'implémentation de normes de conformité (RGPD) et d'outils de veille dynamique au sein d'une architecture web moderne.

---

## Fonctionnalités

Voici les principales fonctionnalités de mon site web :
* **Page d'accueil (Index) :** Présentation globale du blog CyberScope Lab, affichage dynamique des briefings de sécurité et des flux de veille (grille d'articles et panneau latéral), bandeau défilant d'alertes en temps réel (Threat Ticker), formulaire d'inscription à la newsletter de veille et formulaire de connexion sécurisée.
* **Section Qui suis-je :** Présentation du profil ainsi que des objectifs pédagogiques et professionnels du blog (espace de travail personnel et de démonstration de compétences).
* **Formulaire de contact :** Formulaire sécurisé avec validation interactive côté client (nom, email, sujet et message), retours d'état visuels lors de l'envoi, accompagné des réseaux professionnels et d'une clé publique PGP pour les communications chiffrées.
* **Gestion de compte :** Espace sécurisé dédié permettant aux utilisateurs connectés de consulter leurs informations d'agent (nom, email, date d'inscription), de modifier leur mot de passe et de supprimer définitivement leur compte et leurs données (droit à l'effacement RGPD) via un processus transactionnel sécurisé à double confirmation.
* **Conformité & Sécurité (RGPD) :** Pages juridiques complètes (Mentions Légales, CGU, Politique de Confidentialité, Politique de Cookies) associées à un bandeau de consentement interactif et à un modal de gestion granulaire des cookies (essentiels, fonctionnels, analytiques).
* **Mode Sombre (Dark Mode) :** Sélecteur de thème dynamique permettant d'alterner instantanément entre l'interface claire (Light) et sombre (Dark/Cyber) avec sauvegarde persistante du choix de l'utilisateur (via `localStorage`).
* **Flux thématiques de sécurité :** Pages dédiées pour les articles de Veille, Réglementation/DevSecOps, Sécurité de l'IA, GRC, et Recherches & Analyses, chargées dynamiquement depuis Strapi avec une page de lecture détaillée pour chaque article.
* **Pagination & Navigation Cyberpunk :** Pagination fluide limitée à 5 articles par page sur toutes les listes d'articles, gérée côté serveur avec un repli (fallback) local paginé côté client en cas de panne de l'API. Elle inclut des contrôles visuels cyberpunk et un défilement fluide automatique lors du changement de page.

---

## Structure du projet
```sh
└── /
    ├── 404.html
    ├── assets
    │   ├── CSS
    │   ├── images
    │   ├── img
    │   └── JS
    ├── CGU.html
    ├── contact.html
    ├── cookies.html
    ├── gerer_compte.html
    ├── index.html
    ├── mentions_legales.html
    ├── politique_confidentialite.html
    ├── qui_suis_je.html
    ├── README.md
    ├── README_cookies.md
    └── scratch
        ├── add_space_header.py
        ├── blend_logo.py
        ├── build_html.py
        ├── build_other_htmls.py
        ├── enlarge_logo.py
        ├── fix_accent.py
        ├── fix_dark_mode.py
        ├── fix_links.py
        ├── fix_visibility.py
        ├── implement_contact.py
        ├── implement_qui_suis_je.py
        ├── inject_modals.py
        ├── refactor_cms_cookies.py
        ├── remove_manifeste.py
        ├── rename_equipe.py
        ├── rename_nav_link.py
        ├── rename_save_btn.py
        ├── rename_sections.py
        ├── rename_veille_cyber.py
        ├── replace_logo.py
        ├── replace_logo_icon.py
        ├── replace_nav.py
        ├── swap_content.py
        ├── update_cgu.py
        ├── update_cookie_accept_class.py
        ├── update_cookie_advanced.py
        ├── update_cookie_close_logic.py
        ├── update_cookie_text.py
        ├── update_cookie_to_real_cookie.py
        ├── update_cookies.py
        ├── update_header_font.py
        ├── update_mentions.py
        └── update_privacy.py

		# Prise en main

## Prérequis

Pour afficher et travailler sur ce site, vous avez seulement besoin de :

- Un navigateur web moderne (Chrome, Firefox, Edge, Safari, etc.).
- Un éditeur de code (comme VS Code, Cursor ou Antigravity) si vous souhaitez modifier les fichiers.

## Installation & Lancement

### Cloner le dépôt Git

```bash
git clone https://github.com/NicolasMagassa/cyberscop-LAB.git
```

### Ouvrir le site (3 options au choix)

- **Option 1 :** Double-cliquez simplement sur le fichier `index.html` à la racine du projet pour l'ouvrir dans votre navigateur.
- **Option 2 :** Lancez-le via l'extension **Live Server** de votre éditeur de code.
- **Option 3 :** Lancez un serveur local Python rapide dans le dossier racine :

```bash
python -m http.server 8000
```

Puis ouvrez l'adresse `http://localhost:8000` dans votre navigateur.

### Lancer le backend (Strapi)

Pour lancer le serveur de gestion de contenu Strapi (API) en mode développement :

```bash
cd backend
npm run develop
```

Puis accédez à l'interface d'administration sur `http://localhost:1337/admin`.

## Utilisation

Pour tester ou modifier le site localement :

### Déplacez-vous dans le dossier du projet

```bash
cd cyberscop-LAB
```

Ouvrez ou modifiez les fichiers HTML/CSS/JS, ou utilisez les scripts Python de maintenance présents dans le dossier `scratch/` pour automatiser les tâches répétitives.

## Tests

Le projet intègre deux types de tests automatisés :

### 1. Tests unitaires et comportementaux (Jest)
Valident la logique JavaScript (cookies, formulaires) dans un DOM simulé. Pour exécuter :
```bash
npm test
```
*Note : sous Windows, en cas de blocage d'exécution de script dans PowerShell, vous pouvez autoriser temporairement en tapant : `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser` puis relancer.*

### 2. Tests de bout en bout (Playwright)
Valident le rendu de la page d'accueil dans un navigateur réel et testent la connexion directe avec l'API Strapi (mode connecté, hors-ligne et réel). Pour exécuter :
```bash
npm run test:e2e
```
Pour plus de détails sur l'intégration et la validation front-back, consultez la section dédiée dans [technicalBackend.md](./docs/technicalBackend.md#-validation--tests-dintégration-playwright).


## Feuille de route

- [x] **Core HTML/CSS/JS :** Structure globale du site (Accueil, Qui suis-je, Contact).
- [x] **Design Cyber & Mode Sombre :** Design futuriste adaptatif avec bouton de bascule dynamique (Light/Dark Mode) et persistance du choix.
- [x] **Système de Connexion (Simulé) :** Modale d'authentification interactive et gestion d'état de session utilisateur.
- [x] **Conformité & GRC :** Intégration des pages CGU, Mentions Légales, Politique de Confidentialité et Cookies.
- [x] **Gestion des Cookies (RGPD) :** Bandeau d'avertissement et panneau de configuration fine des consentements (essentiels, fonctionnels, analytiques).
- [x] **Automatisation :** Scripts Python de maintenance (correction des liens, encodage des accents, injection de composants).
- [x] **documentation des fonctions JS :** documentation des fonctions fonction métier/comportement via JSdoc . 
- [x] **Tests Automatisés :** Couverture de test (TDD) pour la logique JavaScript des cookies et des formulaires. le 19/06/2026 35 tests unitaires et comportementaux très solides dans [test.js](./tests/test.js) qui simulent le DOM. chaque test est associé au nom d'une fonction qui a ete documentée a l'etape precedente.
- [x] **CI/CD, Qualité & Sécurité (SAST) :** Intégration continue avec GitHub Actions exécutant les tests (voir [Étape 1](./docs/technicalFrontend.md#étape-1--configuration-du-workflow-github-actions-pour-jest-test-tdd)), la validation de syntaxe (ESLint) (voir [Étape 2](./docs/technicalFrontend.md#étape-2--configuration-et-utilisation-deslint-linter)), et l'audit de sécurité des dépendances (`npm audit`) (voir [Étape 3](./docs/technicalFrontend.md#étape-3--audit-de-sécurité-des-dépendances-npm-audit-dans-la-ci)). Déploiement de l'analyse SAST avec GitHub CodeQL (voir [Étape 4](./docs/technicalFrontend.md#étape-4--analyse-sast-avec-github-codeql)) et Semgrep (voir [Étape 5](./docs/technicalFrontend.md#étape-5--analyse-sast-avec-semgrep)).
- [x] **Analyse SCA (Software Composition Analysis) :** Configuration de Dependance (Dependabot) pour surveiller les bibliothèques obsolètes et intégration de Trivy dans GitHub Actions pour bloquer la CI en cas de vulnérabilité critique ou haute à la racine (voir [Étape 6](./docs/technicalFrontend. md#étape-6--analyse-sca-software-composition-analysis-avec-trivy-et-dependabot)).
- [x] **Signature des commits Git :** Configuration de Git pour signer numériquement chaque commit avec une clé SSH dédiée, garantissant l'authenticité et la non-répudiation (voir [Étape 7](./docs/technicalFrontend.md#étape-7--signature-des-commits-git)).
- [x] **Secret Scanning local (Pre-commit & Gitleaks) :** Configuration d'un hook Git de pre-commit exécutant Gitleaks pour analyser le code localement à la recherche de secrets ou mots de passe (voir [Étape 8](./docs/technicalFrontend.md#étape-8--secret-scanning-local-avec-pre-commit-et-gitleaks)).
- [x] **Connexion du blog avec Strapi (Backend) :** Initialisation locale de l'instance Strapi, configuration des fichiers d'exclusion `.gitignore` pour sécuriser les secrets locaux, définition des schémas de données (`Veille` et `Briefing`), et requêtage API (voir [technicalBackend.md](./docs/technicalBackend.md) pour les détails).
- [x] **Pages de Veille et Lecture dédiée :** Création de la page liste `veille.html` (articles de veille les uns sous les autres avec lien "Lire =>>") et de la page de lecture complète `article.html` (lecture en grand format connectée à l'API Strapi ou fallback mock) et liaison avec le bouton `/VEILLE` global (voir [Étape 13](./docs/technicalFrontend.md#étape-13--pages-de-veille-et-lecture-dédiée-veillehtml-articlehtml)).
- [x] **Pages de Réglementation & DevSecOps :** Création de la page liste `ReglementationDevSecOps.html` (avec lien "Lire =>>") et intégration dans `article.html` (lecture en grand format connectée à l'API Strapi ou fallback mock) et liaison avec le bouton `/REGLEMENTATION & DEVSECOPS` global (voir [Étape 14](./docs/technicalFrontend.md#étape-14--pages-de-réglementation--devsecops-reglementationdevsecopshtml-articlehtml)).
- [x] **Pages de Sécurité de l'IA :** Création de la page liste `ia.html` (avec lien "Lire =>>") et intégration dans `article.html` (lecture en grand format connectée à l'API Strapi ou fallback mock) et liaison avec le bouton `/IA` global (voir [Étape 15](./docs/technicalFrontend.md#étape-15--pages-de-sécurité-de-lia-iahtml-articlehtml)).
- [x] **Pages de GRC :** Création de la page liste `grc.html` (avec lien "Lire =>>") et intégration dans `article.html` (lecture en grand format connectée à l'API Strapi ou fallback mock) et liaison avec le bouton `/GRC` global (voir [Étape 16](./docs/technicalFrontend.md#étape-16--pages-de-gouvernance-risques--conformité-grchtml-articlehtml)).
- [x] **Pages de Recherches & Analyses :** Création de la page liste `recherches.html` (avec lien "Lire =>>") et intégration dans `article.html` (lecture en grand format connectée à l'API Strapi ou fallback mock) et liaison avec le bouton `/RECHERCHES & ANALYSES` global (voir [Étape 17](./docs/technicalFrontend.md#étape-17--pages-de-recherches--analyses-rechercheshtml-articlehtml)).
- [x] **Pagination Dynamique (Option A) :** Implémentation de la pagination côté Back-End pour toutes les pages de listes (veille, réglementation, IA, GRC, recherches) avec une taille de page fixe de 5 articles maximum, support du fallback mock local et composants visuels cyberpunk personnalisés (voir [Étape 18](./docs/technicalFrontend.md#étape-18--pagination-dynamique-côté-back-end-avec-repli-local-veille-reglementation-ia-grc-recherches) et le guide dans [technicalBackend.md](./docs/technicalBackend.md#-gestion-de-la-pagination-côté-back-end)).
- [x] **Tests E2E avec Playwright :** Configuration et écriture de 6 tests E2E robustes validant le rendu réel, les modales et l'intégration Strapi en conditions réelles (voir [Étape 9](./docs/technicalFrontend.md#étape-9--tests-de-bout-en-bout-e2e-avec-playwright-et-validation-de-la-connexion-strapi)).
- [x] **Dockerisation & Scan IaC (Software Infrastructure Security) :** Création des configurations d'exécution isolées (Dockerfiles, Nginx sécurisé, Compose) et analyse de sécurité de l'IaC avec Trivy pour bloquer la CI/CD en cas de mauvaise configuration (voir [Étape 10](./docs/technicalFrontend.md#étape-10--analyse-de-la-sécurité-de-linfrastructure-iac-scanning-avec-trivy)).
- [x] **Génération de SBOM (Software Bill of Materials) :** Inventaire automatisé CycloneDX des dépendances logicielles et système à chaque build avec stockage comme artefact (voir [Étape 11](./docs/technicalFrontend.md#étape-11--génération-automatique-de-sbom-software-bill-of-materials-avec-trivy)).
- [x] **Policy-as-Code (Gouvernance automatisée) :** Intégration de Conftest (Open Policy Agent) pour valider automatiquement la conformité des configurations IaC et des Dockerfiles par rapport aux politiques d'entreprise (voir [Étape 12](./docs/technicalFrontend.md#étape-12--policy-as-code-validation-de-la-conformité-avec-conftest)).
- [x] **Widget Ressources & Guides récents :** Ajout d'un widget latéral sur la page d'accueil fusionnant les dernières publications GRC, Réglementation et Recherches, connecté à Strapi (avec fallback mock) et stylisé avec un sous-titre blanc constant (voir [walkthrough.md](./.gemini/antigravity-ide/brain/bec466ad-7953-473e-8448-d5d52456114d/walkthrough.md)).
- [x] **Compatibilité Strapi 5 (documentId) & Troncature :** Résolution de la compatibilité Strapi 5 via les routes d'identifiants alphanumériques (`documentId`), troncature propre à 180 caractères de toutes les descriptions de listes, et documentation du processus (voir le guide dans [technicalBackend.md](./docs/technicalBackend.md#🛠️-création-manuelle-de-nouveaux-content-types-api)).
- [x] **Package d'Optimisation SEO Complet :** Ajout de la meta-description sur Strapi pour tous les articles, injection dynamique dans le `<head>` (JSON-LD structuré, Open Graph, Twitter Cards, balise canonique), création des fichiers `robots.txt` et `sitemap.xml`, et développement d'un script d'automatisation Python pour régénérer le sitemap (voir le guide complet dans [technicalBackend.md](./docs/technicalBackend.md#🔍-optimisation-seo-complète-et-référencement)).
- [x] **Optimisation SEO des Pages Statiques et Favicon :** Métadonnées SEO complètes, protection des pages privées avec `noindex` et liaison du favicon dans le `head` de l'ensemble des 15 fichiers HTML (voir le guide dans [technicalBackend.md](./docs/technicalBackend.md#🖼️-optimisation-seo-des-pages-statiques-et-favicon)).
- [x] **Compression et Conversion des Images (WebP) :** Conversion du logo et du favicon au format WebP nouvelle génération, réduction drastique du poids des images (-86% et -98%) et redirection de toutes les références de fichiers (voir le guide dans [technicalBackend.md](./docs/technicalBackend.md#🖼️-compression-et-conversion-des-images-au-format-webp)).
- [x] **Intégration de l'Authentification Réelle Strapi :** Remplacement de l'authentification simulée par un véritable appel API \`fetch\` vers l'endpoint Strapi (\`/api/auth/local\`), avec gestion complète des erreurs et tests unitaires Jest (voir [Étape 19](./docs/technicalFrontend.md#étape-19--intégration-de-lauthentification-réelle-avec-le-backend-strapi) et le guide dans [technicalBackend.md](./docs/technicalBackend.md#-authentification-réelle--gestion-des-sessions-côté-back-end)).
- [x] **Inscription et Désinscription via Strapi :** Développement de la logique d'inscription (\`handleRegister\`) et de suppression de compte (\`handleUnregister\`) interfacée avec l'API Strapi, et validation par tests Jest (voir [Étape 20](./docs/technicalFrontend.md#étape-20--inscription-et-désinscription-suppression-de-compte-avec-le-backend-strapi) et le guide dans [technicalBackend.md](./docs/technicalBackend.md#-inscription-et-désinscription-gestion-des-utilisateurs-côté-back-end)).
- [x] **Double Opt-In (Confirmation d'Email) et Intégration Brevo :** Configuration du service de messagerie Brevo sur Strapi, mise en conformité du processus d'inscription front-end (pas de connexion immédiate avant confirmation par e-mail, nettoyage des champs) et adaptation des tests Jest (voir [Étape 21](./docs/technicalFrontend.md#étape-21--double-opt-in-confirmation-demail-et-intégration-brevo) et le guide dans [technicalBackend.md](./docs/technicalBackend.md#-double-opt-in-confirmation-demail-côté-back-end)).
- [x] **Interface Dynamique de Basculement Connexion / Inscription :** Transition dynamique en pur Vanilla JS de l'unique modale d'authentification pour gérer l'inscription, avec injection à la volée du champ e-mail et adaptation du comportement de soumission, validé par tests Jest (voir [Étape 22](./docs/technicalFrontend.md#étape-22--interface-dynamique-de-basculement-connexion--inscription)).
- [x] **Envoi d'email lors de l'inscription et Correction & Persistance du Provider d'Email Brevo (TDD) :** Résolution du bug de format de l'expéditeur (\`sender.name\`) rejeté par Brevo lors de l'envoi du mail de confirmation à l'inscription. Correction figée de manière permanente via \`patch-package\` et validation par test unitaire Jest (voir [technicalBackend.md](./docs/technicalBackend.md#✉️-correction-du-provider-demail-brevo--persistance)).
- [x] **Flux Complet de Réinitialisation de Mot de Passe (« Mot de passe oublié ») :** Intégration de la demande d'e-mail avec Strapi et Brevo, création de la page frontend sécurisée \`reset-password.html\` (avec gestion du code unique d'accès), et validation complète par 10 tests unitaires Jest dédiés (voir [Étape 23](./docs/technicalFrontend.md#étape-23--flux-complet-de-réinitialisation-de-mot-de-passe-mot-de-passe-oublié) et le guide dans [technicalBackend.md](./docs/technicalBackend.md#-flux-de-réinitialisation-de-mot-de-passe-mot-de-passe-oublié-côté-back-end)).
- [x] **Espace Personnel Sécurisé (« Gérer mon espace ») :** Création de la page frontend sécurisée \`mon-espace.html\` et sa logique associée \`mon-espace.js\`. Gestion de l'affichage des informations utilisateur en lecture seule, modification sécurisée du mot de passe avec validation immédiate du nouveau token JWT et gestion de la déconnexion. Redirection de l'ancien lien \`gerer_compte.html\` et validation par 19 tests unitaires Jest et 3 tests d'intégration Playwright (voir [Étape 24](./docs/technicalFrontend.md#étape-24--espace-personnel-sécurisé-gérer-mon-espace) et le guide dans [technicalBackend.md](./docs/technicalBackend.md#-espace-personnel-sécurisé-gérer-mon-espace-côté-back-end)).
- [x] **Formulaire de Contact Sécurisé & Intégration API :** Raccordement du formulaire \`contact.html\` à un endpoint Strapi v5 dédié (\`/api/contact\`) avec honeypot, rate-limiting in-memory, protection contre les injections d'en-têtes et de scripts, et tests unitaires et E2E (voir [Étape 25](./docs/technicalFrontend.md#étape-25--intégration-et-sécurisation-du-formulaire-de-contact) et le guide dans [technicalBackend.md](./docs/technicalBackend.md#-api-de-contact--messagerie-apicontact)).
- [x] **Résolution de la Livraison d'Email & Élimination des Faux Positifs (TDD) :** Résolution des rejets de casse par Brevo, élimination des faux positifs de succès dans le contrôleur backend, sécurisation client contre les erreurs d'icônes Lucide, exemption du rate limiter local pour les tests E2E, et validation complète par tests unitaires et Playwright (voir [Étape 26](./docs/technicalFrontend.md#étape-26--résolution-de-la-livraison-demail-et-élimination-des-faux-positifs-de-contact) et le guide dans [technicalBackend.md](./docs/technicalBackend.md#-robustesse-de-livraison-demails--résolution-smtp)).
- [x] **Politique de Mot de Passe Renforcée & Unifiée (TDD) :** Implémentation d'une politique globale homogène de mot de passe (12 points de code Unicode minimum, 72 octets UTF-8 maximum, pas uniquement d'espaces, accents et espaces autorisés) validée côté frontend et backend sur les flux d'inscription, réinitialisation et changement de profil (voir [Étape 27](./docs/technicalFrontend.md#étape-27--politique-de-mot-de-passe-renforcée-et-unifiée) et le guide dans [technicalBackend.md](./docs/technicalBackend.md#-politique-de-mot-de-passe-password-policy)).
- [x] **Suppression de Compte (désinscription) & Droit à l'Effacement Sécurisé (TDD) :** Implémentation de la suppression définitive du compte et de ses données (RGPD) via l'endpoint dédié `POST /api/account/delete`, avec triple confirmation (mot de passe, `"SUPPRIMER"` et case de compréhension), protection IDOR, rate limiting, transactionnalité avec rollback et envoi d'un e-mail de confirmation post-suppression contenant la date UTC et l'UUID de transaction (voir [Étape 28](./docs/technicalFrontend.md#étape-28--suppression-de-compte-désinscription-et-droit-à-leffacement-sécurisé-tdd) et le guide dans [technicalBackend.md](./docs/technicalBackend.md#-suppression-du-compte-et-droit-à-leffacement-rgpd)).
- [x] **Sécurisation du Rendu Frontend contre les Failles DOM XSS (TDD) :** Neutralisation de l'ensemble des vecteurs de failles DOM XSS en remplaçant les injections dynamiques `innerHTML` par l'affectation sécurisée via `textContent` ou par un encodage strict d'entités HTML via `escapeHTML`. Validation robuste par tests unitaires Jest (script, onerror, SVG onload, javascript: et payloads polyglottes) et tests d'intégration E2E Playwright (voir [Étape 29](./docs/technicalFrontend.md#étape-29--sécurisation-du-rendu-frontend-contre-les-failles-dom-xss-tdd)).
- [ ] **Sécurisation des dépendances backend (SCA) (En cours — US-02) :** Application de correctifs de sécurité directs sur les packages transitifs via `overrides` dans le backend.
    - [x] **A1 — undici :** Mise à niveau vers `6.28.0` par override (client HTTP du runtime sécurisé).
    - [x] **A2 — sharp :** Mise à niveau vers `0.35.3` par override (correction de la faille critique `libvips` dans la médiathèque).
    - [x] **A3 — tar :** Résolution des failles du module d'archivage `tar` utilisé pour les exports, imports, transferts et déploiements (via `@strapi/cloud-cli -> tar` et `@strapi/data-transfer -> tar`). L'override force le passage de `tar@7.5.11` à `7.5.22`, corrigeant 6 GHSAs (dont la faille critique DoS par Gzip Bomb), avec une exposition actuelle très faible, aucune route publique n'acceptant d'archive, mais utilisation possible lors des opérations administratives d'export, d'import ou de transfert. Validé par `npm ci` stable avec conservation des patches de traduction/Brevo, build admin Strapi OK, 187 tests unitaires Jest et 24 tests E2E Playwright au vert, et test d'export réel généré, validé par script Node avec `tar@7.5.22` puis supprimé (évolution `npm audit` de 52 à 50 occurrences). Commit d'implémentation : `0e6ecfb`.
    - [x] **A4 — nodemailer :** Sécurisation de la dépendance transitive `nodemailer` (de `8.0.5` à `9.0.5`) par override. Corrige 4 GHSAs (dont la faille de lecture de fichiers locaux et SSRF via l'option `raw`). Exposition non atteignable sous la configuration actuelle (seul le provider Brevo est configuré et exécuté), mais susceptible de redevenir atteignable si le provider Sendmail ou un nouveau chemin d'accès était activé. Risque faible mais non nul lié au saut de version majeure (compatible avec l'évolution officielle de Strapi). Validé par `npm ci` stable, conservation des patches existants, build Strapi réussi, 187/187 tests Jest, 24/24 Playwright et 21/21 tests spécifiques au vert, et validation réelle des 3 flux de messagerie.
    - [ ] **A5 — ws :** (Planifié).
    - **Ressources DevSecOps :** Voir le guide technique [technicalBackend.md](./docs/technicalBackend.md#-sécurisation-des-dépendances-backend-sca), la feuille de route [DEVSECOPS_ROADMAP.md](./docs/devsecops/DEVSECOPS_ROADMAP.md), le registre des risques [DEVSECOPS_RISK_REGISTER.md](./docs/devsecops/DEVSECOPS_RISK_REGISTER.md) et la matrice de conformité [DEVSECOPS_GAP_MATRIX.md](./docs/devsecops/DEVSECOPS_GAP_MATRIX.md).
- [ ] **Déploiement :** Configuration finale de la chaîne CI/CD et mise en ligne du site.

 

## Contribution

Les contributions, signalements de bogues ou suggestions d'amélioration sont les bienvenus !

1. **Forker le dépôt :** Créez une copie de ce projet sur votre propre compte GitHub.
2. **Cloner le projet localement :**

```bash
git clone https://github.com/NicolasMagassa/cyberscop-LAB.git
```

3. **Créer une nouvelle branche :** Travaillez toujours sur une nouvelle branche en lui donnant un nom descriptif :

```bash
git checkout -b feature/nouvelle-fonctionnalite
```

4. **Effectuer et valider vos modifications (Commit) :**

```bash
git commit -m 'Description claire de la modification'
```

5. **Pousser et soumettre une Pull Request :** Poussez vos modifications sur votre fork (`git push origin feature/nouvelle-fonctionnalite`) et créez une PR sur le dépôt principal.

## Licence

Ce projet est sous licence **MIT** – Libre d'utilisation pour l'apprentissage, sans aucune garantie ni responsabilité de l'auteur.

## Remerciements

Merci aux outils open-source qui ont facilité le développement et la maintenance automatisée de cette architecture.

