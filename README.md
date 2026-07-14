# 🏗️ FOREST-ING (Solutions Techniques) - Site Web Premium

Ce dépôt contient le code source du site vitrine haut de gamme de la firme **FOREST-ING**, dirigée par **Zachari Foresmy**, spécialisée dans l'ingénierie, la topographie et la construction en Haïti et dans la Caraïbe.

Le site a été conçu avec une esthétique premium, moderne et technologique, optimisée pour inspirer confiance auprès des clients publics, privés et institutionnels (ONG, Ministères, etc.).

---

## 🚀 Fonctionnalités Clés

*   **Design Premium** : Thème sombre (Deep Space Navy), accents cyan et bleu électrique, effets de transparence (Glassmorphism), et animations fluides au survol et au scroll.
*   **100% Sémantique & Léger** : Développé en HTML5, CSS3 (Variables, Grids) et Vanilla JS. Aucune bibliothèque lourde externe pour garantir une vitesse de chargement instantanée (Lighthouse >95).
*   **Responsive Design** : Optimisation complète pour mobiles, tablettes et grands écrans avec menu mobile burger rétractable.
*   **SEO Optimisé** : Métadonnées complètes, balises Open Graph configurées pour un partage optimal (LinkedIn, WhatsApp, etc.).
*   **Galerie interactive** : Portfolio filtrable par type de projet avec visionneuse (Lightbox) intégrée.
*   **Validation de formulaire** : Formulaire de contact dynamique avec labels flottants et retours d'état de soumission.

---

## 📂 Structure des Fichiers

```text
├── index.html            # Page d'accueil (Héro, stats, piliers, témoignages)
├── about.html            # Page "À propos" (Mission, vision, équipe)
├── services.html         # Page "Services" (Fiches techniques détaillées)
├── portfolio.html        # Page "Réalisations" (Galerie filtrable et Lightbox)
├── contact.html          # Page "Contact" (Formulaire, carte de Delmas)
├── README.md             # Ce document de documentation
├── .gitignore            # Fichier d'exclusion Git
└── assets/
    ├── css/
    │   └── style.css     # Charte graphique globale et composants UI
    ├── js/
    │   └── main.js       # Logique interactive et animations
    └── images/
        ├── logo.svg      # Logo principal vectoriel
        ├── logo-icon.svg # Emblème FI vectoriel (Favicon)
        └── *.jpg         # Images d'illustration haute résolution (Drones, chantiers...)
```

---

## ⚡ Déploiement sur GitHub Pages (Gratuit & Instantané)

Puisque ce site est entièrement statique, vous pouvez l'héberger gratuitement sur **GitHub Pages** en moins de 2 minutes :

1.  Créez un nouveau dépôt public sur votre compte GitHub (ex: `forest-ing-site`).
2.  Poussez les fichiers de ce dossier vers votre dépôt GitHub :
    ```bash
    git init
    git add .
    git commit -m "Initial commit - Site Web FOREST-ING"
    git branch -M main
    git remote add origin https://github.com/VOTRE_NOM_UTILISATEUR/forest-ing-site.git
    git push -u origin main
    ```
3.  Sur GitHub, allez dans les **Settings** (Paramètres) de votre dépôt.
4.  Dans le menu de gauche, cliquez sur **Pages**.
5.  Sous **Build and deployment** > **Branch**, sélectionnez `main` (ou `root`) et cliquez sur **Save**.
6.  Votre site sera publié à l'adresse : `https://VOTRE_NOM_UTILISATEUR.github.io/forest-ing-site/`.
