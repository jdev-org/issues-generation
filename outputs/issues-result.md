## [1] Cadrer les prérequis techniques du projet


---

### Description fonctionnelle

En tant que chef de projet SIG,
Je veux valider les prérequis techniques en amont,
Afin de sécuriser le démarrage et les tests du plugin.

---

### Description technique

- Le socle de l'extension et l'environnement cible sont pris en compte.
- La version de MapStore2, les accès de recette et la disponibilité des flux WFS-T sont alignés.
- Aucun développement ne démarre tant que les droits et les accès ne sont pas fournis.
- La plateforme de recette, GeoServer et les droits d'édition doivent être disponibles.
- Le système i18n de MapStore2 est utilisé pour tous les textes affichés.
- Un message de réussite ou d'erreur (toast ou alerte) est affiché après chaque action.

---

### Description des droits d'édition et de lecture

- Les utilisateurs ayant un rôle autorisé peuvent consulter les données selon le contexte et la couche.
- Seuls les rôles autorisés pour la couche, ainsi que les administrateurs, peuvent modifier les données.
- Si `restrictedArea` est activée et qu'une zone utilisateur existe, la modification est limitée aux entités situées dans cette zone.
- La suppression est réservée aux rôles autorisés; si rien n'est défini, le comportement prévu par la configuration s'applique.
- Les contrôles techniques (services), les règles métier et les restrictions territoriales sont vérifiés avant l'action.

---

### Référence documentaire

- Documentation officielle MapStore2: https://docs.mapstore.geosolutionsgroup.com/en/latest/developer-guide/extensions/
- Lien vers code source concerné: https://github.com/geosolutions-it/MapStore2/tree/master/web/client

---

## [2] Initialiser un plugin autonome sans modifier le coeur MapStore2


---

### Description fonctionnelle

En tant qu'administrateur SIG,
Je veux un plugin indépendant de la table attributaire native,
Afin de déployer l'outil sans patch du coeur MapStore2.

---

### Description technique

- Le système de plugins, `SidebarMenu` et le panneau latéral sont utilisés.
- Le plugin s'active et affiche un panneau dédié.
- L'intégration se fait via une extension zip, sans modifier le coeur.
- La configuration du contexte et de l'extension est nécessaire.
- La configuration doit distinguer la visibilité (`hidden`) et les droits d'écriture par champ selon le rôle.
- Le système i18n de MapStore2 est utilisé pour tous les textes affichés.
- Un message de réussite ou d'erreur (toast ou alerte) est affiché après chaque action.

---

### Description des droits d'édition et de lecture

- Les utilisateurs ayant un rôle autorisé peuvent consulter les données selon le contexte et la couche.
- Seuls les rôles autorisés pour la couche, ainsi que les administrateurs, peuvent modifier les données.
- Si `restrictedArea` est activée et qu'une zone utilisateur existe, la modification est limitée aux entités situées dans cette zone.
- La suppression est réservée aux rôles autorisés; si rien n'est défini, le comportement prévu par la configuration s'applique.
- Les contrôles techniques (services), les règles métier et les restrictions territoriales sont vérifiés avant l'action.

---

## [3] Configurer l'entrée UI du plugin (icône, tooltip, titre)


---

### Description fonctionnelle

En tant qu'administrateur MapStore2,
Je veux personnaliser l'entrée du plugin dans la barre latérale,
Afin d'adapter l'outil au contexte métier.

---

### Description technique

- Le bouton du plugin et l'en-tête du panneau sont pris en charge.
- La configuration `cfg` est lue et ses valeurs sont appliquées dans le panneau.
- L'interface reste cohérente et affiche un état initial sans données.
- La configuration JSON du contexte est utilisée.
- Le système i18n de MapStore2 est utilisé pour tous les textes affichés.
- Un message de réussite ou d'erreur (toast ou alerte) est affiché après chaque action.

---

### Description des droits d'édition et de lecture

