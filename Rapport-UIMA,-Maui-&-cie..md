# UIMA, Maui & cie.
> Retour d'expérience sur UIMA, Maui et leur mise en relation

*Brice Thomas*, *Philippe Padioleau* et *Clément Thek*

## Introduction

Dans le cadre d'un module, nous avons découvert UIMA. Il s'agit grosso modo d'un framework pour faire de l'analyse de documents non-structurés en suivant une approche par composants et par chaînes de traitement. L'intérêt est de bien structurer notre système en séparant clairement les tâches (aka *divide and conquer*) et d'éviter au mieux les effets de bord qu'on peut rencontrer avec la mutabilité de nos données.  
Après avoir manipulé tant bien que mal UIMA, nous avons eu à y intégrer une bibliothèque: Maui. L'idée était de pouvoir utiliser Maui dans une chaîne de traitement UIMA. Et intégrer une bibliothèque signifie **respecter** entièrement celle-ci. Et donc ne pas à avoir à la modifier ou à la ré-écrire. Sinon on intègre rien de la bibliothèque. Question de point de vue.

Ce rapport fera office d'une présentation de notre solution pour intégrer Maui dans UIMA. On détaillera tous les points importants pour comprendre notre travail et savoir comment l'utiliser. Nous ferons également un retour d'expérience sur UIMA où nous verrons que malgré ses concepts simples, tout est implémentés de façon compliquée (*please [KISS](https://fr.wikipedia.org/wiki/Principe_KISS)!*) rendant l'expérience développeur mauvaise. Puis pour terminer, une partie sur un très rapide aperçu des solutions **modernes** qui peuvent remplacer UIMA.

## Intégration de Maui (*uimaui*)

Nous avons intégré la fonctionnalité d'**extraction de topics**. Qui est le point essentiel de Maui. Il est important de noter que cette bibliothèque n'a pas été pensée et développée pour être modulaire. Ce qui rend l'utilisation du plus grand nombre de concepts de UIMA impossible. Sauf si on ré-écrit tout. Mais comme précisé plus haut, ce n'était pas envisageable pour respecter l'intérêt même du projet. Sinon on passe totalement à côté et on est hors-sujet.

Maui n'étant pas modulaire, tout passe par deux classes intérieurement fortement couplées. Ce qui fait qu'on ne peut pas déplacer certaines briques (couplage fort). Ces deux classes sont: `MauiModelBuilder` et `MauiTopicExtractor`. Qui vont respectivement créer le modèle d'apprentissage et utiliser ce modèle pour extraire les topics. Rien de bien compliquer. Nous allons maintenant voir comment ces classes ont été intégrées dans UIMA.

### MauiModelBuilder

La design pattern `Builder` permet de se construire une instance paramétrée aux petits oignons. L'avantage est d'ajouter un aspect sémantique à la configuration de son instance (via les `setSomething(mySmthng)`) plutôt que d'avoir à instancier une classe avec X paramètres dans son constructeur sans se tromper dans l'ordre. Ici `MauiModelBuilder` s'occupe de 16 paramètres. Donc un `Builder` est pertinent. On regrettera juste l'absence de *method chaining*.

Ce `MauiModelBuilder` finalise son travail avec sa méthode `buildModel(...)` qui construit le modèle et le renvoie en tant que `MauiFilter` (et non `MauiModel`, allez savoir pourquoi). Et c'est ce dernier qui sera utilisé par le `MauiTopicExtractor`. On comprend donc que ce modèle est une ressource. Une ressource dans le concept UIMA. Et entièrement paramétrable grâce à `MauiModelBuilder`. Il s'agit plus précisément d'un `SharedResourceObject`.

Son implémentation est simple, voici le squelette intéressant:
```scala
class MauiModelResource extends SharedResourceObject {
  var model: MauiFilter = null

  // UIMA resource parameters
  // ...

  def load(aData: DataResource): Unit = {
    ConfigurationParameterInitializer.initialize(this, aData)

    // setting Maui model builder parameters
    // ...

    model = modelBuilder.buildModel(DataLoader.loadTestDocuments(modelBuilder.inputDirectoryName))
  }
}
```

Le langage utilisé pour notre intégration de Maui est **Scala**. Il s'agit d'un langage qui se compile en ByteCode de la JVM, ce qui le rend compatible avec tout l'écosystème Java. L'intérêt par rapport à Java est d'avoir un langage moderne, avec moins de boilerplate possible et surtout fonctionnel. Comment peut-on faire du traitement de données sans `map`, et `filter` (pour ne citer que les plus utilisés) ? Les boucles `for` c'est marrant au début seulement. On en parlera un peu plus tard de l'intérêt de la programmation fonctionnelle, mais qu'en on y repense faire une chaîne de traitement en programmation fonctionnelle pure se fait très naturellement en chaînant les `map` et `filter`.

