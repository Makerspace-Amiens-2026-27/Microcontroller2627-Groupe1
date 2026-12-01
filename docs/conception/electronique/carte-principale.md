---
layout: default
title: Carte principale
parent: Électronique
grand_parent: Conception
nav_order: 1
---
# Carte schématique 

Schématique : XIAO-ESP32 2 bouttons 1 Led 1 Ecran 1 Buzzer 4 Condensateurs de découplage : Comme on l’a vu au CM1, la XIAO possède déjà ses propres condensateurs de découplage autour de la puce. Nous faisons la même chose pour les composants ajoutés sur notre carte. L’écran et l’ESP32-S3 consomment des pics de courant brefs. Or les pistes se comportent comme une petite bobine, qui s’oppose à toute variation brutale de courant. Pendant un pic, le 3V3 chute donc un instant. Ce bruit fait trembler les lectures de l’ADC du joystick. Un condensateur sert de petite réserve d’énergie : collé au composant, il fournit le courant du pic et stabilise la tension, comme le condensateur de 100 nF qui stabilise une mesure dans le CM2. Il n’est efficace que tout près du composant c’est pour ça qu’on ajoute ces condensateurs.
 
# Carte principale

{: .a_modifier }
> Page d'exemple pour **une** carte électronique : dupliquez-la pour chaque carte
> ou module et renommez-la.

## Rôle

Que fait cette carte ? À quoi est-elle reliée ?

## Schéma

{% include kicad.html src="assets/kicad/Otto-ESP32-XIAO-REFEREE.kicad_sch" %}

## PCB

{% include kicad.html src="assets/kicad/Otto-ESP32-XIAO-REFEREE.kicad_pcb" %}

{: .a_modifier }
> Exemple : la carte du robot Otto du MakerSpace. Copiez vos fichiers `.kicad_sch`
> et `.kicad_pcb` dans `docs/assets/kicad/`, remplacez les noms de fichiers
> ci-dessus et supprimez les fichiers `Otto-ESP32-XIAO-REFEREE`. Pensez à recopier les fichiers
> quand la carte évolue : les originaux restent dans `project/ecad/`.

## Nomenclature

| Référence | Composant | Valeur / réf. exacte | Quantité | Source |
|---|---|---|---|---|
| U1 | Microcontrôleur | ESP32-S3-DevKitC-1 | 1 | … |
| R1-R4 | Résistance | 10 kΩ, 1/4 W | 4 | … |
