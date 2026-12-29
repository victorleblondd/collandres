# Collandres — proposition de site internet pour la commune

Proposition de site internet pour la commune de Collandres (Cantal, 15400), sur le modèle du site de
[Saint-Bonnet-de-Condat](https://saint-bonnet-de-condat.fr/), publiée avec GitHub Pages :
https://victorleblondd.github.io/collandres/

La commune n'a pas de site internet à ce jour. Tant que la mairie n'a pas adopté la proposition
(`proposition: true` dans `_config.yml`), chaque page affiche un bandeau « Proposition de site internet »,
le site n'est pas référencé par les moteurs de recherche et les mentions légales sont au nom de l'auteur
de la proposition.

GitHub construit le site automatiquement (Jekyll) à chaque modification de la branche `main`.
Aucune installation n'est nécessaire.

## Sources des contenus

- Les informations publiées par la mairie (relevées le 29 décembre 2026) : avis, affichage légal, coordonnées ; l'annuaire de l'administration Service-Public (fiche modifiée le 27 octobre 2026) : coordonnées et horaires.
- Le Répertoire national des élus (consulté le 29 décembre 2026) : le conseil municipal élu le 15 mars 2026 et le délégué au conseil communautaire ; la base nationale des intercommunalités (Banatic) : les groupements dont la commune est membre.
- L'Insee (population municipale 2025), le Journal officiel et le répertoire Sirene (associations), l'AFM-Téléthon et l'office de tourisme (animations de décembre 2026), l'API Découpage administratif (superficie), l'IGN (altitude du bourg et du suc de Rond) et Wikipédia (altitudes extrêmes, communes voisines, nom occitan, Espinasse, cascade du pont d'Aptier, carrière de Chadefaux).
- Le contrôle sanitaire de l'eau (ministère de la Santé, base Hub'Eau : prélèvements du 8 septembre 2026) et VigiEau (sécheresse, consulté le 29 décembre 2026).
- La base Mérimée du ministère de la Culture (église Saint-Martin, PA00093498) ; Monumentum et Geneawiki, d'après la base Palissy (mobilier de l'église).
- Déribier du Châtelet, *Dictionnaire statistique du département du Cantal*, 1824, p. 100-101 ; Émile Amé, *Dictionnaire topographique du département du Cantal*, 1897, p. 142-143. L'article de Marie-Claire Simon-Coste (*Revue archéologique du Centre de la France*, 1988) est cité, pas utilisé.
- L'office de tourisme Destination Haut Cantal (grotte de la Bade, randonnées, bureau de Riom-ès-Montagnes), Cantal Destination et Gîtes de France (hébergements).
- La communauté de communes du Pays Gentiane et la commune de Menet (France Services, tri, déchetterie, transport à la demande), l'annuaire de l'éducation (école et collège), Santé.fr (pharmacie) et Service-Public (gendarmerie).

## À confirmer avec la mairie

- **Adresse de la mairie** : « Le Bourg » d'après la mairie et Service-Public ; la base Banatic indique « 28 place du Monument ».
- **Orthographe des noms des élus** : le Répertoire national des élus les donne sans accents (par exemple Vereme ou Vérème).
- **France Services à Riom-ès-Montagnes** : l'emménagement au 3 place Charles-de-Gaulle a été annoncé pour décembre 2026, mais l'annuaire de l'administration indiquait encore l'ancienne adresse ; et la fréquence des permanences à la mairie de Collandres (le premier lundi, tous les deux mois).
- **Associations actives** : le site cite les trois associations actives d'après leurs annonces récentes ou le répertoire Sirene (comité des fêtes, L'Ouilhe en vadrouille, ACCA). À demander : Collandres – Ski de fond (1984), Les Eaux vives (1991), l'Association du Suc de Rond (1994), le Gentiane Racing Team (2013) et l'Étoile sportive (1977).
- **Mobilier protégé de l'église** : le retable et la statue de sainte Catherine de Sienne, d'après des sites qui reprennent la base Palissy (non consultable le 29 décembre 2026).
- Les jours de collecte des ordures ménagères, l'école et le collège de rattachement, les jours et le transporteur du transport à la demande, la location de la salle des fêtes.
- Une photo du bourg ou des estives prise par la commune : l'accueil utilise la seule photo libre du village et une vue prise depuis Apchon.

## Ajouter un avis « Infos & Alertes »

1. Ouvrir `_data/infos_alertes.yml` et copier le modèle (en tête du fichier) **tout en haut de la liste** :
   date, type (`alerte` ou `info`), thème (`eau`, `travaux` ou `vie`), titre, résumé, et le texte de l'avis.
2. Si l'avis est une affiche : déposer le PDF dans le dossier `documents/infos-alertes/`, nommé
   `AAAA-MM-JJ-sujet-court.pdf` (sans accents ni espaces), indiquer son nom dans le champ `pdf`
   et recopier toutes ses informations dans le champ `texte`.
3. Si l'avis comporte des photos : les déposer dans `assets/images/avis/` et les décrire dans le champ `photos`
   (nom du fichier, description, dimensions). Pas de photo où figurent des personnes ou une plaque d'immatriculation.

