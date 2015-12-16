# UIMA, Maui & cie.
> Retour d'expérience sur UIMA, Maui et leur mise en relation

## Introduction

Dans le cadre d'un module, nous avons découvert UIMA. Il s'agit grosso modo d'un framework pour faire de l'analyse de documents non-structurés en suivant une approche par composants et par chaînes de traitement. L'intérêt est de bien structurer notre système en séparant clairement les tâches (aka *divide and conquer*) et d'éviter au mieux les effets de bord qu'on peut rencontrer avec la mutabilité de nos données.  
Après avoir manipuler tant bien que mal UIMA, nous avons eu à y intégrer une bibliothèque Java: Maui. L'idée était de pouvoir utiliser Maui dans une chaîne de traitement UIMA. Et intégrer une bibliothèque signifie **respecter** entièrement celle-ci. Et donc ne pas à avoir à la modifier ou à la ré-écrire. Sinon on intègre rien de la bibliothèque. Question de point de vue.
