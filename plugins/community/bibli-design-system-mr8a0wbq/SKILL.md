---
name: bibli-design-system
description: Concevoir des interfaces mobiles sombres pour le suivi de manhwas avec les tokens, composants, états et règles de Bibli.
user-invocable: true
---

# Bibli Design System

## What is inside

- `README.md` pour le manifeste et le workflow de réutilisation.
- `DESIGN.md` pour les règles canoniques et leur niveau de preuve.
- `colors_and_type.css` pour les fontes locales et tokens CSS.
- `preview/` pour contrôler une dimension visuelle à la fois.
- `assets/` et `fonts/` pour les fichiers source préservés.
- `source_examples/` pour les composants React originaux à forte valeur.
- `ui_kits/app/` pour une composition React navigateur prête à exécuter.
- `system/` pour les variables, tokens, kits et exemples synchronisés.

## Source context

Le système provient de `https://saifkerm.github.io/bibliotheque-manhwa` et du dépôt public `saifkerm/bibliotheque-manhwa`, commit `655938a`. Il décrit une PWA mobile dark-first en français, pas un système Apple générique. L’identifiant de registre historique est maintenu uniquement pour la mise à jour en place.

## When to use this skill

- bibliothèque personnelle, suivi de lecture, média ou catalogue mobile ;
- interfaces sombres centrées sur des couvertures et la progression ;
- filtres de statut, recherche, ajout/édition, favoris et densité de grille ;
- prototypes qui doivent conserver la voix française compacte de Bibli.

Ne pas l’utiliser tel quel pour une landing marketing claire, un tableau de bord desktop large ou un produit nécessitant plusieurs accents simultanés.

## How to use

1. Lire `README.md`, puis `DESIGN.md` en entier.
2. Charger `colors_and_type.css`.
3. Choisir une seule palette d’accent; teal est le défaut.
4. Réutiliser les rôles `AppShell`, `LibraryHeader`, `ReadingRail`, `SearchFilters`, `MangaGrid`, `ProgressCard` et `BottomNav` depuis `ui_kits/app/`.
5. Adapter les composants source vers des éléments natifs accessibles : `button`, `input`, `nav`, focus visible et cible ≥44px.
6. Vérifier les états vide, chargement, erreur, sélection, pressé et réduit-motion.
7. Pour les assets de marque, référencer `assets/icon-*.png`; ne pas redessiner le pictogramme.

## Design system highlights

- fond radial aubergine-noir mesuré ;
- Plus Jakarta Sans pour le corps, Space Grotesk pour les signaux ;
- surfaces `#17151f`, bordures blanches 6–7%, rayons 13–20px ;
- accent teal `#22c1a6`, avec variantes utilisateur contrôlées ;
- progression et statut comme information de premier rang ;
- coque mobile 480px, rail horizontal et grille 2/3 colonnes ;
- mouvements 150–400ms, avec mode réduit.

## Garde-fous

- Ne pas réintroduire les tokens Apple bleus du premier passage.
- Ne pas inventer de statistiques ou de titres de manhwa.
- Ne pas transformer toutes les surfaces en cartes flottantes.
- Ne pas copier les `div onClick` du code source : conserver le comportement, améliorer la sémantique.

## Provenance

Formalized by Open Design from candidate ae67c79f-2676-4036-8ef3-62741264ac17.