L'avis apparaît alors sur la page Infos & Alertes et, s'il fait partie des trois plus récents, sur l'accueil.
Une alerte récente s'affiche aussi en bandeau rouge sur l'accueil pendant 3 jours
(ou jusqu'à la date indiquée dans `bandeau_jusquau`).

**Affiche ou photo disponible en ligne :** au lieu de déposer le fichier, ajouter une ligne
`adresse  documents/infos-alertes/AAAA-MM-JJ-sujet.pdf` dans `outils/fichiers-a-recuperer.txt`.
GitHub télécharge le fichier, convertit une image en PDF A4 et l'ajoute au site
(`.github/workflows/recuperer-fichiers.yml`). Plusieurs images séparées par `|` donnent un PDF de plusieurs pages ;
une image qui contient deux pages se coupe avec `adresse#0-62|adresse#62-100` (en % de la hauteur) et une zone
se masque avec `adresse#;masque=gauche-haut-droite-bas` (nom d'un particulier, par exemple).
Les affiches où figurent des personnes restent en texte, sans PDF.

## Ajouter une séance du conseil municipal

Ouvrir `_data/elus.yml` et remplacer `seances: []` par la séance (modèle dans le fichier) : date, date affichée
et points de l'ordre du jour. Les séances suivantes s'ajoutent **en tête de la liste**. Elles apparaissent sur la
page Conseil municipal (`/conseil-municipal/#seances`).

## Ajouter un rendez-vous à l'agenda

Ouvrir `_data/agenda.yml` et ajouter le rendez-vous à sa place, dans l'ordre chronologique : date, date de fin
(facultative), date affichée, titre, détail et lieu (facultatifs). Quand il n'y en a plus aucun, remplacer toute
la liste par `[]`. Les six prochains rendez-vous s'affichent sur l'accueil (la rubrique n'apparaît
que s'il y en a), tous sur la page Vie locale ; un rendez-vous passé disparaît tout seul le lendemain.

## Ajouter un document à l'affichage légal

1. Déposer le PDF dans le dossier `documents/affichage-legal/`, nommé `AAAA-MM-JJ-sujet-court.pdf`
   (ou ajouter son adresse dans `outils/fichiers-a-recuperer.txt`).
2. Ouvrir `_data/affichage_legal.yml` et copier le modèle **en tête de la liste `documents`** :
   date de publication, type (`compte-rendu`, `deliberation`, `proces-verbal`, `convocation`,
   `arrete-municipal`, `arrete-prefectoral` ou `divers`), numéro (facultatif), titre, nom du PDF,
   et le texte du document quand le PDF est un scan.

Le filtre « Type » apparaît dès qu'il y a deux types de documents. Les années proposées se règlent
dans le même fichier (`annees`) ; le filtre « Année » n'apparaît qu'à partir de deux années.
Un document numéroté a son adresse directe : `/affichage-legal/#ar-022-2026`.

## Photos de l'accueil

Le bandeau de l'accueil fait défiler deux photos (`index.html`, section `heros`) : l'église Saint-Martin et
le suc de Rond vu du château d'Apchon. La légende affichée est dans le champ `data-legende` de chaque photo ;
le cadrage se règle dans `assets/css/site.css` (`.heros-diapo--…`).
Le défilement s'arrête avec le bouton pause, au survol, et d'office si le visiteur a demandé moins d'animations.

## Sécheresse

Les encadrés « Sécheresse » (pages Infos & Alertes et Vie pratique) se règlent dans `_data/secheresse.yml` :
`actif: true` avec le niveau et l'arrêté en vigueur (d'après vigieau.gouv.fr), `actif: false` quand il n'y a pas de
restriction (situation au 29 décembre 2026).

## Publier une version (Release)

Pour marquer une version importante, ajouter un fichier `outils/versions/vX.Y.Z.md`
(par exemple `v1.0.0.md`) : titre, commit marqué, puis les notes.
GitHub crée alors la Release correspondante (`.github/workflows/publier-version.yml`).

## Modifier les informations

| À modifier | Fichier |
|---|---|
| Adresse, téléphone, courriel, horaires de la mairie | `_data/mairie.yml` |
| Maire, adjoints, conseillers, séances du conseil | `_data/elus.yml` |
| Rendez-vous | `_data/agenda.yml` |
| Menu principal | `_data/navigation.yml` |
| Bandeau d'annonce temporaire de l'accueil (texte, dernier jour d'affichage) | `_data/annonce.yml` |
| Encadrés « Sécheresse » (afficher ou masquer, niveau, arrêté) | `_data/secheresse.yml` |
| Pages | `mairie.html`, `vie-pratique.html`, `vie-locale.html`, `decouvrir.html`… |
| Apparence | `assets/css/site.css` (augmenter le numéro `?v=` dans `_includes/head.html` à chaque changement) |
| Proposition / site adopté par la commune | `_config.yml` (`proposition`) |

## Le jour où la mairie adopte le site

1. Dans `_config.yml`, passer `proposition` à `false` (le bandeau disparaît, le site devient référençable
   et les mentions légales passent au nom de la commune).
2. Avec un nom de domaine (au nom de la mairie) : ajouter un fichier `CNAME` contenant le domaine, mettre `url`
   sur `https://le-domaine.fr` et `baseurl` sur `""`, puis configurer la zone DNS (comme pour Saint-Bonnet-de-Condat).

## Organisation

- `_layouts/` : gabarits communs des pages
- `_includes/` : éléments réutilisés (avis, agenda, horaires, icônes, dates en français)
- `assets/images/` : photos (église Saint-Martin, suc de Rond), blason du Cantal ; `assets/images/avis/` : photos des avis
- `documents/infos-alertes/` : avis en PDF
- `documents/affichage-legal/` : documents de l'affichage légal en PDF

## Crédits

- Photographie de l'église Saint-Martin : Albin Denooz, [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:%C3%89glise_de_Collandres_2867.jpg), licence CC BY-SA 3.0, image réduite.
- Photographie du suc de Rond vu du château d'Apchon : Tournasol7, [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Landscape_in_Apchon_(2).jpg), licence CC BY 4.0, image recadrée (partie droite du panorama) et réduite.
- Photographies des avis (parc de contention, nouveau 4×4) : mairie de Collandres.
- Blason du Cantal : dessin de Gretaz et contributeurs (Wikimedia Commons), licence CC BY-SA 3.0, image adaptée.