Bref, de toute façon l'utilisation de Scala dans ce projet reste très basique. Ca nous permet principalement de se débarasser de la syntaxe lourde de Java. Ce `MauiModelResource` reste simple, efficace et extrêment facile à utiliser pour l'utilisateur final. Il ne faut jamais oublier l'utilisateur final lorsqu'on développe un produit. Ici il s'agit d'une bibliothèque à destination des développeurs. Et un développeur veut avoir une API simple à utiliser. S'il doit lire toute une documentation pour savoir comment l'utiliser, c'est raté.

### MauiTopicExtractor

Puis viens la dernière brique qui va extraire les topics. Ce dernier a besoin d'un `MauiFilter` comme base d'apprentissage. Et il l'aura grâce à la ressource présentée précédemment. Du coup l'implémentation est triviale, voici le squelette:

```scala
class MauiTopicExtractorAnnotator extends JCasAnnotator_ImplBase {
  @ExternalResource(key = MauiModelResource.PARAM_MODEL)
  var mauiModel: MauiModelResource = null

  // UIMA engine parameters
  // ...

  def process(jcas: JCas): Unit = {
    val topicExtractor = new MauiTopicExtractorEnhanced

    // setting Maui topic extractor parameters
    // ...

    // extract topics with Maui
    val topics = topicExtractor.extractTopics(DataLoader.loadTestDocuments(testDir)).asScala.toList

    // transform Maui topics to our UIMA type system
    val extractedTopics = topics.flatMap(d => d.getTopics.asScala.toList.map { t =>
      val topic = new Topic(jcas, 0, 0)
      topic.setTitle(t.getTitle)
      topic.setCorrect(t.isCorrect)
      topic.setId(t.getId)
      topic.setProbability(t.getProbability)

      topic
    })

    // add each topics to indexes
    extractedTopics.foreach(_.addToIndexes())
  }
}
```

Ici dans un premier temps on va paramétrer notre `MauiTopicExtractor` avec tous les paramètres disponibles de notre `Analysis Engine`. Puis on va tout simplement extraire les topics via Maui. Mais le type des topics retournés ne sont pas compatible avec UIMA. C'est pour ça qu'on va les transformer vers le bon type: `Topic`. Qui nous permettra enfin de les ajouter dans les index. Et le travail est terminé!

Par contre il y a un point à préciser. Si vous avez l'oeil, vous aurez remarqué qu'on utilise pas un `MauiTopicExtractor` classique mais un `MauiTopicExtractorEnhanced`. Qu'est-ce que c'est ? Et pourquoi ? En fait, c'est très simple. Il s'agit d'une classe qu'on a du créer sinon il était **impossible d'utiliser Maui en dehors de Maui**. Voici cette classe:

```scala
package com.entopix.maui.main

class MauiTopicExtractorEnhanced extends MauiTopicExtractor {
  def setTopicsPerDocument(n: Int) = topicsPerDocument = n
}
```

Elle permet de pouvoir modifier un des attributs de l'extracteur: `topicsPerDocument`. Sans ça, on ne pourrait pas extraire les topics... Car sa visibilité par défaut ne permet pas de le modifier ou d'y accéder lorsqu'on est **en dehors de son package**. C'est pour ça que cette classe se situe dans le package `com.entopix.maui.main` de Maui et non dans notre propre package. Il s'agit d'une extension à la classe d'origine. Sans rien modifier de Maui. C'est propre.

### Utilisation de **uimaui**

L'utilisation de notre biblothèque dans une chaîne de traitement UIMA est très simple. Une personne ayant déjà utilisée UIMA n'aura aucun mal à s'y retrouver:

```java
AnalysisEngineDescription aed = createEngineDescription(MauiTopicExtractorAnnotator.class);

createDependencyAndBind(aed, MauiModelResource.PARAM_MODEL(), MauiModelResource.class, "",
  // Parameters
  MauiModelResource.PARAM_TRAIN_DIR(), "src/main/resources/data/term_assignment/train_fr",
  MauiModelResource.PARAM_VOCABULARY(), "src/main/resources/data/vocabularies/agrovoc_fr.rdf.gz",
  MauiModelResource.PARAM_FORMAT(), "skos",
  MauiModelResource.PARAM_LANGUAGE(), "fr",
  MauiModelResource.PARAM_ENCODING(), "UTF-8"
);

AnalysisEngine ae = createEngine(aed,
  // Parameters
  MauiTopicExtractorAnnotator.PARAM_TEST_DIR(), "src/main/resources/data/term_assignment/test_fr",
  MauiTopicExtractorAnnotator.PARAM_FORMAT(), "skos",
  MauiTopicExtractorAnnotator.PARAM_LANGUAGE(), "fr",
  MauiTopicExtractorAnnotator.PARAM_NBOFTOPICS(), 10,
  MauiTopicExtractorAnnotator.PARAM_VOCABULARY(), "src/main/resources/data/vocabularies/agrovoc_fr.rdf.gz"
);

ae.process(ae.newJCas());
```

