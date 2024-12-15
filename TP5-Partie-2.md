# **TP5 Partie 2 - UML et Implémentation Python**

## **Résumé du Travail**
Ce travail se concentre sur la modélisation UML et l'implémentation en Python. Les objectifs principaux étaient de :

1. Créer des diagrammes UML représentant les relations et la structure des classes pour trois scénarios spécifiques.
2. Traduire ces diagrammes UML en code Python en respectant les relations entre les classes :
   - Héritage
   - Composition
   - Association
3. Tester le code Python pour s'assurer de sa conformité avec les diagrammes UML.

---

## **Les Scénarios**
1. **Animaux** :
   - Les animaux sont soit des herbivores, soit des carnivores.
   - Chaque animal est composé d'une tête, d'un corps et de membres, et possède un habitat.

2. **Classe** :
   - Une classe est définie par un professeur et un maximum de 30 élèves.
   - Chaque professeur et élève possède un dossier personnel contenant leurs informations.

3. **Email** :
   - Un email contient un titre, un texte, un expéditeur, un destinataire, et peut inclure des fichiers joints.

---

## **Structure UML**
- Les diagrammes UML ont été créés pour chaque scénario. Ils incluent les relations d'héritage, de composition, et d'association en respectant les cardinalités et les conventions UML.

---

## **Implémentation Python**
Les diagrammes UML ont été traduits en Python dans trois fichiers distincts :
1. **`animal.py`** : Implémente la structure des animaux avec leurs relations de composition (tête, corps, membres) et leur héritage (herbivore, carnivore).
2. **`classe.py`** : Modélise une classe avec son professeur, ses élèves, et leurs dossiers respectifs.
3. **`email.py`** : Représente un email avec ses fichiers joints et ses fonctionnalités de gestion.

---

## **Tests Réalisés**
- Chaque fichier inclut des tests pour valider les relations et les comportements définis.
- **Tests des scénarios :**
  - Création d'instances des classes principales.
  - Vérification des relations entre les classes (composition, association, héritage).
  - Gestion des cas spécifiques, comme l'ajout ou le retrait d'éléments.

---

## **Organisation des Fichiers**
Les fichiers Python suivent une organisation cohérente où les classes principales (`Animal`, `Classe`, `Email`) sont mises en avant, suivies par leurs composants (`Tête`, `Corps`, `FichierJoint`, etc.).

---

## **Conclusion**
Ce TP a permis de renforcer la compréhension des concepts de modélisation UML et leur traduction en Python. Les tests ont confirmé la conformité des implémentations avec les diagrammes UML.


