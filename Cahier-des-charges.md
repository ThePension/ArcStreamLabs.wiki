## Contexte
Dans le cadre de notre projet P2 SP, nous avons pour but de réaliser un logiciel de traitement de flux vidéo en temps réel.

![image_processing](uploads/e4ca4b2526239c1eaadd1a8ad725acae/image_processing.jpg)

## Principe de notre logiciel
Notre logiciel permettra de lire un flux vidéo en entrée, de le traiter en temps réel et de visualiser le résulat en même temps. Nous pourrons notamment augmenter la saturation de l'image, changer les couleurs et appliquer divers filtres. Notre logiciel s'adresse aux créateurs de contenu vidéo en direct, notamment les streameurs. 

## Moyen
- **Framework** : Qt
- **Langage** : C++
- **IDE** : Qt Creator
- **Cible** : Windows (exe)
- **Librairie** : OpenCV

## Objectifs principaux
- Récupérer le flux d'une caméra en direct et l'afficher
- Appliquer le filtre nuance de gris sur la vidéo et visualiser le résultat
- Obtenir un décalage négligeable entre le flux d'entrée et celui traité
- Appliquer différents filtres vidéo tels que la modification des couleurs, de la saturation, de la netteté mais aussi la création d'effets tels que des déformations, un stroboscope, un kaléidoscope, un miroir, une aura et autre.
- Pouvoir charger des images et les faires interagir sur la vidéo (déplacement de l'image en question, flocking simulation, autre)
- Pouvoir effectuer des instantanées de la vidéo et les exporter en Jpeg

## Objectifs secondaires
- Développer l'expérience utilisateur
- Trouver un moyen d'avoir des ralentis 
- Ajout d'images qui se déplacent
- Ajout d'effets spéciaux

## Maquette
![Maquette](uploads/5b7b068e275990870b483763911508f0/Maquette.jpg)