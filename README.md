<p align="left"><img src="logo-progen.svg" alt="ProGen" height="48"></p>

# ProGen — Générateur de supports professionnels

**ProGen** est une suite web **100 % autonome et marque-blanche** pour générer des supports d'identité professionnelle directement dans le navigateur — sans backend, sans inscription et utilisable hors-ligne.

## Outils inclus

1. **Générateur de Badges (`badges.html`)**
   - Format standard **CR80 (54 × 85,6 mm)**.
   - Mode **Badge personnel** (photo importable/glisser-déposer, zoom et recadrage interactif, auto-ajustement des textes longs).
   - Mode **Badges visiteurs** en série numérotée (jusqu'à 200 badges par lot).
   - **Mockup 3D réaliste** interactif (porte-badge rigide, tour de cou aux couleurs de l'entreprise, rotation libre 360°).
   - Export **PDF 600 dpi** (recto + verso) et impression directe.

2. **Générateur de Cartes de Visite (`cartes-visite.html`)**
   - Format standard **85 × 55 mm** (paysage).
   - Onglets **Carte nominative** et **Carte entreprise** (mobile, fixe, e-mail, site web, adresse, métiers).
   - **Mockup 3D réaliste** interactif (recto/verso + rotation auto).
   - Export **PDF imprimeur (85 × 55 mm, 600 dpi)** et **Planche A4 (10 cartes recto-verso avec traits de coupe)**.

3. **Générateur de Signatures E-mail (`signature.html`)**
   - Signature HTML en tableaux compatible **Outlook (Windows/Mac)**, **Gmail** et **Apple Mail** (3 styles).
   - Copie riche en 1 clic (`Copier la signature`) et export `.html`.

4. **Générateur de Calendriers Clients (`calendrier.html`)**
   - Mode **Annuel (12 mois A4 paysage)** ou **Mensuel chevalet de bureau (12 pages PDF)**.
   - Jours fériés configurables (Sénégal, France, Aucun), 4 styles, couleurs par design et **Mockup 3D Chevalet** à spirale.

5. **Générateur de Carnet / Bloc-notes & Stylo (`carnet-stylo.html`)**
   - Couverture A5 recto-verso (4 styles + couleurs par design) et pages intérieures personnalisables (lignées, quadrillées 5×5, pointillées, blanches).
   - **Stylo publicitaire assorti** (gravure personnalisée, finition chrome/or/noir, couleur du corps) présenté dans un **Mockup 3D Coffret**.
   - Export **PDF A5 imprimeur** (3 pages : recto, verso, page intérieure).

## Personnalisation multi-entreprises

Configurez une seule fois le profil de votre entreprise depuis la page d'accueil (`index.html`) ou dans le panneau **Personnaliser l'entreprise** de n'importe quel outil :
- Nom de l'entreprise, raison sociale, slogan, expertises, coordonnées.
- **Logo personnalisé** (PNG/JPG/SVG) et **charte couleurs** (principale + accent).
- Sauvegarde automatique locale (`localStorage`) + **Export / Import JSON** pour partager un profil d'entreprise.

## Déploiement sur GitHub Pages

1. Créez un nouveau dépôt sur GitHub et poussez le contenu de ce dossier (`index.html`, `badges.html`, `cartes-visite.html`, `signature.html`, `README.md`).
2. Dans **Settings → Pages**, sélectionnez la branche `main` et le dossier `/ (root)`.
3. Votre suite sera accessible en ligne à l'adresse `https://massambxa.github.io/ProGen/`.

## Technologies

- HTML5 / CSS3 / JavaScript Vanilla (zéro build, zéro dépendance serveur)
- [html2canvas](https://html2canvas.hertzen.com/) v1.4.1 & [jsPDF](https://github.com/parallax/jsPDF) v2.5.1 embarqués pour l'export PDF 600 dpi hors-ligne.