- Les utilisateurs ayant un rôle autorisé peuvent consulter les données selon le contexte et la couche.
- Seuls les rôles autorisés pour la couche, ainsi que les administrateurs, peuvent modifier les données.
- Si `restrictedArea` est activée et qu'une zone utilisateur existe, la modification est limitée aux entités situées dans cette zone.
- La suppression est réservée aux rôles autorisés; si rien n'est défini, le comportement prévu par la configuration s'applique.
- Les contrôles techniques (services), les règles métier et les restrictions territoriales sont vérifiés avant l'action.

---

## [4] Désactiver l'identification native pendant l'usage du plugin


---

### Description fonctionnelle

En tant qu'utilisateur cartographique,
Je veux éviter les conflits entre outils d'interrogation,
Afin d'avoir un comportement de clic carte unique.

---

### Description technique

- L'identification native et l'état d'activation du plugin sont gérés ensemble.
- L'identification native est désactivée à l'ouverture, puis réactivée à la fermeture.
- Le retour à l'état nominal est garanti.
- Les actions globales de contrôle d'outil carte sont utilisées.
- Le système i18n de MapStore2 est utilisé pour tous les textes affichés.
- Un message de réussite ou d'erreur (toast ou alerte) est affiché après chaque action.

---

### Description des droits d'édition et de lecture

- Les utilisateurs ayant un rôle autorisé peuvent consulter les données selon le contexte et la couche.
- Seuls les rôles autorisés pour la couche, ainsi que les administrateurs, peuvent modifier les données.
- Si `restrictedArea` est activée et qu'une zone utilisateur existe, la modification est limitée aux entités situées dans cette zone.
- La suppression est réservée aux rôles autorisés; si rien n'est défini, le comportement prévu par la configuration s'applique.
- Les contrôles techniques (services), les règles métier et les restrictions territoriales sont vérifiés avant l'action.

---

## [5] Interroger plusieurs couches configurées au clic carte


---

### Description fonctionnelle

En tant qu'utilisateur métier,
Je veux interroger les couches autorisées par configuration,
Afin d'afficher les entités concernées par mon clic.

---

### Description technique

- La gestion du clic, le moteur d'interrogation et l'état des résultats sont pris en charge.
- Les appels OGC sur les couches configurées sont agrégés, avec une liste de choix de couche si plusieurs couches sont concernées par le clic.
- Les filtres de couches sont appliqués et un message utilisateur est affiché en cas d'absence de résultat.
- Les services OGC de GeoServer sont requis.
- Le système i18n de MapStore2 est utilisé pour tous les textes affichés.
- Un message de réussite ou d'erreur (toast ou alerte) est affiché après chaque action.

---

### Description des droits d'édition et de lecture

- Les utilisateurs ayant un rôle autorisé peuvent consulter les données selon le contexte et la couche.
- Seuls les rôles autorisés pour la couche, ainsi que les administrateurs, peuvent modifier les données.
- Si `restrictedArea` est activée et qu'une zone utilisateur existe, la modification est limitée aux entités situées dans cette zone.
- La suppression est réservée aux rôles autorisés; si rien n'est défini, le comportement prévu par la configuration s'applique.
- Les contrôles techniques (services), les règles métier et les restrictions territoriales sont vérifiés avant l'action.

---

### Référence documentaire

- Documentation officielle MapStore2: https://docs.mapstore.geosolutionsgroup.com/en/latest/developer-guide/query/
- Lien vers API si utilisée: https://docs.geoserver.org/stable/en/user/services/wfs/reference.html

---

## [14] Documenter l'utilisation de la configuration du plugin


---

### Description fonctionnelle

En tant qu'administrateur MapStore2,
Je veux un guide clair d'utilisation de la configuration du plugin,
Afin de paramétrer les couches, les champs et les droits sans ambiguïté.

---

### Description technique

- Une documentation dédiée explique comment la configuration est lue et appliquée dans le plugin.
- Un exemple complet de configuration est fourni, dans un format prêt à adapter au contexte.
- Chaque élément de configuration est expliqué dans un tableau avec son rôle, son type et son impact.
- Les règles de visibilité (`hidden`), d'édition par rôle, de restriction de zone et d'auto-remplissage sont explicitées.
- Le système i18n de MapStore2 est utilisé pour tous les textes affichés.
- Un message de réussite ou d'erreur (toast ou alerte) est affiché après chaque action.

