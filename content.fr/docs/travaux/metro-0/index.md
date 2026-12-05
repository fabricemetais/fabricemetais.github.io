---
title: "metro 0"
weight: 230
---

*mars 2007*

Par exemple, en mathématique, il est interdit d’écrire 1/0 : on ne saurait diviser quoi que ce soit par 0. Les mathématiques seraient pures, pas l’informatique.

Pour ce projet, on se sert de Max/MSP. L’objet « metro » est un métronome. Il émet des pulsations (bang) à intervalle régulier : un « metro 100 » émet un bang toutes les 100 ms, un « metro 1 » un bang toutes les millisecondes… Un « metro 0 », en théorie, doit envoyer un bang toutes les 0 millisecondes. Soit une infinité de bangs tout le temps.

Le « metro 0 » est une absurdité du temps fini, comme 1/0 est une absurdité pour les mathématiques. Faute de donner l’infini tout le temps, la machine donne le maximum tant qu’elle le peut, jusqu’à ce qu’elle craque.

Avec Max/MSP, je crée un « metro 0 » et le connecte à un « random 300 » — qui renvoie, pour chaque bang, un nombre aléatoire entre 0 et 299 —, lui-même connecté au synthé MIDI QuickTime via un « midiout 1 ».

Source : [capture Wayback Machine](https://web.archive.org/web/20230327144827/https://www.fabricemetais.fr/aa/spip.php?page=article&id_article=6).
