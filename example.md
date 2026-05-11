# Checklist Code Review — Bonnes Pratiques de Développement

## 1. Lisibilité & Maintenabilité

- [ ] Les noms de variables, fonctions et classes sont explicites
- [ ] Le code respecte les conventions de nommage du projet
- [ ] Les fonctions/méthodes ont une responsabilité unique
- [ ] Le code évite la duplication (DRY)
- [ ] Le niveau d’abstraction est cohérent
- [ ] Les commentaires expliquent le “pourquoi”, pas le “quoi”
- [ ] Le code mort/commenté a été supprimé
- [ ] Les fichiers et classes ne sont pas surchargés
- [ ] Les dépendances inutilisées ont été supprimées

---

## 2. Architecture, SOLID & Separation of Concerns

### Single Responsibility Principle (SRP)

- [ ] Chaque classe/module a une responsabilité claire
- [ ] Une fonction ne fait qu’une seule chose
- [ ] La logique métier, accès données et présentation sont séparés
- [ ] Les composants “god object” ont été évités
- [ ] Les services ne mélangent pas orchestration et logique métier

### Open/Closed Principle (OCP)

- [ ] Le code est extensible sans modification massive
- [ ] Les comportements spécifiques utilisent polymorphisme/composition
- [ ] Les conditions complexes (`if/switch`) répétitives sont limitées

### Liskov Substitution Principle (LSP)

- [ ] Les implémentations respectent le contrat des abstractions
- [ ] Les classes enfants ne cassent pas les comportements attendus
- [ ] Les exceptions/retours inattendus sont évités

### Interface Segregation Principle (ISP)

- [ ] Les interfaces sont petites et ciblées
- [ ] Aucun composant n’implémente des méthodes inutiles
- [ ] Les dépendances exposent uniquement ce qui est nécessaire

### Dependency Inversion Principle (DIP)

- [ ] Les modules métiers dépendent d’abstractions
- [ ] Les dépendances techniques sont injectées
- [ ] Le couplage à des frameworks/librairies est limité
- [ ] Les composants sont facilement testables

### Separation of Concerns (SoC)

- [ ] La logique métier n’est pas couplée à la couche UI
- [ ] Les accès BDD sont isolés dans des repositories/gateways
- [ ] Les règles métier ne sont pas dispersées dans plusieurs couches
- [ ] Les validations sont centralisées
- [ ] Les responsabilités frontend/backend sont bien séparées
- [ ] Les composants UI ne contiennent pas de logique métier complexe
- [ ] Les side-effects sont isolés et identifiables
- [ ] Les services d’infrastructure ne contiennent pas de logique métier

### Couplage & Cohésion

- [ ] Le couplage entre modules est faible
- [ ] La cohésion interne des modules est forte
- [ ] Les dépendances circulaires sont évitées
- [ ] Les imports inter-domaines sont justifiés
- [ ] Les frontières entre domaines fonctionnels sont claires

---

## 3. Qualité du Code

- [ ] Pas de logique métier dans la couche UI
- [ ] Pas de valeurs magiques dans le code
- [ ] Les constantes sont centralisées
- [ ] Gestion correcte des erreurs/exceptions
- [ ] Les logs sont utiles et non verbeux
- [ ] Aucun `console.log`, debug ou trace temporaire
- [ ] Les TODO/FIXME sont justifiés et tracés

---

## 4. Performance

- [ ] Pas de boucle ou traitement inutile
- [ ] Les appels réseau/BDD sont optimisés
- [ ] Les calculs coûteux sont limités
- [ ] Pas de re-render inutile (front)
- [ ] Les structures de données sont adaptées
- [ ] Le lazy loading/caching est utilisé si nécessaire

---

## 5. Sécurité

- [ ] Les entrées utilisateur sont validées
- [ ] Les données sensibles ne sont pas exposées
- [ ] Aucun secret/token/mot de passe dans le code
- [ ] Protection contre les injections (SQL, XSS, etc.)
- [ ] Les permissions et rôles sont vérifiés
- [ ] Les dépendances vulnérables sont évitées

---

## 6. Tests

- [ ] Les cas critiques sont couverts
- [ ] Les tests sont lisibles et maintenables
- [ ] Les tests couvrent les cas limites
- [ ] Les tests ne dépendent pas d’un état externe
- [ ] Les mocks/stubs sont pertinents
- [ ] Les tests passent en local et CI

---

## 7. Git & Pull Request

- [ ] Les commits sont clairs et atomiques
- [ ] Les messages de commit sont explicites
- [ ] La PR est de taille raisonnable
- [ ] La description de PR explique le contexte
- [ ] Les changements sont facilement reviewables
- [ ] Aucun fichier généré inutilement versionné

---

## 8. CI/CD & Configuration

- [ ] La CI passe sans warning critique
- [ ] Les variables d’environnement sont documentées
- [ ] La configuration est externalisée
- [ ] Les scripts/builds sont reproductibles
- [ ] Les migrations sont sûres et réversibles

---

## 9. Front-End (si applicable)

- [ ] Les composants sont réutilisables
- [ ] L’accessibilité est prise en compte
- [ ] Le responsive est vérifié
- [ ] Les états de chargement/erreur sont gérés
- [ ] Les formulaires sont validés côté client
- [ ] Les performances UI sont surveillées

---

## 10. Back-End (si applicable)

- [ ] Les API sont cohérentes et versionnées
- [ ] Les statuts HTTP sont corrects
- [ ] Les erreurs API sont normalisées
- [ ] Les accès BDD sont optimisés
- [ ] Les transactions sont sécurisées
- [ ] Les endpoints sensibles sont protégés

---

# Validation Finale

- [ ] Le code répond bien au besoin métier
- [ ] Le comportement a été testé manuellement
- [ ] Aucun impact non maîtrisé identifié
- [ ] La documentation a été mise à jour
- [ ] Le reviewer comprend facilement les changements
