# 🌟 Pas à Pas – Aide à l'éducation scolaire

**Pas à Pas** est une application web éducative et bienveillante, spécialement pensée pour accompagner les enfants (notamment les enfants autistes ou ayant des besoins éducatifs particuliers) dans leur quotidien scolaire, la gestion de leurs émotions et leurs premiers apprentissages[cite: 1].

L'application est conçue en **un seul fichier HTML autonome** (zéro dépendance, hors-ligne, respectueux de la vie privée)[cite: 1].

---

## ✨ Fonctionnalités principales

### 🧩 6 modules ludiques et adaptés
* **🗓️ Mon planning :** Un emploi du temps visuel permettant à l'enfant de voir ce qu'il fait *maintenant* et ce qui arrive *ensuite*[cite: 1]. L'adulte peut personnaliser, ajouter ou réinitialiser les étapes de la journée[cite: 1].
* **😊 Mes émotions :** Un outil d'expression pour identifier son état émotionnel (content, triste, en colère, peur, trop de bruit, fatigué) avec des propositions d'actions adaptées et un accès direct au coin calme[cite: 1].
* **⏳ Minuteur visuel :** Un chronomètre circulaire (1, 2, 5 ou 10 minutes) permettant de matérialiser concrètement le temps qui passe[cite: 1].
* **🔢 Compter :** Un mini-jeu de dénombrement de 1 à 10 avec des objets visuels[cite: 1].
* **📖 Lire :** Un mini-jeu d'association entre un pictogramme/emoji et le mot correspondant[cite: 1].
* **🌿 Coin calme :** Une bulle de respiration animée guidant l'enfant sur un rythme lent (*Inspire… / Souffle…*) pour favoriser l'apaisement[cite: 1].

### 👨‍👩‍👧 Espace Parents & Personnalisation sensorielle
Protégé par une petite opération mathématique, l'espace parents permet d'adapter l'interface aux besoins sensoriels et cognitifs de chaque enfant[cite: 1] :
* **5 profils préconfigurés (points de départ) :**
  * *Très sensible aux stimulations* (couleurs douces, aucun mouvement, aucun son)[cite: 1]
  * *Équilibré* (animations douces, sans son)[cite: 1]
  * *Recherche de stimulations* (couleurs vives, effets 3D, confettis, sons doux)[cite: 1]
  * *Peu ou pas de lecture* (pictogrammes seuls, grands éléments, choix réduits)[cite: 1]
  * *Lecteur à l'aise* (textes complets)[cite: 1]
* **Réglages fins :**
  * Niveau d'animations et d'effets 3D (respecte également le réglage système `prefers-reduced-motion`)[cite: 1].
  * Mode d'affichage : pictogrammes seuls, pictogrammes + mots, ou mots en priorité[cite: 1].
  * Rappel de pause automatique (toutes les 10, 15 ou 20 minutes)[cite: 1].
  * Activation/désactivation des sons doux (générés via Web Audio API), de la taille du texte, de la réduction des choix (2 réponses au lieu de 3 ou 4) et du système d'étoiles de récompense[cite: 1].
  * Sélection des modules visibles sur l'écran d'accueil[cite: 1].

---

## 🚀 Installation et utilisation

Aucune installation complexe ni serveur n'est requis :

1. **Télécharger** le dépôt ou simplement le fichier `index.html`.
2. **Ouvrir** le fichier `index.html` directement dans n'importe quel navigateur web moderne (Chrome, Firefox, Safari, Edge) sur ordinateur, tablette ou smartphone.
3. L'application fonctionne **100 % hors-ligne**[cite: 1].

---

## 🛠️ Architecture technique & Vie privée

* **Stack :** HTML5, CSS3 (Variables CSS, Grid, Flexbox, Animations), JavaScript Vanilla (ES6+)[cite: 1].
* **Audio :** Synthèse sonore légère via l'API native `AudioContext` (aucun fichier audio externe requis)[cite: 1].
* **Confidentialité totale :** Aucune donnée n'est envoyée sur Internet. Les réglages, le planning et les étoiles sont sauvegardés localement sur l'appareil via `localStorage`[cite: 1].
* **Accessibilité :** Navigation clavier prise en charge (`:focus-visible`), attributs ARIA (`aria-live`, `aria-label`, `role="timer"`), et prise en compte de la réduction des animations du système d'exploitation[cite: 1].

---

## 🤝 Contribution

Les suggestions d'amélioration, nouveaux mots/pictogrammes ou retours d'expérience de parents et d'enseignants sont les bienvenus ! N'hésitez pas à ouvrir une *Issue* ou à proposer une *Pull Request*.

---

## 📄 Licence

Ce projet est distribué sous licence MIT – libre d'utilisation, de modification et de partage à des fins éducatives ou personnelles.
