# Tâche : PDF → issues-result.md → création d’issues GitHub

---

# 1. Entrées

- PDF source :
  docs/JDev - Proposition technique plugin edition mapstore - v1.0.pdf

- Template obligatoire :
  templates/issues-template.md

- Documentation technique de référence :
  https://github.com/geosolutions-it/MapStore2/tree/master/web/client

---

# 2. Sorties

Toutes les productions doivent être générées dans le dossier `outputs/`.

Fichiers attendus :

- outputs/pdf-text.txt  
  → Texte brut extrait du PDF

- outputs/issues-result.md  
  → Liste structurée des issues générées

Aucun autre fichier ne doit être créé.

---

# 3. Objectif

1) Extraire intégralement le texte du PDF.
2) Générer une liste d’issues actionnables en respectant STRICTEMENT le template fourni.
3) Numéroter les issues.
4) Sauvegarder le résultat dans `outputs/issues-result.md`.
5) Afficher le contenu généré et demander confirmation explicite :
   "Le fichier issues-result.md est-il valide ? (oui/non)"
6) Attendre confirmation utilisateur.
7) Créer les issues GitHub via `gh issue create` uniquement après validation.

Ne jamais créer d’issues sans validation explicite.

---

# 4. Format obligatoire des issues

Chaque issue doit respecter exactement la structure suivante :

---

## [Numéro] Titre

Titre :
- Court
- Orienté valeur métier
- < 80 caractères

---

### Description fonctionnelle

Format strict :

En tant que <type d'utilisateur>,  
Je veux <fonctionnalité>,  
Afin de <objectif métier>.

Maximum 3 lignes.
Utiliser des phrases simples et compréhensibles par tous.

---

### Description technique

Contenu attendu :

- Composants MapStore2 concernés
- Interactions principales sans trop détailler (UI, API, state)
- Contraintes générales (droits, performance, UX)
- Dépendances éventuelles (liste succinte)
- Mention que l’i18n doit être utilisée dans le code

Contraintes :

- Rester à un niveau général
- Les puces doivent contenir directement la valeur attendue (pas de préfixe du type `Composants ... :`)
- Chaque puce doit être formulée comme une phrase complète, claire et lisible par un public non technique
- Ne pas fournir d’implémentation détaillée
- Ne pas inclure de snippets de code
- Ne pas décrire pas-à-pas l’implémentation
- Si complexe, détailler l'architecture comme exemple (le développeur est libre de choisir)

L’objectif est d’orienter le développement, pas de le pré-écrire.

---

### Description des droits d’édition et de lecture

Contenu attendu :

- Règles de lecture par rôles
- Règles d’édition par rôles
- Mention explicite que les administrateurs peuvent éditer les champs visibles
- Règles de visibilité des champs (`hidden`)
- Règles de restriction géographique si activées

Contraintes :

- Si un champ est `hidden`, il n’apparaît ni en lecture ni en écriture, pour tous les rôles
- L’écriture peut être autorisée par champ selon le rôle
- Les administrateurs peuvent toujours écrire, uniquement sur les champs visibles
- Les règles doivent être écrites en phrases simples et sans jargon inutile

---

### Référence documentaire

Lister si nécessaire (optionnel):

- Documentation officielle MapStore2
- Lien vers code source concerné
- Lien vers API si utilisée

---

# 5. Contraintes globales

- 1 issue = 1 fonctionnalité précise
- Découpage fin pour faciliter les développements
- Pas de doublons
- Pas d’issue vague
- Maximum 30 issues
- Numérotation obligatoire
- Respect strict du template
- Ne pas inventer d’API ou de composant
- Les éléments techniques doivent rester généraux
- Inclure une issue dédiée à la gestion de `restrictedArea`
- Inclure une issue dédiée à l’utilisation de la configuration du plugin
- Inclure explicitement dans les issues l’impact des droits de lecture/écriture
- Inclure explicitement dans les issues les règles de visibilité des champs (`hidden`)

---

# 6. Règles de qualité

- Issues directement exploitables par un développeur
- Pas d’implémentation détaillée
- Pas de code dans les issues
- Structure homogène entre toutes les issues
- Les descriptions doivent être compréhensibles par des profils non techniques
- Pour l’issue d’interrogation multi-couches, préciser qu’une liste de choix de couche s’affiche si plusieurs couches configurées sont cliquées
- Pour `restrictedArea`, préciser :
  - usage conditionnel uniquement si la configuration est présente
  - opérateurs supportés : `WITHIN`, `CONTAINS`, `INTERSECTS`
  - source de géométrie utilisateur : WKT direct ou URL retournant WKT/JSON
- Pour l’issue « utilisation de la configuration », inclure :
  - un exemple complet de configuration (reprenant la structure présentée dans le PDF)
  - un tableau expliquant chaque élément de configuration (nom, type, description)

---

# 7. Processus d’exécution

1) Extraction du texte
2) Analyse et découpage
3) Génération issues-result.md
4) Affichage
5) Demande de validation
6) Création GitHub via `gh issue create`

Arrêter le processus si une étape échoue.
