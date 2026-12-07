# Politique ETFPA 2026–2035

Application web et mobile de restitution de la **Politique de l'Enseignement Technique, de la Formation Professionnelle et de l'Apprentissage 2026–2035** (République de Côte d'Ivoire, METFPA).

**Site :** https://jfc2026.github.io/Politique-ETFPA-2026-2035/

## Installer l'application
L'application s'installe sur ordinateur et sur téléphone, puis fonctionne sans connexion.
- **Ordinateur (Chrome, Edge)** : bouton « Installer » de l'application, ou icône d'installation dans la barre d'adresse.
- **Android (Chrome)** : bouton « Installer », ou menu ⋮ puis « Installer l'application ».
- **iPhone / iPad (Safari)** : Partager, puis « Sur l'écran d'accueil ».

## Contenu technique
- `index.html` : l'application (page unique)
- `manifest.webmanifest`, `icons/` : identité de l'application installée
- `sw.js` : mise en cache hors ligne. **Changer `VERSION` à chaque mise à jour du contenu.**
- `vendor/chart.umd.js` : Chart.js 4.4.1 embarqué (aucun appel externe)

Développé par **STRATEGEO**.