On ne peut pas faire plus simple. Sauf si on se passe de UIMA bien sûr.

### Run & build

Oublions Maven et son `pom.xml` de l'enfer. Nous utilisons ici [sbt](http://www.scala-sbt.org/). Allez sur le site pour l'installer si ce n'est pas déjà le cas.

Une fois installé, vous pouvez tester si ça fonctionne grâce à un `main` prévu pour cet effet:

`sbt "runMain Main"`

C'est tout.

## Retour d'expérience sur UIMA

Soyons francs, si on est amené à utiliser UIMA aujourd'hui, ça sera pour maintenir du code legacy. L'API n'est pas intuitive et mal pensée, il faut constamment regarder la documentation. Mais le problème c'est que la documentation n'est que technique... à savoir la JavaDoc. Et les recherches sur Internet amènent souvent à très peu de résultats. Et ce n'est pas surprenant finalement. Heureusement il y a uimaFIT qui tente de régler les problèmes les plus embêtants. Mais l'existence même de uimaFIT prouve les erreurs de conception de UIMA. Et de toute façon, ça reste pénible à utiliser. Il y aurait beaucoup de défauts à pointer du doigts, mais ça serait perdre du temps.

Cependant certains concepts de UIMA sont intéressants à prendre: CAS, Analysis Engine et Pipeline. Le principe de créer des pipelines en chaînant des AE est plutôt sympa. Mais l'API gâche tout... Une personne voulant faire une simple chaîne de traitement toute bête va se retrouver à se perdre dans UIMA. Dommage.

## UIMA, what else?

Mais quoi utiliser à la place de UIMA pour faire des chaînes de traitements ? Tout va dépendre du besoin, notamment si on veut du distribué (chose non-native dans UIMA... la honte).

### Pure fonctionnelle

Pas besoin d'un framework pour faire des chaînes de traitements efficaces et extensibles. Du pure fonctionnelle le fait naturellement:

```scala
val myText = "Hello Mr. Ysolva"
val namedEntities = tokenize(myText).map(_.toLowerCase).filter(isNamedEntity)
```

Ici c'est un exemple simple, mais qui est une chaîne de traitement qui fait le travail demandé. Avec UIMA il aurait fallut une bonne cinquantaine de lignes et une heure pour faire ça (pour quelqu'un découvrant UIMA). Ici chaque `map`, `filter`, `reduce` et autres sont des AE en quelques sortes. Mais bien plus flexibles et facilement testables car ce sont des fonctions pures.

Maintenant... ça serait bien d'être distribué.

### Spark

Reprenons l'exemple ci-dessus. Avec [Apache Spark](http://spark.apache.org/) c'est le même code. Il y a juste la source qui change.

```scala
val myText = spark.textFile("myFile.txt")
val namedEntities = tokenize(myText).map(_.toLowerCase).filter(isNamedEntity)
```

Et une fois le programme lancé, il sera exécuté dans votre cluster. Simple. Et très efficace.
> [Spark] Run programs up to 100x faster than Hadoop MapReduce in memory, or 10x faster on disk.

### leafy

Il s'agit d'un *POC* (Proof Of Concept) par l'un des membres de notre équipe. L'idée était de reprendre le principe général de UIMA mais de le moderniser, le rendre concurrentiel et distribué. Le tout par défaut. Le dépôt se trouve [ici](https://github.com/Cowa/leafy). Son objectif est de créer des chaînes de traitements (des *flows*) efficaces avec un système d'embranchements et de fusions. Vous trouverez dans le README du dépôt tout ce qu'il faut savoir pour comprendre et utiliser ce petit prototype.

Son API est extrêmement simple. En 3 minutes à peine on peut se créer une chaîne de traitement. Cette bibliothèque tire sa force du concurrentiel et du distribué grâce à Scala et à Akka.

Et pour la petite anecdote, il fut implémenté après le second TP sur UIMA. Car, citation:  
> UIMA, c'est trop moche.

## Conclusion

Intégrer une bibliothèque existante est toujours une bonne expérience à prendre. Ça nous apprend à travailler avec des contraintes et à faire des compromis. En informatique, tout est une histoire de compromis (aka *trade off**). Tout est question de temps et d'argents.

Les concepts de UIMA sont intéressants et à garder dans l'esprit. Mais seulement les concepts, pas ses implémentations.

Et puis, dans un Master qui est dans du traitement des données, c'est vraiment dommage de passer à côté de la manipulation du Big Data (avec Spark par exemple) ou plus généralement de la programmation fonctionnelle.
