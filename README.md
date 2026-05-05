# 🗡️ Dernier Rempart — Survival Roguelike

Un jeu de survie roguelike 2D en HTML5/Canvas pur. Aucune dépendance, un seul fichier.

![Game Screenshot](docs/screenshot.png)

## 🎮 Jouer

Ouvrez simplement `index.html` dans un navigateur — aucune installation requise.

**Démo en ligne :** `[à compléter après déploiement GitHub Pages]`

## 🕹️ Contrôles

| Action | Clavier | Mobile |
|---|---|---|
| Déplacement | WASD / Flèches | Joystick 1 doigt |
| Esquive | ESPACE | 2ème doigt |
| Pause | P / Échap | — |

## ⚔️ Mécaniques

- **Vagues d'ennemis** avec difficulté croissante
- **5 types d'ennemis** : Goule, Guêpe, Colosse, Archer, Kamikaze
- **5 boss** à chaque vague ×5, avec phase 2 à 50% HP
- **12 compétences** déblocables au level-up
- **Boutique** entre les vagues
- **Monde explorable** 2400×1600 avec minimap
- **Revival** à la mort (or ou publicité)
- **Achats in-app** simulés (pièces d'or)

## 🌍 Univers prévus

- [ ] ❄️ Toundra Maudite
- [ ] 🌋 Enfer Volcanique  
- [ ] 🏜️ Désert des Âmes
- [ ] 🌿 Forêt Corrompue
- [ ] 💀 Nécropole Éternelle

## 📱 Android / iOS

Packageable via [PWABuilder](https://www.pwabuilder.com/) ou Capacitor.
Remplacer `watchAdForGold()` / `buyCoinPack()` par vos SDK natifs (AdMob, Google Play Billing).

## 🏗️ Architecture

```
index.html          ← jeu complet (HTML + CSS + JS dans un seul fichier)
docs/               ← screenshots, notes de design
assets/             ← futurs sprites, sons, tilesets par univers
src/                ← version modulaire (à venir)
```

## 🗺️ Roadmap

- [ ] Refonte graphique (sprites Canvas2D détaillés)
- [ ] Système d'univers (biomes avec palettes et ennemis uniques)
- [ ] Effets sonores & musique
- [ ] Sauvegarde localStorage
- [ ] Leaderboard
- [ ] Version modulaire ES modules

## 📄 Licence

MIT — libre d'utilisation et de modification.