Exemple complet de configuration :

```json
{
  "cfg": {
    "tooltip": "Saisie ZAE",
    "icon": "pencil",
    "title": "Saisie attributaire",
    "layers": [
      {
        "name": "zae:zones_activite",
        "hidden": ["id", "created_at"],
        "roles": {
          "read": ["USER", "ZA_EDITOR", "ADMIN"],
          "edit": ["ZA_EDITOR", "ADMIN"],
          "delete": ["ZA_ADMIN", "ADMIN"]
        },
        "fields": [
          ["nom", "Nom", "string", true, true, ["ZA_EDITOR", "ADMIN"]],
          ["statut", "Statut", "list", true, true, ["ZA_EDITOR", "ADMIN"]],
          ["commentaire", "Commentaire", "textarea", true, false, ["ZA_EDITOR", "ADMIN"]],
          ["date_maj", "Date de mise à jour", "date", false, false, []],
          ["auteur", "Auteur", "string", false, false, []]
        ],
        "restrictedArea": {
          "operator": "WITHIN",
          "geometrySource": "url",
          "url": "/console/account/areaofcompetence",
          "allowedRoles": ["ADMIN"]
        },
        "autofill": [
          { "field": "auteur", "source": "sec-username" },
          { "field": "date_maj", "source": "save-date" }
        ]
      }
    ]
  }
}
```

Tableau d'explication des éléments :

| Élément | Type | Description |
|---|---|---|
| `cfg.tooltip` | string | Texte affiché au survol du bouton du plugin |
| `cfg.icon` | string | Icône du bouton du plugin |
| `cfg.title` | string | Titre affiché dans l'en-tête du panneau |
| `layers[].name` | string | Nom complet de la couche à interroger/éditer |
| `layers[].hidden` | array | Champs invisibles en lecture et en écriture pour tous les rôles |
| `layers[].roles.read` | array | Rôles autorisés à lire les données |
| `layers[].roles.edit` | array | Rôles autorisés à activer l'édition |
| `layers[].roles.delete` | array | Rôles autorisés à supprimer une entité |
| `layers[].fields` | array | Définition des champs: nom brut, label, type, éditable, obligatoire, rôles de saisie |
| `restrictedArea.operator` | string | Opérateur spatial (`WITHIN`, `CONTAINS`, `INTERSECTS`) |
| `restrictedArea.geometrySource` | string | Source de la géométrie utilisateur (`wkt` ou `url`) |
| `restrictedArea.url` | string | URL qui retourne la géométrie utilisateur (WKT/JSON) |
| `restrictedArea.allowedRoles` | array | Rôles qui contournent la restriction de zone |
| `autofill[].field` | string | Champ cible à remplir automatiquement |
| `autofill[].source` | string | Source de la valeur (`save-date`, header comme `sec-username`) |

---

### Description des droits d'édition et de lecture

- Les utilisateurs ayant un rôle autorisé peuvent consulter les données selon le contexte et la couche.
- Seuls les rôles autorisés pour la couche, ainsi que les administrateurs, peuvent modifier les données.
- Si `restrictedArea` est activée et qu'une zone utilisateur existe, la modification est limitée aux entités correspondantes selon `WITHIN`, `CONTAINS` ou `INTERSECTS`.
- Pour chaque champ visible, les droits d'écriture dépendent du rôle; les administrateurs peuvent toujours modifier les champs visibles.
- Les champs présents dans `hidden` ne sont jamais affichés en lecture ni en écriture.

---

### Référence documentaire

- Documentation officielle MapStore2: https://docs.mapstore.geosolutionsgroup.com/en/latest/developer-guide/plugins-documentation/
- Lien vers code source concerné: https://github.com/geosolutions-it/MapStore2/tree/master/web/client
- Lien vers section du PDF (page X): section 4.8 et exemple de structure de configuration (pages 10-11)

---

## [6] Gérer précisément les cas multi-résultats couche et entité


---

### Description fonctionnelle

En tant qu'utilisateur métier,
Je veux sélectionner couche puis entité quand nécessaire,
Afin d'afficher la fiche attributaire correcte.

---

### Description technique

