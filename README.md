
# 🚗 Exercice : Système de Gestion de Véhicules

## 📋 Contexte de l'Exercice

Nous allons créer un système de gestion de véhicules dans un parc automobile. Nous commencerons avec une classe de base pour les véhicules et ajouterons progressivement des fonctionnalités et des concepts avancés de la Programmation Orientée Objet (POO).

---

## 🏗️ Partie 1 : Constructeur et Encapsulation

### Question 1 : Création de la classe de base Vehicle

**Objectifs :**
> 📄 **[Document de travail Google Docs](https://docs.google.com/document/d/1j79PqKhZW9rhEVIi-uTt8_5FHOPBRfJYXrloIj0vu8M/edit?usp=sharing)** - 00 Introduction à la Programmation Orientée Objet (POO) en Python
1. Créez une classe `Vehicle` avec les attributs `brand`, `model`, et `year`
> 📄 **[Document de travail Google Docs](https://docs.google.com/document/d/1t5jCSMvBjgq_nNrhvkPJEgL0qexhxepStkzNQ9kuppc/edit?usp=sharing)** - 02 constructeur et destucteur
2. Utilisez un constructeur pour initialiser ces attributs
> 📄 **[Document de travail Google Docs](https://docs.google.com/document/d/115MzWg4HRauljg6cvYSyjNcr7KFtFsFp4YvZQV_QD4Y/edit?usp=sharing)** - 01 Encapsulation en Python
3. Ajoutez des méthodes pour obtenir (get) et modifier (set) les attributs (encapsulation)

**Concepts abordés :**
- ✅ Constructeur
- ✅ Encapsulation
- ✅ Méthodes getter/setter

---

## 🧬 Partie 2 : Héritage

### Question 2 : Création de sous-classes
> 📄 **[Document de travail Google Docs](https://docs.google.com/document/d/1rOW7BnBEz9g3K5I9I7IZDtixBI8BolCDc13-q2BGFrY/edit?usp=sharing)** - 03 Héritage en Python
**Objectifs :**
1. Créez une sous-classe `Car` qui hérite de `Vehicle` et ajoute un attribut spécifique `number_of_doors`
2. Créez une sous-classe `Motorcycle` qui hérite de `Vehicle` et ajoute un attribut spécifique `has_sidecar`

**Concepts abordés :**
- ✅ Héritage
- ✅ Spécialisation de classes
- ✅ Attributs spécifiques aux sous-classes

---
> 📄 **[Document de travail Google Docs](https://docs.google.com/document/d/17YWP1wXa0gWXeWKb_jg7iVwW8iF1bfI5IVV19sbsyLY/edit?usp=sharing)** - 04 Polymorphisme

## 🔄 Partie 3 : Polymorphisme

### Question 3 : Méthodes polymorphiques

**Objectifs :**
1. Ajoutez une méthode `display_info` dans `Vehicle` et réécrivez-la dans `Car` et `Motorcycle` pour afficher les informations spécifiques à chaque type de véhicule

**Concepts abordés :**
- ✅ Polymorphisme
- ✅ Redéfinition de méthodes (override)
- ✅ Comportements spécifiques par type

---

> 📄 **[Document de travail Google Docs](https://docs.google.com/document/d/1ZSo1_A_X3eAbF--_HU_b-Hthwp_qWUvHp2qTy_xCoZ4/edit?usp=sharing)** - 05 Composition et agrégation

## 🔧 Partie 4 : Composition

### Question 4 : Ajout de composants

**Objectifs :**
1. Créez une classe `Engine` avec des attributs `horsepower` et `type`
2. Modifiez `Vehicle` pour qu'elle ait un moteur (utilisation de la composition)

**Concepts abordés :**
- ✅ Composition
- ✅ Relation "fait partie de"
- ✅ Cycle de vie lié

---

## 🔗 Partie 5 : Agrégation

### Question 5 : Ajout de composants facultatifs

**Objectifs :**
1. Créez une classe `Engine` avec des attributs `horsepower` et `type`
2. Modifiez `Vehicle` pour qu'elle ait un moteur (utilisation de l'agrégation)

**Concepts abordés :**
- ✅ Agrégation
- ✅ Relation "utilise"
- ✅ Cycle de vie indépendant

---

## 🎯 Objectifs pédagogiques

Cet exercice permet de maîtriser les concepts fondamentaux de la POO :

| Concept | Description | Partie |
|---------|-------------|--------|
| **Encapsulation** | Protection des données et contrôle d'accès | Partie 1 |
| **Héritage** | Réutilisation et spécialisation de code | Partie 2 |
| **Polymorphisme** | Comportements différents selon le type | Partie 3 |
| **Composition** | Relation forte "fait partie de" | Partie 4 |
| **Agrégation** | Relation faible "utilise" | Partie 5 |

---

## 📚 Structure du projet

```
vehicle-management/
├── README.md
├── src/
│   ├── Vehicle.py          # Classe de base
│   ├── Car.py              # Sous-classe Car
│   ├── Motorcycle.py       # Sous-classe Motorcycle
│   ├── Engine.py           # Classe Engine
│   └── main.py             # Programme principal
└── tests/
    ├── test_vehicle.py
    ├── test_car.py
    ├── test_motorcycle.py
    └── test_engine.py
```

---

## 🚀 Pour commencer

1. **Clonez** ce repository
2. **Naviguez** vers le dossier du projet
3. **Implémentez** chaque partie progressivement
4. **Testez** votre code à chaque étape

---

## 💡 Conseils

- Commencez par la classe `Vehicle` et testez-la avant de passer aux sous-classes
- Assurez-vous que l'encapsulation fonctionne correctement
- Vérifiez que le polymorphisme produit les résultats attendus
- Attention à la différence entre composition et agrégation

---

## 📝 Critères d'évaluation

- ✅ Respect des principes de la POO
- ✅ Code propre et bien structuré
- ✅ Documentation et commentaires appropriés
- ✅ Tests fonctionnels
- ✅ Gestion des erreurs

---

## 🤝 Contribution

N'hésitez pas à proposer des améliorations ou des extensions à cet exercice !

---

*Bon développement ! 🚗💨*
