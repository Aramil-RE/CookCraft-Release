# CookCraft — Mise en Place

Application web moderne d'aide à la cuisine guidée étape par étape, pensée pour être rapide, fluide et utilisable hors ligne sur **iPhone (iOS)**, **iPad (iPadOS)**, **Android**, **Windows** et **macOS**.

## Fonctionnalités principales

- **Parcours fluide en 3 temps** :
  - **Mon frigo** : appareils de cuisson & ustensiles (avec mémorisation de l'équipement de base), ingrédients catégorisés, dictée vocale en français, priorité anti-gaspillage, portions (**1 à 10 personnes**) et mode rapide.
  - **Catalogue complet de recettes** : tri par *meilleure correspondance*, *mes ingrédients*, *mes appareils* ou *rapidité*, filtres *100 % mon frigo*, *≤ 20 min*, *Végan* (certifié), *Équilibré*, *Gourmand & léger*, cuisine du monde, niveau d'épice, exclusion d'allergènes, favoris et recettes en attente.
  - **Mode Cuisine Pas-à-Pas** : vue guidée, températures exactes, repères visuels, astuces contextuelles, minuteurs multiples nommés sans dérive, conversion multi-appareils (Four ↔ Air Fryer ↔ Cookeo ↔ Poêle) et garde-écran actif (*Screen Wake Lock*).
- **Fiche d'information détaillée** : un clic sur n'importe quelle carte ouvre la fiche complète du plat (photo, temps actif/passif, calories par part, allergènes et liste des ingrédients avec **recalcul en temps réel** selon le nombre de portions) sans lancer le mode cuisine.
- **Agenda de la semaine** : planification intuitive des repas sur la semaine avec calcul automatique du **total de calories par jour**.
- **Espace exclusif Noël** *(actif automatiquement du 1er décembre au 1er janvier, réglable dans Options)* : catalogue dédié de **40 recettes festives** (Apéro, Entrées, Plats, Accompagnements, Desserts & Bûches), préférences séparées du quotidien (convives jusqu'à **16 personnes**, budget, *faisable la veille*, *sans alcool*, *sans poisson / fruits de mer*, *végétarien*), ambiance hivernale, guirlande lumineuse, flocons discrets et écran de chargement spécial avec Léon.
- **Confidentialité & hors ligne** : profil chiffré localement (AES-256), recettes personnelles, favoris, agenda et sélections conservés automatiquement entre chaque mise à jour.

---

## Notes de mise à jour

### v0.2.27 — Photos culinaires haute qualité & animations fluides 60 fps
- Refonte qualitative de **31 photos culinaires** (Noël et catalogue principal) avec une lumière éditoriale homogène et une correspondance fidèle : bûches de Noël (chocolat-praliné et vanille-framboise-spéculoos), carottes glacées au miel (sans viande), purée de patate douce noisette, haricots verts aux amandes grillées, rôti de bœuf en croûte d'herbes, gratin dauphinois doré, velouté de potimarron, cabillaud poêlé, poulet crémeux aux champignons, pâtes crémeuses blanches, pâtes au saumon, lentilles corail, saucisses aux lentilles, tartiflette gratinée, porridge aux fruits rouges, quesadillas, boulettes sauce tomate, wok de légumes, riz sauté, omelette, mousse au chocolat, foie gras sur pain d'épices, etc.
- Optimisation complète des **animations à 60 fps** (accélération GPU `translate3d` / `scaleX`, rendu différé `content-visibility` des cartes hors écran, suppression des filtres coûteux sur la guirlande et la neige, cascade allégée sur les premières cartes visibles et réponse tactile instantanée sur mobile).

### v0.2.26 — Liste de courses depuis l'Agenda (Midi, Soir & Semaine)
- Ajout d'un bouton **Liste de courses** directement sur chaque créneau **Midi** et **Soir** de l'agenda dès qu'une recette y est ajoutée, ainsi qu'un accès rapide pour toute la semaine.
- Génération automatique de la liste classée par **rayon** (fruits & légumes, viandes, poissons & œufs, crèmerie, épicerie, épices), avec fusion des quantités identiques, ajustement du nombre de parts en direct, repérage/masquage des ingrédients déjà dans **Mon frigo**, cases à cocher, copie et partage natif.

### v0.2.25 — Photos saumon/poisson/accompagnements & affichage propre des ingrédients
- Ajout d'une photo dédiée **saumon glacé soja-miel, riz & brocoli** et remplacement de l'ancienne photo de saumon (qui affichait des petits pois et pommes de terre).
- Remplacement des photos de **cabillaud**, **pommes de terre rôties** et **tofu croustillant** pour supprimer les garnitures ou sauces hors sujet.
- Correction des doublons d'unités dans la liste d'ingrédients (ex. *« 2 pavés de saumon »* au lieu de *« 2 pavés Pavés de saumon »*, *« 1 gousse d'ail râpée »* au lieu de *« 1 gousse Gousse d'ail râpée »*) avec accord singulier/pluriel automatique.

### v0.2.24 — Photos dédiées lentilles corail & saucisses aux lentilles
- Ajout de photos dédiées vérifiées pour les **veloutés/dahls de lentilles corail** et les **saucisses mijotées aux lentilles & carottes**.
- Suppression de l'ancienne photo contenant des petits pois.

### v0.2.23 — Précision des correspondances photo-recette
- Correction des cas subtils : brochettes sucré-salé, quiche sans pâte, pâtes au saumon vs crevettes/thon, crème de brocoli, tortilla espagnole, Mac & Cheese et croques végétariens.

### v0.2.22 — Audit & précision des calories (1 227 recettes)
- Vérification complète des estimations caloriques sur l'ensemble du catalogue, des recettes de Noël et de la Terre du Milieu.
- Prise en compte exacte des unités (`rouleau` de pâte feuilletée, `branches`, `bouquet`, `sachet`), des poids par pièce (magret entier, grains de raisin, biscuits, noix de Saint-Jacques, mini blinis) et des ingrédients de fête (foie gras, mascarpone, crème entière 30 %, châtaignes, Comté, blancs/jaunes d'œufs).

### v0.2.21 — Banque de photos haute précision
- Extension à **88 photos culinaires vérifiées visuellement** pour refléter fidèlement la sauce, la couleur et la protéine de chaque plat (pesto vert basilic, pâtes crémeuses sans lardons, émincé/filets/tenders de poulet, saumon cuit, poisson blanc, tacos, quesadillas, burritos, chili, shakshuka, bowls, veloutés verts, etc.).

### v0.2.19 – v0.2.20 — Photos sur l'ensemble du catalogue
- Intégration des photos sur toutes les cartes et fiches détaillées du catalogue principal, tout en conservant un fonctionnement 100 % hors ligne.
- Sécurité stricte empêchant toute photo de viande ou de poisson sur les recettes végétariennes et véganes.

### v0.2.18 — Confort de lecture & Mode Cuisine épuré
- Correction du défilement tactile de la fiche recette sur mobile/iOS (défilement fluide d'un seul bloc avec boutons *Agenda* et *Cuisiner* épinglés en bas).
- Retrait du champ IA en mode Cuisine pour une lecture plus claire des étapes.

### v0.2.17 — Photos des 40 plats de Noël & certification Végan
- Intégration d'une photo dédiée pour chacun des **40 plats de Noël** (cartes et fiches détaillées).
- Renforcement et audit strict de la détection **Végan** : zéro faux positif sur l'ensemble de l'application.

### v0.2.15 – v0.2.16 — Ambiance Noël complète & mises à jour automatiques
- Mise à jour automatique de l'application web dès qu'une nouvelle version est disponible (sans interrompre une cuisson en cours).
- Écran de chargement de Noël avec **Chef Léon portant sa toque de Noël** (au premier plan), flocons de neige discrets sur tout l'écran et guirlande de sapin enrichie.
- Période saisonnière unifiée automatiquement du **1er décembre au 1er janvier inclus**.
- Catalogue de Noël porté à **40 recettes** (8 par catégorie).

### v0.2.9 – v0.2.14 — Lancement de l'onglet exclusif Noël
- Création de l'onglet **Noël** avec catalogue dédié, préférences séparées (convives jusqu'à 16, budget, faisable la veille, filtres alimentaires), thème vert sapin & or, logo de Noël et guirlande animée au sommet.
- Compteurs d'onglets synchronisés en direct avec les filtres actifs.

### v0.2.8 — Quantités d'eau & bouillon au Cookeo
- Audit de toutes les recettes compatibles Cookeo et ajustement des volumes d'eau et de bouillon (minimum 200 ml sous pression, 480–720 ml sur les One-Pot selon féculents et lentilles sèches) pour éviter toute cuisson sèche.

### v0.2.2 – v0.2.7 — Fiche recette, animations fluides & conservation des données
- Nouvelle fiche d'information détaillée accessible au clic sur chaque carte, avec recalcul en temps réel des ingrédients et rendu fluide via portail.
- Conservation automatique de toutes les sélections utilisateur (appareils, ingrédients, portions, filtres) entre chaque mise à jour.
- Transitions fluides entre les écrans et animation en relief des **Portes de Durin** pour la Terre du Milieu.
- Correction du système de mise à jour autonome et pastille discrète sur l'accueil.
