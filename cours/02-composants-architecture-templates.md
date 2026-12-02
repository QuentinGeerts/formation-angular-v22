# 2. Composants, architecture et bases des templates

> **Objectifs** : à la fin de ce chapitre, vous savez lire la structure d'un projet Angular, écrire un composant, afficher des données dans un template, composer des composants et organiser vos dossiers.
>
> **Prérequis** : chapitre 1.

## Sommaire

- [2.1 Structure du projet et chemin de démarrage](#21-structure-du-projet-et-chemin-de-démarrage)
- [2.2 Anatomie d'un composant](#22-anatomie-dun-composant)
- [2.3 Bases des templates : interpolation, événements, `@if` et `@for`](#23-bases-des-templates--interpolation-événements-if-et-for)
- [2.4 Composer des composants](#24-composer-des-composants)
- [2.5 Sélecteurs et styles](#25-sélecteurs-et-styles)
- [2.6 Architecture de dossiers](#26-architecture-de-dossiers)

## 2.1 Structure du projet et chemin de démarrage

**Définition** — Le **chemin de démarrage** est la suite de fichiers que le navigateur et Angular parcourent pour afficher la première page. Elle va de `index.html` au composant racine, en passant par `main.ts` et la configuration de l'application.

Voici les fichiers importants d'un projet généré :

```text
my-app/
├── angular.json          configuration du workspace et du build
├── package.json          dépendances et scripts npm
├── public/               fichiers statiques copiés tels quels
└── src/
    ├── index.html        page HTML unique, contient <app-root>
    ├── main.ts           point d'entrée : démarre l'application
    ├── styles.css        styles globaux
    └── app/
        ├── app.config.ts configuration : providers de l'application
        ├── app.routes.ts table des routes (chapitre 10)
        ├── app.ts        composant racine, classe App
        ├── app.html      template du composant racine
        └── app.css       styles du composant racine
```

Le parcours se déroule en quatre étapes :

1. Le navigateur charge `index.html`, qui contient la balise `<app-root>`.
2. Le fichier `main.ts` appelle `bootstrapApplication`, qui démarre l'application avec un composant standalone comme racine.
3. Cet appel reçoit la configuration `appConfig`, qui liste les **providers** : des déclarations qui rendent des services disponibles (voir le chapitre 7).
4. Angular affiche le template du composant `App` à l'intérieur de la balise `<app-root>`, qui reste dans la page : c'est l'élément hôte du composant (voir le chapitre 5).

Dans `angular.json`, l'option `browser` pointe vers `src/main.ts`, et le `prefix` vaut `app` : c'est l'origine du préfixe des sélecteurs.

**Exemple**

```html
<!-- src/index.html (extrait) -->
<body>
  <app-root></app-root>
</body>
```

```ts
// src/main.ts
import { bootstrapApplication } from '@angular/platform-browser';
import { appConfig } from './app/app.config';
import { App } from './app/app';

bootstrapApplication(App, appConfig).catch((err) => console.error(err));
```

```ts
// src/app/app.config.ts
import { ApplicationConfig, provideBrowserGlobalErrorListeners } from '@angular/core';
import { provideRouter } from '@angular/router';
import { routes } from './app.routes';

export const appConfig: ApplicationConfig = {
  providers: [provideBrowserGlobalErrorListeners(), provideRouter(routes)],
};
```

Ici, `provideBrowserGlobalErrorListeners()` transmet les erreurs non gérées du navigateur au gestionnaire d'erreurs d'Angular. `provideRouter(routes)` active le routing.

**À retenir**

- Chemin de démarrage : `index.html` (`<app-root>`), `main.ts`, `app.config.ts`, composant `App`, son template.
- `bootstrapApplication(App, appConfig)` démarre l'application avec un composant standalone.
- `app.config.ts` regroupe les providers globaux.
- Tout le code d'interface vit dans `src/`.

**Piège fréquent** — Chercher un fichier `app.module.ts` dans un projet récent : il n'existe plus, car la configuration passe par `app.config.ts`.

📖 Documentation officielle : [bootstrapApplication](https://angular.dev/api/platform-browser/bootstrapApplication) · [provideBrowserGlobalErrorListeners](https://angular.dev/api/core/provideBrowserGlobalErrorListeners) · [Style Guide](https://angular.dev/style-guide)

## 2.2 Anatomie d'un composant

**Définition** — Un composant est la brique de base d'une application Angular. Il associe une classe TypeScript (le comportement), un template HTML (l'affichage), un sélecteur CSS (le nom de la balise) et, au besoin, des styles.

Le décorateur `@Component` porte la configuration. Les propriétés courantes sont les suivantes :

| Propriété | Rôle |
|---|---|
| `selector` | Nom de la balise qui représente le composant. |
| `template` / `templateUrl` | Template écrit dans le décorateur, ou chemin d'un fichier HTML. |
| `styles` / `styleUrl` | Styles écrits dans le décorateur, ou chemin d'un fichier CSS. |
| `imports` | Composants, directives et pipes utilisés dans le template. |

Un composant est standalone par défaut : il n'est pas nécessaire d'écrire `standalone: true`. Les chemins `templateUrl` et `styleUrl` sont relatifs au dossier du composant.

Par convention actuelle, les trois fichiers d'un composant partagent le même nom de base : `user-profile.ts`, `user-profile.html`, `user-profile.css`. La classe se nomme `UserProfile`. Le Style Guide recommande ce nommage avec tirets, sans suffixe `.component`.

Utilisez un template inline pour un petit composant. Passez à des fichiers séparés dès que le template dépasse une dizaine de lignes.

**Exemple**

```ts
// src/app/user-profile/user-profile.ts
import { Component } from '@angular/core';

@Component({
  selector: 'app-user-profile',
  templateUrl: './user-profile.html',
  styleUrl: './user-profile.css',
})
export class UserProfile {
  protected readonly userName = 'Camille';
}
```

```html
<!-- src/app/user-profile/user-profile.html -->
<h2>Profil de {{ userName }}</h2>
```

```css
/* src/app/user-profile/user-profile.css */
h2 {
  color: teal;
}
```

Le membre `userName` n'est utilisé que par le template : il est donc `protected`.

**À retenir**

- Un composant = classe + template + sélecteur (+ styles), configurés par `@Component`.
- Standalone par défaut : pas de `standalone: true`.
- Fichiers sans suffixe : `user-profile.ts`, `user-profile.html`, `user-profile.css`.
- `imports` liste ce que le template utilise.

**Piège fréquent** — Oublier d'ajouter un composant à `imports` avant de l'utiliser dans un template : Angular ne reconnaît pas la balise.

📖 Documentation officielle : [Anatomie d'un composant](https://angular.dev/guide/components) · [Components (essentials)](https://angular.dev/essentials/components) · [Style Guide](https://angular.dev/style-guide)

## 2.3 Bases des templates : interpolation, événements, `@if` et `@for`

**Définition** — Un **template** est du HTML enrichi de syntaxe Angular. Les accolades `{{ }}` affichent une valeur, les parenthèses `( )` écoutent un événement, et les blocs `@if` et `@for` affichent du contenu de façon conditionnelle ou répétée.

**Interpolation.** `{{ expression }}` insère le résultat de l'expression comme texte. Les valeurs `null` et `undefined` donnent une chaîne vide.

Pour une valeur qui change, utilisez un signal et lisez-le avec des parenthèses : `{{ count() }}`. Les signaux sont expliqués au chapitre 3.

**Événements.** `(click)="action()"` exécute l'instruction à chaque clic. La variable `$event` donne accès à l'objet événement du navigateur.

**`@if` et `@else`.** Le bloc `@if (condition) { … }` n'affiche son contenu que si la condition est vraie. Ajoutez `@else if` ou `@else` pour les alternatives.

**`@for`.** `@for (item of items; track item.id) { … }` répète un bloc pour chaque élément. L'expression `track` est obligatoire : elle relie chaque élément à son nœud du DOM, pour modifier le moins possible la page.

Choisissez une propriété unique, comme `id`. Le bloc `@empty` s'affiche si la liste est vide.

Le détail de ces fonctions est au chapitre 4.

**Exemple**

```ts
// src/app/task-summary/task-summary.ts
import { Component, signal } from '@angular/core';

@Component({
  selector: 'app-task-summary',
  template: `
    <h2>Tâches ({{ tasks.length }})</h2>
    <button (click)="isDone.set(!isDone())">Basculer l'état</button>
    @if (isDone()) {
      <p>Tout est terminé.</p>
    } @else {
      <p>Il reste du travail.</p>
    }
    <ul>
      @for (task of tasks; track task.id) {
        <li>{{ task.label }}</li>
      } @empty {
        <li>Aucune tâche.</li>
      }
    </ul>
  `,
})
export class TaskSummary {
  protected readonly isDone = signal(false); // voir le chapitre 3
  protected readonly tasks = [
    { id: 1, label: 'Écrire le rapport' },
    { id: 2, label: 'Relire le code' },
  ];
}
```

**À retenir**

- `{{ }}` affiche une valeur ; `(click)` réagit à un événement.
- `@if` / `@else` affichent du contenu selon une condition.
- `@for` demande toujours `track` ; `@empty` couvre le cas de la liste vide.
- Un état qui change se range dans un signal (chapitre 3), lu avec `()`.

**Piège fréquent** — Oublier les parenthèses en lisant un signal dans le template : `{{ isDone }}` n'affiche pas la valeur, il faut écrire `{{ isDone() }}`.

📖 Documentation officielle : [Binding](https://angular.dev/guide/templates/binding) · [Événements](https://angular.dev/guide/templates/event-listeners) · [Control flow](https://angular.dev/guide/templates/control-flow) · [Templates](https://angular.dev/guide/templates)

## 2.4 Composer des composants

**Définition** — **Composer** des composants, c'est construire une interface en plaçant des composants enfants dans le template d'un composant parent. C'est ainsi qu'on obtient l'arbre de composants d'une application.

Trois étapes sont nécessaires pour utiliser un composant enfant :

1. importer sa classe dans le fichier TypeScript du parent ;
2. l'ajouter au tableau `imports` du décorateur du parent ;
3. écrire son sélecteur comme balise dans le template du parent.

Les composants sans contenu interne peuvent s'écrire avec une balise auto-fermante : `<app-task-card />`. Le même composant peut apparaître plusieurs fois ; chaque occurrence a ses propres données.

Le composant racine `App` est le parent de tous les autres. Il affiche, par exemple, un en-tête, le contenu principal puis un pied de page. Cette décomposition rend chaque morceau plus simple à lire, à réutiliser et à tester.

L'échange de données entre parent et enfant (inputs et outputs) est traité au chapitre 5.

**Exemple**

```ts
// src/app/task-card/task-card.ts
import { Component } from '@angular/core';

@Component({
  selector: 'app-task-card',
  template: `<p>Une tâche</p>`,
})
export class TaskCard {}
```

```ts
// src/app/board/board.ts
import { Component } from '@angular/core';
import { TaskCard } from '../task-card/task-card';

@Component({
  selector: 'app-board',
  imports: [TaskCard],
  template: `
    <h1>Mon tableau</h1>
    <app-task-card />
    <app-task-card />
  `,
})
export class Board {}
```

Le composant `Board` affiche deux fois `TaskCard`.

**À retenir**

- Pour utiliser un enfant : importer la classe, l'ajouter à `imports`, écrire son sélecteur.
- Un composant peut être utilisé autant de fois que nécessaire.
- Une application est un arbre de composants, avec `App` à la racine.

**Piège fréquent** — Importer la classe en haut du fichier sans l'ajouter au tableau `imports` du décorateur : le template ne la reconnaît pas.

📖 Documentation officielle : [Components (essentials)](https://angular.dev/essentials/components) · [Anatomie d'un composant](https://angular.dev/guide/components)

## 2.5 Sélecteurs et styles

**Définition** — Le **sélecteur** est le sélecteur CSS qui indique à Angular où afficher un composant. Les **styles** d'un composant, par défaut, ne s'appliquent qu'à son propre template : on parle d'encapsulation.

**Sélecteurs.** Angular accepte les sélecteurs de type (`app-card`), d'attribut (`[app-upload]`) et de classe (`.menu-item`). Il accepte aussi la pseudo-classe `:not`, leur concaténation (`button[app-upload]`) et des listes séparées par des virgules.

Il ne gère pas les combinateurs (descendant, enfant), ni les autres pseudo-classes. Pour un composant, utilisez presque toujours un nom d'élément avec un tiret. Un sélecteur d'attribut en `camelCase` comme `[appHighlight]` est réservé aux directives (chapitre 6).

**Préfixe.** Choisissez un préfixe court et cohérent pour tous vos composants. La CLI utilise `app-` par défaut. N'utilisez jamais `ng`, réservé à Angular.

**Styles.** On les écrit dans `styles` (inline) ou dans un fichier lié par `styleUrl`. Le mode d'encapsulation par défaut, `Emulated`, ajoute un attribut unique aux éléments du composant et aux sélecteurs CSS, pour isoler les règles. Les styles globaux restent dans `src/styles.css`.

Le sélecteur `:host` cible l'élément hôte du composant, c'est-à-dire sa propre balise. D'autres modes existent : `ShadowDom` utilise le Shadow DOM, mécanisme natif du navigateur qui isole une partie de la page. Le mode `None` rend les styles globaux.

`::ng-deep` fait sortir une règle du composant pour atteindre ses enfants. Il n'est conservé que pour la compatibilité : ne l'utilisez pas dans du nouveau code.

**Exemple**

```ts
// src/app/menu-item/menu-item.ts
import { Component } from '@angular/core';

@Component({
  selector: 'app-menu-item',
  template: `<a href="#">Accueil</a>`,
  styles: `
    :host {
      display: block;
    }
    a {
      color: teal;
    }
  `,
})
export class MenuItem {}
```

La règle `a` ne touche que les liens de ce composant. La règle `:host` donne un affichage en bloc à la balise `<app-menu-item>` elle-même.

**À retenir**

- Sélecteur d'un composant : élément préfixé et avec tiret, comme `app-menu-item`.
- Le préfixe `app-` est le défaut de la CLI ; `ng` est interdit.
- Les styles sont isolés par composant (`Emulated`) ; `:host` cible la balise du composant.
- Évitez `::ng-deep` et `ViewEncapsulation.None` sauf nécessité.

**Piège fréquent** — Espérer qu'une règle écrite dans le CSS d'un composant parent change l'apparence des éléments internes d'un enfant : l'encapsulation l'empêche.

📖 Documentation officielle : [Sélecteurs](https://angular.dev/guide/components/selectors) · [Styles](https://angular.dev/guide/components/styling)

## 2.6 Architecture de dossiers

**Définition** — L'**architecture de dossiers** est la façon de ranger les fichiers dans `src/app/`. Cette section distingue trois niveaux : ce que recommande le Style Guide officiel, une convention répandue en entreprise (non officielle), et le monorepo.

### Niveau 1 : le Style Guide officiel

Le Style Guide d'Angular recommande de :

- organiser les dossiers par fonctionnalité ou thème, pas par type de fichier : évitez des dossiers `components/`, `directives/` ou `services/` ;
- écrire une notion par fichier (un composant, une directive ou un service) ;
- nommer les fichiers avec des tirets, d'après la classe qu'ils contiennent ;
- placer les tests à côté du code testé (`user-profile.spec.ts`) ;
- garder le code d'interface dans `src/` et démarrer l'application dans `main.ts` ;
- regrouper les fichiers étroitement liés dans un même dossier.

### Niveau 2 : une convention d'entreprise, non officielle

Cette organisation n'est pas imposée par Angular. Elle est courante car elle reste lisible quand le projet grossit :

- `core/` : éléments présents en un seul exemplaire (layout, interceptors (chapitre 8), guards globaux (chapitre 10)) ;
- `shared/` : éléments réutilisables, sans logique métier ;
- `features/` : un dossier par domaine métier, chargé en **lazy loading** (le code n'est téléchargé qu'à la demande) via `loadChildren`.

Les dépendances vont dans un seul sens : `features` utilise `shared` et `core`, jamais une feature une autre feature.

### Niveau 3 : le monorepo avec Nx

Quand plusieurs applications ou équipes partagent du code, un **monorepo** (un seul dépôt pour plusieurs projets) devient utile. Nx est un outil tiers, présenté sur son site comme une plateforme de monorepo ; il est hors du périmètre de cette formation.

**Exemple**

```text
src/app/
├── core/
│   └── layout/
│       ├── header/header.ts
│       └── footer/footer.ts
├── shared/
│   └── button/button.ts
├── features/
│   └── products/
│       ├── products.routes.ts
│       ├── product-list/
│       │   ├── product-list.ts
│       │   ├── product-list.html
│       │   ├── product-list.css
│       │   └── product-list.spec.ts
│       └── product-detail/product-detail.ts
├── app.config.ts
├── app.routes.ts
└── app.ts
```

```ts
// src/app/app.routes.ts (voir le chapitre 10)
import { Routes } from '@angular/router';

export const routes: Routes = [
  {
    path: 'products',
    loadChildren: () => import('./features/products/products.routes'),
  },
];
```

Le fichier `products.routes.ts` doit alors exporter ses routes par défaut (`export default`).

**À retenir**

- Officiel : organiser par fonctionnalité, une notion par fichier, tests à côté du code.
- Convention d'entreprise, non officielle : `core/`, `shared/`, `features/`.
- Chaque feature se charge en lazy loading ; aucune feature ne dépend d'une autre.
- Nx (outil tiers) répond aux besoins des monorepos.

**Piège fréquent** — Créer des dossiers par type (`components/`, `services/`) : ils grossissent sans cesse et éloignent les fichiers qui évoluent ensemble.

📖 Documentation officielle : [Style Guide](https://angular.dev/style-guide) · [Lazy loading](https://angular.dev/guide/routing/loading-strategies) · [Nx](https://nx.dev)

## Récapitulatif

| Notion | En bref |
|---|---|
| Chemin de démarrage | `index.html`, `main.ts`, `app.config.ts`, composant `App`, son template. |
| `bootstrapApplication` | Démarre l'application avec un composant standalone et sa configuration. |
| `@Component` | Configure le composant : `selector`, `template`, `styleUrl`, `imports`. |
| Nommage | `user-profile.ts`, `.html`, `.css` ; classe `UserProfile` ; sélecteur `app-user-profile`. |
| `{{ }}` et `(click)` | Affichent une valeur et réagissent à un événement. |
| `@if` et `@for` | Contrôlent l'affichage ; `@for` exige `track`. |
| Composition | Importer la classe, l'ajouter à `imports`, écrire le sélecteur. |
| Encapsulation | Les styles d'un composant restent dans son template (`Emulated`) ; `:host` cible sa balise. |
| Style Guide | Organiser par fonctionnalité, une notion par fichier, tests à côté du code. |
| `core/`, `shared/`, `features/` | Convention d'entreprise non officielle, avec dépendances à sens unique. |

## Pour aller plus loin

- [Anatomie d'un composant](https://angular.dev/guide/components) : structure complète d'un composant et références.
- [Templates](https://angular.dev/guide/templates) : vue d'ensemble de la syntaxe de template.
- [Control flow](https://angular.dev/guide/templates/control-flow) : `@if`, `@for`, `@switch` en détail.
- [Style Guide](https://angular.dev/style-guide) : conventions de nommage et de structure.
- [Styles de composant](https://angular.dev/guide/components/styling) : encapsulation, `:host` et `::ng-deep`.
