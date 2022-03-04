```mermaid
%%{init: { "theme": "neutral" }}%%
gantt

    todayMarker off
    title Projet P2 SP - ArcStreamLabs
    dateFormat  DD-MM-YYYY
    section Analyse
    Suivi du projet (GitLab, planification)  :21-02-2022, 14-06-2022
    Spécifications détaillées : 21-02-2022, 2w
    Diagramme de Gantt : 21-02-2022, 2w
    Maquettes :finAnalyse, 21-02-2022, 2w

    section Conception
    Schémas : after finAnalyse, 15-03-2022
    Use case : after finAnalyse, 15-03-2022
    Diagramme de classe : finConception, after finAnalyse, 15-03-2022

    section Implémentation
    Familiarisation avec OpenCV (config, tests) : opencv, after finConception, 1w
    Google Tests + CI/CD : after opencv, 8w
    Récupération flux vidéo: after opencv, 1w
    Création UI: after opencv, 1w
    Application de filtre(s) : 4w
    Ajout d'image(s) sur le flux : 1w
    Prise d'instantanée : 1w
    Ralentis : 10d

    section Rendu
    Rapport : 20-05-2022, 08-06-2022
    Release exécutable : 27-05-2022, 01-06-2022
    Installeur : 27-05-2022, 01-06-2022
    Vidéo démo : 01-06-2022, 08-06-2022

    section Présentation
    Préparation présentation: 08-06-2022, 15-06-2022
    Présentation: 15-06-2022, 1d
            
```