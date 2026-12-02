# 4. Templates avancés

> **Objectifs** : à la fin de ce chapitre, vous savez lier des valeurs aux propriétés, attributs, classes et styles, écrire des `@switch` et `@for` précis, déclarer des variables locales avec `@let`, utiliser et créer des pipes, manipuler des fragments de template et différer le chargement de contenu avec `@defer`.
>
> **Prérequis** : chapitres 2 et 3.

## Sommaire

- [4.1 Les bindings : propriété, attribut, classe et style](#41-les-bindings--propriété-attribut-classe-et-style)
- [4.2 `@switch` et `@for` en détail](#42-switch-et-for-en-détail)
- [4.3 Variables de template avec `@let`](#43-variables-de-template-avec-let)
- [4.4 Les pipes](#44-les-pipes)
- [4.5 `ng-template` et `ng-container`](#45-ng-template-et-ng-container)
- [4.6 Chargement différé avec `@defer`](#46-chargement-différé-avec-defer)

## 4.1 Les bindings : propriété, attribut, classe et style

**Définition** — Un binding relie une expression de la classe du composant à une partie du template. Les crochets `[ ]` envoient une valeur vers le DOM ou vers un composant. L'interpolation `{{ }}` et l'event binding `( )` ont été vus au chapitre 2.

Le **property binding** `[propriété]="expression"` écrit dans une propriété du DOM. Il écrit aussi dans un input d'un composant ou d'une directive (voir le chapitre 5). Angular remet la propriété à jour chaque fois que l'expression change.

Le **binding d'attribut** `[attr.nom]` sert aux attributs HTML sans propriété DOM correspondante, comme les attributs SVG. Si la valeur est `null` ou `undefined`, l'attribut est retiré. Pour les attributs ARIA, Angular accepte aussi un binding direct : `[aria-label]="expression"`.

Le **binding de classe** ajoute ou retire une classe CSS. `[class.active]="condition"` bascule une seule classe. `[class]` accepte une chaîne, un tableau de chaînes ou un objet dont les clés sont des noms de classes.

Le **binding de style** fonctionne de la même façon. `[style.width.px]="valeur"` cible une propriété et son unité. `[style]` accepte une chaîne ou un objet.

**Exemple**

```ts
// src/app/status-badge/status-badge.ts
import { Component, signal } from '@angular/core';

@Component({
  selector: 'app-status-badge',
  template: `
    <button [disabled]="!isActive()" [aria-label]="'Statut ' + label()">
      {{ label() }}
    </button>
    <p [class.active]="isActive()" [class]="extraClasses()">Statut</p>
    <div [style.width.px]="barWidth()" [style]="{ 'font-weight': 'bold' }">Barre</div>
  `,
})
export class StatusBadge {
  protected readonly isActive = signal(true);
  protected readonly label = signal('En ligne');
  protected readonly extraClasses = signal(['elevated', 'rounded']);
  protected readonly barWidth = signal(120);
}
```

Les classes statiques, `[class]` et `[class.x]` se combinent dans le rendu final. Angular ne garantit pas l'ordre des classes sur l'élément.

**À retenir**

- `[propriété]` cible une propriété DOM ou un input ; `[attr.nom]` cible un attribut HTML sans propriété.
- `[aria-label]` se lie directement ; `[attr.aria-label]` reste valide.
- `[class.x]` bascule une classe ; `[class]` accepte chaîne, tableau ou objet.
- `[style.largeur.unité]` fixe une propriété avec son unité ; `[style]` accepte chaîne ou objet.

**Piège fréquent** — Pour `[class]` et `[style]` avec un objet ou un tableau, Angular compare les références. Modifier l'objet existant ne déclenche aucune mise à jour : créez un nouvel objet.

📖 Documentation officielle : [Binding dynamic properties and attributes](https://angular.dev/guide/templates/binding)

## 4.2 `@switch` et `@for` en détail

**Définition** — `@switch` affiche un bloc parmi plusieurs selon la valeur d'une expression. `@for` répète un bloc pour chaque élément d'une collection.

`@switch` compare la valeur à chaque `@case` avec `===`. Il n'y a pas de passage au cas suivant (pas de « fallthrough ») : aucun `break` n'est nécessaire.

Plusieurs `@case` consécutifs partagent le même bloc. Sans `@default`, rien ne s'affiche si aucun cas ne correspond.

`@for` expose des variables implicites, toujours disponibles : `$index` (position), `$first`, `$last`, `$even`, `$odd` (booléens) et `$count` (nombre total d'éléments). Vous pouvez les renommer avec `let`, par exemple `let i = $index`. Le bloc `@empty` s'affiche quand la collection est vide.

L'expression `track` aide Angular à réutiliser les éléments du DOM. Choisissez un identifiant unique et stable (`item.id`).

Réservez `$index` aux collections statiques. Suivre l'élément lui-même (`track item`) est à éviter autant que possible.

**Exemple**

```ts
// src/app/task-board/task-board.ts
import { Component, signal } from '@angular/core';

@Component({
  selector: 'app-task-board',
  template: `
    @for (task of tasks(); track task.id; let i = $index, last = $last) {
      <div>
        {{ i + 1 }}. {{ task.title }}
        @switch (task.status) {
          @case ('done') { (terminée) }
          @case ('todo') @case ('doing') { (en cours ou à faire) }
          @default { (statut inconnu) }
        }
        @if (!last) { <hr /> }
      </div>
    } @empty {
      <p>Aucune tâche.</p>
    }
  `,
})
export class TaskBoard {
  protected readonly tasks = signal([
    { id: 1, title: 'Installer Node.js', status: 'done' },
    { id: 2, title: 'Créer le projet', status: 'doing' },
    { id: 3, title: 'Écrire un composant', status: 'todo' },
  ]);
}
```

**À retenir**

- `@switch` n'a pas de fallthrough ; `@default` couvre les autres cas.
- `$index`, `$first`, `$last`, `$even`, `$odd` et `$count` sont disponibles dans `@for`.
- `@empty` gère la collection vide.
- Pour `track`, préférez un identifiant unique ; `$index` seulement pour une liste figée.

**Piège fréquent** — `@for` ne gère ni `break` ni `continue`. Filtrez la collection avant la boucle, par exemple avec un `computed()`.

📖 Documentation officielle : [Control flow](https://angular.dev/guide/templates/control-flow)

## 4.3 Variables de template avec `@let`

**Définition** — `@let` déclare une variable locale dans un template à partir d'une expression. Angular la maintient à jour automatiquement quand ses dépendances changent.

Une déclaration commence par `@let`, suivie d'un nom, du signe `=`, d'une expression et d'un point-virgule. Chaque `@let` déclare une seule variable. La variable est en lecture seule : on ne peut pas la réaffecter après sa déclaration.

Sa portée est la vue courante et ses vues enfants. Un bloc de control flow comme `@if` crée une vue enfant. Une variable déclarée à l'intérieur n'est pas visible à l'extérieur.

`@let` évite de répéter une expression coûteuse ou longue. Il est aussi utile avec le pipe `async` (voir la section 4.4), qui lit la valeur d'un Observable : voir les chapitres 8 et 12.

Ne confondez pas `@let` avec une **variable de référence** `#nom`. Celle-ci pointe vers un élément DOM, une instance de composant ou un `TemplateRef` placé sur un `<ng-template>`.

**Exemple**

```ts
// src/app/order-total/order-total.ts
import { Component, signal } from '@angular/core';

@Component({
  selector: 'app-order-total',
  template: `
    @let subtotal = price() * quantity();
    @let total = subtotal * 1.21;
    <p>Sous-total : {{ subtotal }}</p>
    <p>Total TTC : {{ total }}</p>
    <input #qty type="number" [value]="quantity()" (input)="quantity.set(+qty.value)" />
  `,
})
export class OrderTotal {
  protected readonly price = signal(20);
  protected readonly quantity = signal(3);
}
```

**À retenir**

- `@let nom = expression;` crée une variable en lecture seule.
- Un seul `@let` par déclaration ; pas de réaffectation.
- La portée est la vue courante et ses descendants, pas l'extérieur d'un bloc.
- `#nom` est une variable de référence, différente de `@let`.

**Piège fréquent** — Écrire `(click)="value = value + 1"` sur une variable `@let` est invalide. Pour modifier un état, utilisez un signal de la classe.

📖 Documentation officielle : [Variables in templates](https://angular.dev/guide/templates/variables)

## 4.4 Les pipes

**Définition** — Un pipe transforme une valeur directement dans le template, avec l'opérateur `|`. La donnée d'origine n'est pas modifiée.

Angular fournit des pipes natifs dans `@angular/common` : `DatePipe`, `CurrencyPipe`, `DecimalPipe`, `PercentPipe`, `UpperCasePipe`, `LowerCasePipe`, `TitleCasePipe`, `JsonPipe`, `SlicePipe`, `KeyValuePipe`, `AsyncPipe`, `I18nPluralPipe` et `I18nSelectPipe`. Pour les utiliser, importez la classe dans le tableau `imports` du composant. `AsyncPipe` lit une Promise ou un Observable (voir les chapitres 8 et 12).

Un paramètre se place après deux-points : `{{ date | date: 'hh:mm' }}`. Plusieurs paramètres sont séparés par des deux-points.

Les pipes se chaînent de gauche à droite : `{{ date | date | uppercase }}`. En cas de doute sur la priorité des opérateurs, ajoutez des parenthèses.

Les pipes `date` et `currency` formatent selon la locale de l'application (`LOCALE_ID`), `en-US` par défaut. Ce n'est donc pas la langue du navigateur. Pour un affichage en français, il faut configurer la locale : voir [Refer to locales by ID](https://angular.dev/guide/i18n/locale-id).

### Pipe personnalisé

Un pipe personnalisé est une classe décorée par `@Pipe` qui implémente `PipeTransform`. Son nom est en camelCase et sa classe se termine par `Pipe`.

**Exemple**

```ts
// src/app/shared/kebab-case-pipe.ts
import { Pipe, PipeTransform } from '@angular/core';

@Pipe({ name: 'kebabCase' })
export class KebabCasePipe implements PipeTransform {
  transform(value: string): string {
    return value.toLowerCase().replace(/ /g, '-');
  }
}
```

```ts
// src/app/article/article.ts
import { Component, signal } from '@angular/core';
import { DatePipe, UpperCasePipe } from '@angular/common';
import { KebabCasePipe } from '../shared/kebab-case-pipe';

@Component({
  selector: 'app-article',
  imports: [DatePipe, UpperCasePipe, KebabCasePipe],
  template: `
    <p>{{ publishedOn() | date: 'dd/MM/yyyy' }}</p>
    <p>{{ title() | uppercase }}</p>
    <p>{{ title() | kebabCase }}</p>
  `,
})
export class Article {
  protected readonly publishedOn = signal(new Date());
  protected readonly title = signal('Mon premier article');
}
```

**À retenir**

- Un pipe s'importe dans `imports` du composant qui l'utilise.
- Les paramètres suivent `:` ; le chaînage s'évalue de gauche à droite.
- Un pipe est pur par défaut : il ne se recalcule que si la référence de l'entrée change.
- `pure: false` rend un pipe impur ; cela peut dégrader nettement les performances.

**Piège fréquent** — Un pipe pur ne détecte pas l'ajout d'un élément dans un tableau modifié sur place. Créez un nouveau tableau, ou placez la logique dans un `computed()`.

📖 Documentation officielle : [Pipes](https://angular.dev/guide/templates/pipes) · [DatePipe](https://angular.dev/api/common/DatePipe)

## 4.5 `ng-template` et `ng-container`

**Définition** — `<ng-template>` déclare un fragment de template qu'Angular n'affiche pas à l'endroit où il est écrit. `<ng-container>` regroupe du contenu ou marque un emplacement sans ajouter d'élément au DOM.

Un fragment `<ng-template #nom>` se référence avec la variable `#nom`. On peut aussi le récupérer par une requête `viewChild` (voir le chapitre 5). Il s'affiche ensuite avec la directive `NgTemplateOutlet`, importée de `@angular/common`.

Le fragment peut recevoir des paramètres. `let-valeur="clé"` lit la propriété `clé` d'un objet de contexte, fourni par `[ngTemplateOutletContext]`. Les expressions du fragment sont évaluées dans le composant où il est déclaré, et non là où il s'affiche.

`<ng-container>` disparaît du DOM final. Les bindings de classe et de style, les événements DOM et les attributs statiques y sont ignorés. Il sert donc surtout de point d'ancrage pour `NgTemplateOutlet`, ou pour grouper des éléments.

**Exemple**

```ts
// src/app/user-card/user-card.ts
import { Component, signal } from '@angular/core';
import { NgTemplateOutlet } from '@angular/common';

@Component({
  selector: 'app-user-card',
  imports: [NgTemplateOutlet],
  template: `
    <ng-template #badge let-label="text">
      <strong>{{ label }}</strong>
    </ng-template>

    <ng-container
      [ngTemplateOutlet]="badge"
      [ngTemplateOutletContext]="{ text: name() }"
    />
    <ng-container [ngTemplateOutlet]="badge" [ngTemplateOutletContext]="{ text: 'Invité' }" />
  `,
})
export class UserCard {
  protected readonly name = signal('Alice');
}
```

**À retenir**

- `<ng-template>` déclare un fragment qui n'est pas rendu seul.
- `NgTemplateOutlet` (de `@angular/common`) affiche un fragment, avec un contexte optionnel.
- `<ng-container>` n'ajoute aucun élément au DOM.
- Un fragment s'évalue dans le composant qui le déclare.

**Piège fréquent** — Mettre `[class]`, `[style]` ou un écouteur d'événement sur `<ng-container>` n'a aucun effet. Utilisez un vrai élément à la place.

📖 Documentation officielle : [Reusable template fragments with ng-template](https://angular.dev/guide/templates/ng-template) · [Grouping elements with ng-container](https://angular.dev/guide/templates/ng-container)

## 4.6 Chargement différé avec `@defer`

**Définition** — Un bloc `@defer` charge du code (composants, directives, pipes) seulement quand une condition est remplie. Ce code n'est plus dans le bundle initial, c'est-à-dire le fichier JavaScript téléchargé au démarrage. Le premier rendu est donc plus léger.

Les dépendances différées doivent être standalone. Elles ne doivent pas être utilisées ailleurs dans le même fichier, ni dans une requête `viewChild`. Sinon, elles restent chargées immédiatement.

Trois blocs complémentaires décrivent les états. `@placeholder` s'affiche avant le déclenchement, avec `minimum` pour éviter un clignotement.

`@loading` s'affiche pendant le chargement, avec `after` et `minimum`. `@error` s'affiche en cas d'échec.

Le déclencheur s'écrit avec `on` : `idle` (par défaut), `viewport`, `interaction`, `hover`, `immediate` et `timer(500ms)`. Le déclencheur `when condition` s'active une fois, quand la condition devient vraie. Plusieurs déclencheurs séparés par `;` agissent comme un OU.

Le mot-clé `prefetch` télécharge le code avant son affichage, avec les mêmes déclencheurs.

**Exemple**

```html
<!-- src/app/dashboard/dashboard.html -->
<!-- HeavyChart figure dans les imports de Dashboard -->
@defer (on viewport; prefetch on idle) {
  <app-heavy-chart />
} @placeholder (minimum 500ms) {
  <p>Le graphique va apparaître.</p>
} @loading (after 100ms; minimum 1s) {
  <p>Chargement du graphique...</p>
} @error {
  <p>Impossible de charger le graphique.</p>
}
```

Côté serveur, seul le `@placeholder` est rendu, sauf si le bloc déclare un déclencheur `hydrate`. L'hydratation incrémentale est détaillée au [chapitre 13](13-ssr-hydratation.md).

**À retenir**

- `@defer` retire du code du bundle initial.
- `@placeholder`, `@loading` et `@error` décrivent les trois états.
- `on` choisit le déclencheur ; `when` attend une condition ; `prefetch` anticipe le téléchargement.
- Ne différez pas le contenu visible dès l'ouverture de la page : cela peut décaler la mise en page.

**Piège fréquent** — Importer un composant via un fichier `index.ts` (barrel) peut le garder dans le bundle principal. Importez-le depuis son propre fichier.

📖 Documentation officielle : [Deferred loading with @defer](https://angular.dev/guide/templates/defer)

## Récapitulatif

| Notion | En bref |
|---|---|
| `[propriété]` | Écrit dans une propriété DOM ou un input. |
| `[attr.nom]` | Écrit un attribut HTML ; `null` le retire. |
| `[class]` / `[style]` | Acceptent chaîne, tableau ou objet (classes) ; chaîne ou objet (styles). |
| `@switch` | Choisit un bloc, sans fallthrough ; `@default` pour le reste. |
| `@for` | Répète un bloc ; `track` obligatoire ; variables `$index`, `$count`... ; `@empty`. |
| `@let` | Variable locale en lecture seule, portée limitée à la vue. |
| Pipe | Transforme une valeur dans le template ; pur par défaut ; locale `LOCALE_ID`. |
| `ng-template` | Fragment non rendu, affiché via `NgTemplateOutlet`. |
| `ng-container` | Regroupe ou ancre sans élément DOM. |
| `@defer` | Charge du code à la demande, avec déclencheurs et états. |

## Pour aller plus loin

- [Templates](https://angular.dev/guide/templates) : vue d'ensemble de la syntaxe des templates.
- [Control flow](https://angular.dev/guide/templates/control-flow) : `@if`, `@for` et `@switch`, avec les détails de `track` et du contrôle exhaustif.
- [Pipes](https://angular.dev/guide/templates/pipes) : pipes natifs, personnalisés, purs et impurs.
- [Deferred loading with @defer](https://angular.dev/guide/templates/defer) : déclencheurs, prefetch, tests et rendu côté serveur.
