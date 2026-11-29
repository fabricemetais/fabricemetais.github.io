# Site Hugo — EXEMPLE

Site personnel bilingue (français à la racine, anglais sous `/en/`) consacré aux liens entre phénoménologie, Lévinas, amour, altérité et pratiques artistiques. Le contenu d'exemple porte la mention **EXEMPLE** et peut être remplacé.

Le site utilise Hugo Extended, un thème maison dans `layouts/` et une seule feuille de style. Il n'y a ni dépendance Node/npm, ni thème distant, ni police, script, traceur ou analytics externes. Le seul JavaScript est le petit script facultatif de redirection sur la page « Au hasard » ; son lien vers la liste reste utilisable sans JavaScript. Aucune donnée n'est stockée dans des cookies ou dans `localStorage`.

## Installer Hugo Extended sur Ubuntu

Télécharger et installer le paquet officiel de la version stable épinglée dans le workflow (adapter la version si elle a été mise à jour) :

```sh
VERSION=0.170.1
curl -LO "https://github.com/gohugoio/hugo/releases/download/v${VERSION}/hugo_extended_${VERSION}_linux-amd64.deb"
sudo dpkg -i "hugo_extended_${VERSION}_linux-amd64.deb"
hugo version
```

Le résultat de `hugo version` doit mentionner `extended`. Pour démarrer le serveur local :

```sh
hugo server
```

Ouvrir l'adresse locale indiquée par Hugo, généralement <http://localhost:1313/>.

## Ajouter une pièce

Créer un brouillon à partir de l'archétype :

```sh
hugo new content pieces/mon-texte.md
```

L'archétype `archetypes/piece.md` fournit le front matter. Exemple :

```yaml
---
title: "Titre de la pièce"
translationKey: mon-texte
type: texte # texte | exposition | geste | breve
date: 2026-11-29
themes: [altérité, toucher]
voir_aussi: [expo-2013-marseille]
resume: "Une phrase de présentation."
image: ""
imageAlt: ""
lieu: ""
dates: ""
cite: [levinas1961]
draft: false
---
```

Les pièces vivent dans l'unique section `content/pieces/`. Types disponibles :

- `texte` : essai ou fragment, avec liens, images, notes et citations ;
- `exposition` : récit d'exposition, lieu, dates et galerie ;
- `geste` : forme artistique courte ;
- `breve` : phrase ou image très brève.

Les pages `/textes/`, `/expositions/` et `/gestes/` filtrent le flux commun. Les thèmes relient les pièces de tous types. Les pages d'exemple sous `content/parcours/` montrent comment ordonner et commenter une promenade entre plusieurs pièces.

Une image de couverture exige aussi `imageAlt`. Les images markdown doivent avoir un texte alternatif ; les modèles et les shortcodes vérifient cette exigence. Les médias lourds ne sont pas à stocker dans Git : placez-les sur votre hébergeur et référencez-les avec les shortcodes.

## Ajouter un thème

Ajoutez un ou plusieurs noms dans le champ `themes` du front matter, par exemple `themes: [altérité, visage]`. Hugo génère l'index `/themes/` et une page par terme. Gardez les mêmes termes pour relier les pièces entre elles. L'anglais peut employer ses propres termes traduits.

## Bibliographie Zotero

Dans Zotero, exportez les références en **CSL JSON**, puis remplacez `data/biblio.json` par l'export. Conservez un identifiant `id` stable pour chaque référence : les pièces le citent avec le champ `cite` et le shortcode `{{</* cite "levinas1961" */>}}`. La page `/bibliographie/` trie les références par auteur et indique les pièces qui citent chacune d'elles. Une référence appelée par shortcode mais absente des données fait échouer la génération, avec un message explicite.

## Ajouter une traduction

Créez la version anglaise à côté de la pièce française en ajoutant le suffixe `.en.md` (ou `index.en.md` pour un bundle). Gardez la même valeur de `translationKey` dans les deux front matters. Le sélecteur de langue renvoie alors directement vers la traduction. Si une pièce liée n'a pas encore de traduction, les parcours peuvent pointer vers sa version française.

## Médias

Configurez l'hébergeur dans `hugo.toml` :

```toml
[params]
  mediaURL = "https://media.votre-domaine.org"
```

Un chemin relatif dans un shortcode est préfixé par `mediaURL` (par exemple `audio src="exemples/voix.ogg"`). Une URL complète `https://…` reste inchangée. Un chemin commençant par `/` désigne une ressource locale du site, utile pour les petites images d'illustration.

Exemples de shortcodes :

```md
{{</* figure src="images/installation.jpg" alt="Vue de l'installation dans la salle." legende="Vue d'ensemble" */>}}
{{</* audio src="sons/voix.ogg" titre="Voix" duree="02:10" transcription="..." */>}}
{{</* video src="videos/performance.mp4" poster="images/affiche.jpg" titre="Performance" sous-titres="sous-titres/performance.vtt" */>}}
{{</* cite "levinas1961" */>}}
{{</* voir "expo-2013-marseille" */>}}
```

Pour une galerie, entourez des shortcodes `figure` par `galerie` et fournissez un `alt` à chaque image. Les lecteurs audio/vidéo utilisent les contrôles natifs et `preload="none"`.

## URL du site et déploiement

Remplacez le `baseURL` d'exemple dans `hugo.toml` par l'adresse canonique du site, avec un `/` final. La même configuration contient les permaliens français `/p/:slug/`, les versions anglaises `/en/p/:slug/` et le domaine média.

Le workflow `.github/workflows/hugo.yml` utilise Hugo Extended **0.170.1**, construit avec `hugo --gc --minify`, puis déploie sur GitHub Pages à chaque push vers `main`. Dans les paramètres GitHub du dépôt, choisissez **Settings → Pages → Build and deployment → GitHub Actions**. Le workflow utilise l'URL de Pages fournie par GitHub au moment de la compilation.

Avant le déploiement réel, remplacez les contenus marqués **EXEMPLE**, les références de `data/biblio.json`, `baseURL` et `mediaURL`. Ajoutez les gros médias chez l'hébergeur correspondant.