- Des listes de sélection couche/entité et un panneau de détail sont affichés.
- Une liste de couches apparaît en cas de recouvrement, puis une liste d'entités est proposée selon la couche choisie, avec auto-sélection si résultat unique.
- La seconde liste reste grisée tant que la couche n'est pas choisie.
- La structure de réponse d'interrogation OGC doit être respectée.
- Le système i18n de MapStore2 est utilisé pour tous les textes affichés.
- Un message de réussite ou d'erreur (toast ou alerte) est affiché après chaque action.

---

### Description des droits d'édition et de lecture

- Les utilisateurs ayant un rôle autorisé peuvent consulter les données selon le contexte et la couche.
- Seuls les rôles autorisés pour la couche, ainsi que les administrateurs, peuvent modifier les données.
- Si `restrictedArea` est activée et qu'une zone utilisateur existe, la modification est limitée aux entités situées dans cette zone.
- La suppression est réservée aux rôles autorisés; si rien n'est défini, le comportement prévu par la configuration s'applique.
- Les contrôles techniques (services), les règles métier et les restrictions territoriales sont vérifiés avant l'action.

---

## [7] Afficher les attributs en lecture avec masquage et labels métiers


---

### Description fonctionnelle

En tant qu'utilisateur lecteur,
Je veux visualiser un tableau d'attributs clair,
Afin d'exploiter les données sans voir les champs interdits.

---

### Description technique

- Un tableau attributaire en lecture est utilisé pour afficher les données.
- Le masquage `hidden` et les labels personnalisés sont appliqués.
- Un champ `hidden` n'apparaît jamais en lecture ni en écriture, quel que soit le rôle, y compris admin.
- La configuration des champs par couche est prise en compte.
- Le système i18n de MapStore2 est utilisé pour tous les textes affichés.
- Un message de réussite ou d'erreur (toast ou alerte) est affiché après chaque action.

---

### Description des droits d'édition et de lecture

- Les utilisateurs ayant un rôle autorisé peuvent consulter les données selon le contexte et la couche.
- Seuls les rôles autorisés pour la couche, ainsi que les administrateurs, peuvent modifier les données, uniquement sur les champs visibles.
- Pour chaque champ visible, les droits d'écriture dépendent du rôle; les administrateurs peuvent toujours modifier les champs visibles.
- Si `restrictedArea` est activée et qu'une zone utilisateur existe, la modification est limitée aux entités situées dans cette zone.
- La suppression est réservée aux rôles autorisés; si rien n'est défini, le comportement prévu par la configuration s'applique.
- Les contrôles techniques (services), les règles métier et les restrictions territoriales sont vérifiés avant l'action.

---

## [8] Activer l'édition par rôles avec types de champs supportés


---

### Description fonctionnelle

En tant qu'éditeur,
Je veux modifier les attributs selon mes droits,
Afin de mettre à jour la donnée avec les bons contrôles.

---

### Description technique

- Un formulaire d'édition avec ses contrôles de saisie est utilisé.
- La bascule lecture/écriture est gérée avec les types `string`, `textarea`, `number`, `date` et `list`.
- Le mode édition est réservé aux rôles autorisés et aux administrateurs; si active, la restriction de zone limite les entités éditables.
- Les champs `hidden` sont exclus des formulaires; l'écriture est gérée champ par champ selon les rôles, avec exception admin sur les champs visibles.
- La configuration des rôles et le typage des champs sont requis.
- Le système i18n de MapStore2 est utilisé pour tous les textes affichés.
- Un message de réussite ou d'erreur (toast ou alerte) est affiché après chaque action.

---

### Description des droits d'édition et de lecture

- Les utilisateurs ayant un rôle autorisé peuvent consulter les données selon le contexte et la couche.
- Seuls les rôles autorisés pour la couche, ainsi que les administrateurs, peuvent modifier les données, uniquement sur les champs visibles.
- Pour chaque champ visible, les droits d'écriture dépendent du rôle; les administrateurs peuvent toujours modifier les champs visibles.
- Si `restrictedArea` est activée et qu'une zone utilisateur existe, la modification est limitée aux entités situées dans cette zone.
- La suppression est réservée aux rôles autorisés; si rien n'est défini, le comportement prévu par la configuration s'applique.
- Les contrôles techniques (services), les règles métier et les restrictions territoriales sont vérifiés avant l'action.

