Sur cette page sont référencés les différents objectifs du cours de génie logiciel.

# Git rebase workflow
[Git rebase workflow](https://gitlab-etu.ing.he-arc.ch/isc/2021-22/niveau-2/2282-1-projet-p2-il-sp/g2/-/wikis/Git-rebase-workflow)

Cf. chapitre 6.1.1 p.15 du rapport

# CI/CD

Cf. chapitre 6.2.2 p.17 du rapport.

# CMake

[CMakeList.txt](https://gitlab-etu.ing.he-arc.ch/isc/2021-22/niveau-2/2282-1-projet-p2-il-sp/g2/-/wikis/CMake)

[OpenCVConfig-version.cmake](https://gitlab-etu.ing.he-arc.ch/isc/2021-22/niveau-2/2282-1-projet-p2-il-sp/g2/-/wikis/OpenCVConfig-version)

[OpenCVConfig.cmake](https://gitlab-etu.ing.he-arc.ch/isc/2021-22/niveau-2/2282-1-projet-p2-il-sp/g2/-/wikis/OpenCVConfig)

[OpenCVModules.cmake](https://gitlab-etu.ing.he-arc.ch/isc/2021-22/niveau-2/2282-1-projet-p2-il-sp/g2/-/wikis/OpenCVModules)

Cf. chapitre 6.2.1 p.17 du rapport.

# Doxygen

[Doxygen](https://www.swisstransfer.com/d/eeadb6aa-e9f5-430f-b170-9858b008cc37)

Disponible jusqu'au 17.07.2022!

# Google tests

Nous avons réalisé des tests unitaires tant pour le buffer circulaire que pour le undo-redo. Cependant, nous nous sommes heurtés à des inclusions circulaires pour ce dernier. Les tests concernant le undo/redo ne sont donc pas 100% fonctionnels, mais restent implémentés.

```cpp
#include <gtest/gtest.h>

int main(int argc, char **argv)
{
    testing::InitGoogleTest(&argc, argv);
    return RUN_ALL_TESTS();
}
```

[Tests librairie buffer circulaire](https://gitlab-etu.ing.he-arc.ch/isc/2021-22/niveau-2/2282-1-projet-p2-il-sp/not-today/-/blob/Rendu_Final/Sources/tools/tools_test.cpp)

[Tests undo-redo](https://gitlab-etu.ing.he-arc.ch/isc/2021-22/niveau-2/2282-1-projet-p2-il-sp/g2/-/wikis/Test-undo-redo)

Cf. chapitre 6.4.1 p.19 et 6.6.1 p23 du rapport.

# GitLab
[Issues](https://gitlab-etu.ing.he-arc.ch/isc/2021-22/niveau-2/2282-1-projet-p2-il-sp/g2/-/issues?sort=created_date&state=all)

[Milestones](https://gitlab-etu.ing.he-arc.ch/isc/2021-22/niveau-2/2282-1-projet-p2-il-sp/g2/-/milestones?sort=due_date_desc&state=all)

[Wiki](https://gitlab-etu.ing.he-arc.ch/isc/2021-22/niveau-2/2282-1-projet-p2-il-sp/g2/-/wikis/home)

# Qualité générale du code
Nous avons respecté les conventions CPP apprises durant la première année, afin d'obtenir le code le plus propre et lisible possible. De plus, nous avons structuré le code de manière à pouvoir s'y retrouver le plus simplement possible.

# Rapport
Vous pouvez accéder directement au [Rapport PDF](https://gitlab-etu.ing.he-arc.ch/isc/2021-22/niveau-2/2282-1-projet-p2-il-sp/g2/-/wikis/uploads/347e609b1f6cff4d79383e10c589676f/P2-SP_Rapport_ArcStreamLabs.pdf) en cliquant sur le lien afin de pouvoir aller consulter les informations supplémentaires.