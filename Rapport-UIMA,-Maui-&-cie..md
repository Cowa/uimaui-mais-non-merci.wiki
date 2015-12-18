# UIMA, Maui & cie.
> Retour d'expérience sur UIMA, Maui et leur mise en relation

## Introduction

Dans le cadre d'un module, nous avons découvert UIMA. Il s'agit grosso modo d'un framework pour faire de l'analyse de documents non-structurés en suivant une approche par composants et par chaînes de traitement. L'intérêt est de bien structurer notre système en séparant clairement les tâches (aka *divide and conquer*) et d'éviter au mieux les effets de bord qu'on peut rencontrer avec la mutabilité de nos données.  
Après avoir manipulé tant bien que mal UIMA, nous avons eu à y intégrer une bibliothèque: Maui. L'idée était de pouvoir utiliser Maui dans une chaîne de traitement UIMA. Et intégrer une bibliothèque signifie **respecter** entièrement celle-ci. Et donc ne pas à avoir à la modifier ou à la ré-écrire. Sinon on intègre rien de la bibliothèque. Question de point de vue.

Ce rapport fera office d'une présentation de notre solution pour intégrer Maui dans UIMA. On détaillera tous les points importants pour comprendre notre travail et savoir comment l'utiliser. Nous ferons également un retour d'expérience sur UIMA où nous verrons que malgré ses concepts simples, tout est implémentés de façon compliquée (*please [KISS](https://fr.wikipedia.org/wiki/Principe_KISS)!*) rendant l'expérience développeur mauvaise. Puis pour terminer, deux parties plus fun et libre sur un aperçu des solutions **modernes** qui peuvent remplacer UIMA et, en bonus rapide, sur l'importance de la **programmation fonctionnelle** et de l'**immutabilité** dans le traitement des données (et donc dans le TAL).

## Intégration de Maui (*uimaui*)

Nous avons intégré la fonctionnalité d'**extraction de topics**. Qui est le point essentiel de Maui. Il est important de noter que cette bibliothèque n'a pas été pensée et développée pour être modulaire. Ce qui rend l'utilisation du plus grand nombre de concepts de UIMA impossible. Sauf si on ré-écrit tout. Mais comme précisé plus haut, ce n'était pas envisageable pour respecter l'intérêt même du projet. Sinon on passe totalement à côté et on est hors-sujet.

Maui n'étant pas modulaire, tout passe par deux classes intérieurement fortement couplées. Ce qui fait qu'on ne peut pas déplacer certaines briques (couplage fort). Ces deux classes sont: `MauiModelBuilder` et `MauiTopicExtractor`. Qui vont respectivement créer le modèle d'apprentissage et utiliser ce modèle pour extraire les topics. Rien de bien compliquer. Nous allons maintenant voir comment ces classes ont été intégrées dans UIMA.

### MauiModelBuilder

La design pattern `Builder` permet de se construire une instance paramétrée aux petits oignons. L'avantage est d'ajouter un aspect sémantique à la configuration de son instance (via les `setSomething(mySmthng)`) plutôt que d'avoir à instancier une classe avec X paramètres dans son constructeur sans se tromper dans l'ordre. Ici `MauiModelBuilder` s'occupe de 16 paramètres. Donc un `Builder` est pertinent. On regrettera juste l'absence de *method chaining*.

Ce `MauiModelBuilder` finalise son travail avec sa méthode `buildModel(...)` qui construit le modèle et le renvoie en tant que `MauiFilter` (et non `MauiModel`, allez savoir pourquoi :smile:). Et c'est ce dernier qui sera utilisé par le `MauiTopicExtractor`. On comprend donc que ce modèle est une ressource. Une ressource dans le concept UIMA. Et entièrement paramétrable grâce à `MauiModelBuilder`.

### MauiTopicExtractor