---

## [9] Appliquer validations obligatoires et auto-remplissage à la sauvegarde


---

### Description fonctionnelle

En tant qu'éditeur,
Je veux empêcher les sauvegardes incomplètes,
Afin de garantir qualité et traçabilité des mises à jour.

---

### Description technique

- La validation du formulaire et la chaîne de sauvegarde sont appliquées.
- Les champs requis sont marqués, la sauvegarde est bloquée s'ils sont vides, et l'auto-remplissage date/header est appliqué.
- Un message explicite est affiché en cas d'erreur, avec un comportement homogène.
- Les valeurs du header (par exemple l'identifiant utilisateur) doivent être accessibles.
- Le système i18n de MapStore2 est utilisé pour tous les textes affichés.
- Un message de réussite ou d'erreur (toast ou alerte) est affiché après chaque action.

---

### Description des droits d'édition et de lecture

- Les utilisateurs ayant un rôle autorisé peuvent consulter les données selon le contexte et la couche.
- Seuls les rôles autorisés pour la couche, ainsi que les administrateurs, peuvent modifier les données.
- Si `restrictedArea` est activée et qu'une zone utilisateur existe, la modification est limitée aux entités situées dans cette zone.
- La suppression est réservée aux rôles autorisés; si rien n'est défini, le comportement prévu par la configuration s'applique.
- Les contrôles techniques (services), les règles métier et les restrictions territoriales sont vérifiés avant l'action.

---

## [10] Contrôler la zone de compétence avant passage en édition


---

### Description fonctionnelle

En tant qu'administrateur métier,
Je veux restreindre l'édition à la zone de compétence,
Afin d'appliquer les règles territoriales de sécurité.

---

### Description technique

- Un contrôle d'autorisation est réalisé avant le passage en mode édition.
- Une requête de zone de compétence et un contrôle spatial cross-layer permettent de décider autoriser/refuser.
- Les rôles de contournement (`allowedRoles`) sont gérés, avec un message clair en cas de refus.
- L'URL `/console/account/areaofcompetence`, GeoServer et l'opérateur spatial sont utilisés.
- Le système i18n de MapStore2 est utilisé pour tous les textes affichés.
- Un message de réussite ou d'erreur (toast ou alerte) est affiché après chaque action.

---

### Description des droits d'édition et de lecture

- Les utilisateurs ayant un rôle autorisé peuvent consulter les données selon le contexte et la couche.
- Seuls les rôles autorisés pour la couche, ainsi que les administrateurs, peuvent modifier les données.
- Si `restrictedArea` est activée et qu'une zone utilisateur existe, la modification est limitée aux entités situées dans cette zone.
- La suppression est réservée aux rôles autorisés; si rien n'est défini, le comportement prévu par la configuration s'applique.
- Les contrôles techniques (services), les règles métier et les restrictions territoriales sont vérifiés avant l'action.

---

### Référence documentaire

- Lien vers API si utilisée: https://docs.geoserver.org/stable/en/user/services/wfs/reference.html

---

## [11] Gérer la toolbar d'édition et la suppression par rôles


---

### Description fonctionnelle

En tant qu'éditeur,
Je veux sauvegarder, annuler ou supprimer depuis la toolbar,
Afin de finaliser le cycle d'édition de manière contrôlée.

---

### Description technique

- La barre d'actions d'édition et la gestion transactionnelle sont prises en charge.
- Les actions supprimer/annuler/sauvegarder sont exécutées avec un retour d'état.
- La suppression est pilotée par rôles par couche, avec un comportement par défaut pour les éditeurs si non configuré.
- Les transactions WFS-T et la sécurité GeoServer sont nécessaires.
- Le système i18n de MapStore2 est utilisé pour tous les textes affichés.
- Un message de réussite ou d'erreur (toast ou alerte) est affiché après chaque action.

---

### Description des droits d'édition et de lecture

- Les utilisateurs ayant un rôle autorisé peuvent consulter les données selon le contexte et la couche.
- Seuls les rôles autorisés pour la couche, ainsi que les administrateurs, peuvent modifier les données.
- Si `restrictedArea` est activée et qu'une zone utilisateur existe, la modification est limitée aux entités situées dans cette zone.
- La suppression est réservée aux rôles autorisés; si rien n'est défini, le comportement prévu par la configuration s'applique.
- Les contrôles techniques (services), les règles métier et les restrictions territoriales sont vérifiés avant l'action.

---

## [12] Contraindre l'édition aux flux WFS-T et documenter la généricité


---

### Description fonctionnelle

En tant qu'équipe projet,
Je veux une architecture réutilisable sur plusieurs couches,
Afin d'éviter les dépendances schéma et les risques de sécurité.

---

### Description technique

- La configuration du plugin et la chaîne d'édition sont structurées.
- L'édition passe uniquement via des services WFS-T publiés.
- Aucune connexion directe à la base de données n'est autorisée, et la configuration doit être claire.
- La publication GeoServer et les conventions de configuration `fields` sont requises.
- Le système i18n de MapStore2 est utilisé pour tous les textes affichés.
- Un message de réussite ou d'erreur (toast ou alerte) est affiché après chaque action.

---

### Description des droits d'édition et de lecture

- Les utilisateurs ayant un rôle autorisé peuvent consulter les données selon le contexte et la couche.
- Seuls les rôles autorisés pour la couche, ainsi que les administrateurs, peuvent modifier les données.
- Si `restrictedArea` est activée et qu'une zone utilisateur existe, la modification est limitée aux entités situées dans cette zone.
- La suppression est réservée aux rôles autorisés; si rien n'est défini, le comportement prévu par la configuration s'applique.
- Les contrôles techniques (services), les règles métier et les restrictions territoriales sont vérifiés avant l'action.

---

### Référence documentaire

- Documentation officielle MapStore2: https://docs.mapstore.geosolutionsgroup.com/en/latest/developer-guide/plugins-documentation/
- Lien vers code source concerné: https://github.com/geosolutions-it/MapStore2/tree/master/web/client
- Lien vers API si utilisée: https://docs.geoserver.org/stable/en/user/services/wfs/reference.html

---
## [13] Prendre en compte la configuration `restrictedArea`


---

### Description fonctionnelle

En tant qu'administrateur métier,
Je veux appliquer la zone de restriction utilisateur en édition,
Afin de limiter les modifications aux entités autorisées.

---

### Description technique

- Le contrôle d'autorisation d'édition et le filtre spatial sont appliqués.
- La configuration `restrictedArea` est lue, la zone utilisateur est récupérée, puis un test spatial est effectué avant édition.
- Les opérateurs `WITHIN`, `CONTAINS` et `INTERSECTS` sont supportés, avec un message clair en cas de refus.
- La zone peut être fournie en WKT direct ou récupérée via une URL qui renvoie du WKT ou du JSON.
- Exemple de configuration: `restrictedArea: { "operator": "WITHIN", "geometrySource": "wkt|url", "url": "/console/account/areaofcompetence", "allowedRoles": ["ADMIN"] }`.
- Le système i18n de MapStore2 est utilisé pour tous les textes affichés.
- Un message de réussite ou d'erreur (toast ou alerte) est affiché après chaque action.

---

### Description des droits d'édition et de lecture

- Les utilisateurs ayant un rôle autorisé peuvent consulter les données selon le contexte et la couche.
- Seuls les rôles autorisés pour la couche, ainsi que les administrateurs, peuvent modifier les données.
- Si `restrictedArea` est activée et qu'une zone utilisateur existe, la modification est limitée aux entités correspondantes selon `WITHIN`, `CONTAINS` ou `INTERSECTS`.
- Les contrôles techniques (services), les règles métier et les restrictions territoriales sont vérifiés avant l'action.

---

### Référence documentaire

- Documentation officielle MapStore2: https://docs.mapstore.geosolutionsgroup.com/en/latest/developer-guide/query/
- Lien vers API si utilisée: https://docs.geoserver.org/stable/en/user/services/wfs/reference.html

---
