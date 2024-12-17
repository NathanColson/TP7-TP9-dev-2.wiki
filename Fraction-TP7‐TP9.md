# Projet : Classe Fraction

## Vidéo sur les derniers commentaires fait en classe : https://youtu.be/gTtrS7Itaeo


Ce projet documente le développement complet de la classe Fraction, incluant sa spécification, son implémentation, et sa validation par des tests unitaires. Réalisé dans le cadre des TP7 et TP9, ce projet met l'accent sur la robustesse du code, la gestion des cas limites, et une couverture exhaustive des fonctionnalités spécifiées.

## TP7 - Spécifications et Implémentation

### Objectifs principaux

Représentation des fractions : Développement d’une classe permettant de représenter des fractions sous forme de numérateur et dénominateur simplifiés.

Opérations mathématiques : Implémentation des opérations de base (+, -, *, /, puissance) en respectant les règles mathématiques des fractions.

### Méthodes analytiques :

is_integer() : Détermine si une fraction représente un entier.

is_proper() : Vérifie si une fraction est propre (numérateur < dénominateur).

is_adjacent_to() : Identifie si deux fractions sont adjacentes.

### Gestion des exceptions :

Rejet des dénominateurs nuls via une exception explicite (ValueError).

Validation des types pour éviter des erreurs imprévues (TypeError).


## TP9 - Validation

### Stratégie de tests unitaires

Des tests unitaires exhaustifs ont été développés pour couvrir les différents cas d'utilisation et garantir la fiabilité de la classe. Les tests incluent :

Constructeur et réduction : Vérification que les fractions sont réduites automatiquement et que les dénominateurs nuls génèrent une exception.

Représentation textuelle : Vérification de la méthode __str__() pour différents cas, y compris les fractions négatives, nulles, et unitaires.

Opérations mathématiques :

Gestion des cas classiques (fractions positives, négatives, et nulles).
Validation des résultats avec des fractions irréductibles.
Tests approfondis pour la division par zéro et les types invalides.

Méthodes analytiques :
is_integer(), is_proper(), et is_adjacent_to() testées avec une gamme de cas, incluant des valeurs négatives et limites.

Gestion des exceptions : Vérification que les erreurs sont levées correctement (division par zéro, types non valides).

### Nouveaux tests ajoutés
Les remarques pédagogiques ont été prises en compte :

Tests étendus pour les opérations mathématiques, incluant des fractions très grandes, des puissances négatives, et des fractions nulles.
Cas spécifiques pour is_adjacent_to() avec des fractions négatives.
Résultats et indicateurs
Couverture des tests : Analyse réalisée avec PyCharm Pro, indiquant une couverture complète des méthodes critiques.

Etat du coverage : 

![Encore](https://github.com/user-attachments/assets/4248f7a5-cd22-4ab9-9a05-ae27cea24503)


Lien vers les tests :
[Fraction Test Unitaire - Final.xlsx](https://github.com/user-attachments/files/18065227/Fraction.test.unitaire.Final.xlsx)

Vidéo d’exécution des tests :
https://youtu.be/amIIFIoUThY

## Conclusion

La classe Fraction a été spécifiée, implémentée et validée avec soin en conformité avec les consignes des TP7 et TP9. Les tests unitaires garantissent une gestion robuste des cas limites et des erreurs. Les remarques pédagogiques ont été appliquées pour renforcer la qualité et la complétude du code.

Note personnelle : J’ai utilisé ChatGPT pour m’assister dans la rédaction des tests unitaires, corriger les fautes d’orthographe, et structurer ce wiki.