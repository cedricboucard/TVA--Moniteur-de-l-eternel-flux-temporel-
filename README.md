<div align="center">

# 🕰️ TVA // Moniteur de l'Éternel Flux Temporel

**Un poste de surveillance rétro-futuriste façon années 70, inspiré de la Time Variance Authority (série *Loki*).**
Observez l'Éternel Flux Temporel en temps réel, traquez les branches Nexus avant qu'elles ne franchissent la ligne rouge… et élaguez-les d'une charge de reset.

![HTML5 Canvas](https://img.shields.io/badge/HTML5-Canvas-E34F26?logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?logo=javascript&logoColor=black)
![Web Audio API](https://img.shields.io/badge/Web%20Audio-API-FF9900)
![Vite](https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white)
![Aucune dépendance runtime](https://img.shields.io/badge/runtime-0%20d%C3%A9pendance-success)
[![Licence MIT](https://img.shields.io/badge/licence-MIT-blue)](LICENSE)

### [🚀 Lancer le moniteur en ligne](https://cedricboucard.github.io/TVA--Moniteur-de-l-eternel-flux-temporel-/)

</div>

---

## 📺 Aperçu

![Le moniteur TVA en pleine alerte Nexus : trois branches franchissent la ligne rouge](docs/apercu.png)

<p align="center"><em>Alerte Nexus : trois branches ont franchi la ligne rouge, une charge de reset s'impose.</em></p>

Le moniteur reproduit un terminal CRT ambré : balayage, scanlines, vignettage, typographies *VT323* et *Share Tech Mono*. Au centre, l'**Éternel Flux Temporel** ondule, tissé de filaments d'énergie et de particules de chronons. Des branches divergentes en naissent spontanément, chacune rattachée à une époque et un lieu, et dérivent vers la **ligne rouge**. À vous d'intervenir avant l'événement Nexus.

## ✨ Fonctionnalités

### 🌌 Visualisation du flux (Canvas HTML5)
- **Éternel Flux Temporel animé** : 9 filaments entrelacés et ~60 particules de chronons dérivant le long de la ligne.
- **Branches divergentes** générées automatiquement, chacune avec un secteur, une époque (de 1549 à 2099) et un lieu (*Lamentis-1, Pompéi-79, Oshkosh, Vormir…*).
- **Lignes rouges** (*REDLINE THRESHOLD // PROHIBITED*) : une branche qui les franchit devient un événement Nexus critique.
- **Grille de calibration**, flashs d'origine, braises de dissolution et ondes de choc violettes lors d'un reset.
- Rendu net sur écrans haute densité (gestion du `devicePixelRatio`) et redimensionnement automatique.

### 📊 Console de l'opérateur
| Panneau | Contenu |
|---|---|
| **Télémétrie temporelle** | Branches actives, indice de variance (%), stabilité du multivers (%), sur des jauges LED segmentées |
| **Journal d'événements** | Flux horodaté et auto-défilant, trois niveaux : `info`, `warn`, `critical` |
| **Commandes d'intervention** | Déclencher un Nexus, lancer une charge de reset, passer en écran de veille |

L'en-tête affiche un chronomètre standard et le **statut global du flux** (stable / alerte / critique).

### 🔍 Inspection interactive
- Un **réticule** suit la souris sur le canevas.
- Survolez l'extrémité d'une branche puis **cliquez** : le journal affiche son analyse (secteur, époque, lieu, pourcentage d'écart).

### 🔊 Synthétiseur rétro (Web Audio API)
Tous les sons sont **synthétisés en direct** (oscillateurs, filtres, enveloppes), sans aucun fichier audio : clics, ping de nouvelle branche, alarme Nexus, charge de reset. Le son est **coupé par défaut** et s'active via le bouton `[ SON : COUPÉ ]`.

### 🖥️ Mode écran de veille
Masque l'interface pour ne laisser que le flux en plein écran, comme une borne de surveillance.

## ⌨️ Raccourcis clavier

| Touche | Action |
|:---:|---|
| `N` | Déclencher un **événement Nexus** (branche forcée vers la ligne rouge) |
| `R` | Lancer une **charge de reset** : élague toutes les branches actives |
| `V` | Activer / désactiver le **mode écran de veille** |
| `Échap` | Quitter l'écran de veille (un clic n'importe où fonctionne aussi) |

## 🚀 Démarrage rapide

### Option 1 : en ligne
Le moniteur est déployé sur GitHub Pages : **<https://cedricboucard.github.io/TVA--Moniteur-de-l-eternel-flux-temporel-/>**

### Option 2 : sans installation
Toute l'application tient dans **un seul fichier** : `index.html` (HTML + CSS + JavaScript vanilla).
Ouvrez-le directement dans votre navigateur. C'est tout.

### Option 3 : avec le serveur de développement Vite

**Prérequis :** [Node.js](https://nodejs.org/) 18+.

```bash
git clone https://github.com/cedricboucard/TVA--Moniteur-de-l-eternel-flux-temporel-.git
cd TVA--Moniteur-de-l-eternel-flux-temporel-
npm install
npm run dev
```

Puis ouvrez <http://localhost:3000>.

| Script | Rôle |
|---|---|
| `npm run dev` | Serveur de développement sur le port 3000 |
| `npm run build` | Build de production dans `dist/` |
| `npm run preview` | Prévisualisation du build |
| `npm run lint` | Vérification TypeScript (`tsc --noEmit`) |

## 🗂️ Structure du projet

```
.
├── index.html        # ⭐ L'application complète : interface, styles CRT, moteur Canvas, synthé audio
├── vite.config.ts    # Serveur de dev / build
├── tsconfig.json
├── package.json
└── metadata.json     # Métadonnées du projet AI Studio
```

> ℹ️ Aucun framework, aucune API externe : le moniteur est écrit en JavaScript vanilla et Vite ne sert qu'au serveur de développement et au build.

## 🛠️ Sous le capot

- **Boucle d'animation** pilotée par `requestAnimationFrame`, avec un temps de simulation indépendant de la fréquence d'affichage.
- **Branches** modélisées comme des courbes paramétriques : progression, direction (haut/bas, équilibrée automatiquement), portée cible et espacement minimal entre les origines.
- **Télémétrie lissée** : variance et stabilité convergent en douceur vers leurs valeurs cibles plutôt que de sauter.
- **Journal** plafonné à 80 entrées dans le DOM pour rester fluide sur la durée.
- **Accessibilité** : régions ARIA (`role="log"`, `aria-live`), `aria-pressed` sur le bouton audio, overlays décoratifs marqués `aria-hidden`.

## 🎨 Palette

| Couleur | Hex | Usage |
|---|---|---|
| 🟧 Ambre | `#FF9900` | Couleur principale du terminal |
| 🟨 Ambre vif | `#FFCC33` | Accents, cœur du flux |
| 🟥 Rouge alerte | `#FF2A00` | Ligne rouge, alertes critiques |
| 🟪 Violet reset | `#C77DFF` | Ondes de charge de reset |
| ⬛ Vide | `#0A0602` | Fond |

## 📄 Licence

Le code est distribué sous licence **MIT** : voir le fichier [LICENSE](LICENSE).
Vous pouvez l'utiliser, le modifier et le redistribuer librement, à condition de conserver la mention de copyright.

## ⚖️ Avertissement

Projet de fan, non officiel et sans but commercial. La licence MIT couvre uniquement le code de ce dépôt. *Loki*, la Time Variance Authority et les éléments associés sont la propriété de Marvel Studios / Disney. Aucun élément graphique ou sonore original de la série n'est utilisé : tout est dessiné en Canvas et synthétisé en code.

## 👤 Auteur

**Cédric Boucard** : [@cedricboucard](https://github.com/cedricboucard)

<div align="center">

*« Pour tout le temps. Toujours. »*

</div>
