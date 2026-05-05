# Design des Univers

## Structure d'un univers

Chaque univers définit :
- `palette` : couleurs du sol, obstacles, ciel
- `enemies` : pool d'ennemis spécifiques
- `boss` : boss thématique
- `mechanic` : mécanique environnementale unique

---

## Toundra Maudite
- **Palette** : glace (#b8d4e8), nuit (#2c4a6e), neige (#ffffff)
- **Sol** : carreaux de glace craquelée avec reflets bleutés
- **Obstacles** : stalactites, ruines gelées, congères
- **Ennemis** : Loup de Givre, Golem de Glace, Spectre des Neiges
- **Boss** : Reine des Frimas — gèle le joueur 2s
- **Mécanique** : inertie glissante, blizzard réduit la visibilité

## Enfer Volcanique
- **Palette** : roche (#1a0500), lave (#ff4500), braise (#ff8c00)
- **Sol** : roche noire avec veines de lave lumineuses
- **Obstacles** : colonnes de basalte, geysers périodiques
- **Ennemis** : Démon de Braise, Goule de Magma, Chauve-souris Enflammée
- **Boss** : Seigneur Igné — invocateur de météores
- **Mécanique** : zones de lave (-5 PV/s), geysers aléatoires

## Désert des Âmes
- **Palette** : sable (#c8a96e), roche (#8b6914), ciel (#ff9933)
- **Sol** : sable texturé avec dunes et pierres
- **Obstacles** : pyramides, obélisques, sphinx
- **Ennemis** : Scarabée Géant, Momie (régénère HP), Cobra Venimeux
- **Boss** : Pharaon Maudit — invoque des momies
- **Mécanique** : mirages (faux coffres piégés), tempête de sable

## Forêt Corrompue
- **Palette** : ombre (#0d1f0d), feuilles (#1a5c1a), corruption (#7fff00)
- **Sol** : terre sombre avec racines et champignons lumineux
- **Obstacles** : troncs géants, champignons, lianes
- **Ennemis** : Araignée Venimeuse, Plante Carnivore, Esprit de Forêt
- **Boss** : Arbre-Démon — projette des épines en cercle
- **Mécanique** : zones de poison (ralentit + -HP)

## Nécropole Éternelle
- **Palette** : nuit (#0f0f1a), magie (#6a0dad), os (#c8c8d4)
- **Sol** : dalles de pierre tombale, herbe morte
- **Obstacles** : mausolées, croix, catafalques
- **Ennemis** : Squelette (rapide), Zombie Blindé (tank), Banshee (invisible)
- **Boss** : Grand Nécromancien — ressuscite les morts
- **Mécanique** : ennemis tués ressuscitent après 8s
