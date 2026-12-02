# 5. Communication entre composants

> **Objectifs** : à la fin de ce chapitre, vous savez faire circuler des données entre un composant parent et ses enfants (inputs, outputs, `model()`), projeter du contenu, lier l'élément hôte, interroger les enfants et réagir au cycle de vie d'un composant.
>
> **Prérequis** : chapitres 2 à 4.

## Sommaire

- [5.1 `input()` et `input.required()`](#51-input-et-inputrequired)
- [5.2 `output()`](#52-output)
- [5.3 Two-way binding et `model()`](#53-two-way-binding-et-model)
- [5.4 Projection de contenu](#54-projection-de-contenu)
- [5.5 Host elements](#55-host-elements)
- [5.6 Requêtes sur les enfants](#56-requêtes-sur-les-enfants)
- [5.7 Cycle de vie](#57-cycle-de-vie)

## 5.1 `input()` et `input.required()`

**Définition** — Un input est une valeur qu'un composant reçoit de son parent par un property binding. La fonction `input()` le déclare sous forme de signal en lecture seule.

`input(0)` crée un input avec une valeur par défaut ; TypeScript en déduit le type. Sans valeur par défaut, `input<string>()` vaut `undefined` tant que le parent ne fournit rien.

Pour lire l'input, appelez le signal : `this.value()`. Il s'utilise donc dans un `computed()`.

Un attribut statique (`max="10"`) fournit aussi un input, toujours sous forme de chaîne. L'option `transform` sert à la convertir.

`input.required<number>()` rend l'input obligatoire : si le parent ne le fournit pas, la compilation échoue. Le type n'inclut pas `undefined`.

L'option `alias` change le nom utilisé dans le template, sans changer le nom dans le code. Elle évite aussi les collisions avec les propriétés natives du DOM, comme `title`. Angular fournit `booleanAttribute` (un attribut sans valeur devient `true`, la chaîne `"false"` devient `false`) et `numberAttribute` (retourne `NaN` si la conversion échoue).

**Exemple**

```ts
// src/app/rating/rating.ts
import { Component, booleanAttribute, computed, input, numberAttribute } from '@angular/core';

@Component({
  selector: 'app-rating',
  template: `<p [class.disabled]="disabled()">{{ label() }}</p>`,
})
export class Rating {
  readonly value = input.required<number>();
  readonly max = input(5, { transform: numberAttribute });
  readonly disabled = input(false, { transform: booleanAttribute });
  readonly caption = input('Note', { alias: 'heading' });

  protected readonly label = computed(() => `${this.caption()} : ${this.value()} / ${this.max()}`);
}
```

```html
<!-- src/app/review-list/review-list.html -->
<app-rating [value]="4" max="10" disabled heading="Qualité" />
```

**À retenir**

- `input()` crée un input optionnel ; `input.required()` en crée un obligatoire.
- Un input est un signal en lecture seule : on le lit en l'appelant.
- `alias` renomme l'input dans le template ; `transform` convertit la valeur reçue.
- `booleanAttribute` et `numberAttribute` couvrent les cas courants.

**Piège fréquent** — Un input ne peut pas être modifié par le composant qui le reçoit. Pour une valeur modifiable des deux côtés, utilisez `model()` (section 5.3).

📖 Documentation officielle : [Accepting data with input properties](https://angular.dev/guide/components/inputs)

## 5.2 `output()`

**Définition** — Un output est un événement personnalisé qu'un composant émet vers son parent. La fonction `output()` le déclare ; la méthode `emit()` le déclenche.

`output<void>()` émet un événement sans donnée. `output<T>()` émet une valeur de type `T` : `output<number>()` émet un nombre, `output<Product>()` un objet. Le parent s'abonne avec un event binding, et lit la valeur émise avec `$event`.

Nommez les outputs en camelCase, sans préfixe `on`, et évitez les noms d'événements natifs du DOM. Un événement personnalisé ne remonte pas dans l'arbre DOM (pas de « bubbling »). Les alias sont possibles, mais la documentation conseille de les éviter pour un composant.

Angular supprime les abonnements à un output quand le composant est détruit.

**Exemple**

```ts
// src/app/quantity-picker/quantity-picker.ts
import { Component, output, signal } from '@angular/core';

@Component({
  selector: 'app-quantity-picker',
  template: `
    <button (click)="change(-1)">-</button>
    <span>{{ quantity() }}</span>
    <button (click)="change(1)">+</button>
  `,
})
export class QuantityPicker {
  protected readonly quantity = signal(1);
  readonly quantityChanged = output<number>();

  protected change(delta: number): void {
    this.quantity.update((q) => q + delta);
    this.quantityChanged.emit(this.quantity());
  }
}
```

```html
<!-- src/app/cart/cart.html -->
<!-- total est un signal déclaré dans la classe du composant parent -->
<app-quantity-picker (quantityChanged)="total.set($event)" />
```

**À retenir**

- `output<T>()` déclare un événement ; `emit(valeur)` l'envoie.
- Le parent lit la valeur avec `$event`.
- Les outputs ne remontent pas dans le DOM.
- Utilisez des noms en camelCase, sans préfixe `on`.

**Piège fréquent** — Donner à un output le nom d'un événement DOM natif (`click`, `input`) crée des collisions avec les écouteurs du navigateur.

📖 Documentation officielle : [Custom events with outputs](https://angular.dev/guide/components/outputs)

## 5.3 Two-way binding et `model()`

**Définition** — Le two-way binding synchronise une valeur dans les deux sens entre un parent et un enfant. Sa syntaxe `[( )]` combine un property binding `[ ]` et un event binding `( )` ; on l'appelle « banana in a box ».

La fonction `model()` déclare, dans l'enfant, une valeur que le composant peut lire et aussi modifier avec `set()` ou `update()`. Angular crée automatiquement un output `<nom>Change` associé.

Un `model()` se lit comme un signal et fonctionne dans `computed()` et `effect()` (voir le chapitre 9). Il ne prend pas de `transform`.

Côté parent, `[(count)]="initialCount"` lie le model à une propriété ou à un signal. Quand l'enfant modifie le model, la valeur du parent est mise à jour.

**Exemple**

```ts
// src/app/counter/counter.ts
import { Component, model } from '@angular/core';

@Component({
  selector: 'app-counter',
  template: `
    <button (click)="count.update((c) => c - 1)">-</button>
    <span>{{ count() }}</span>
    <button (click)="count.update((c) => c + 1)">+</button>
  `,
})
export class Counter {
  readonly count = model(0);
}
```

```ts
// src/app/counter-page/counter-page.ts
import { Component, signal } from '@angular/core';
import { Counter } from '../counter/counter';

@Component({
  selector: 'app-counter-page',
  imports: [Counter],
  template: `
    <app-counter [(count)]="initialCount" />
    <p>Valeur dans le parent : {{ initialCount() }}</p>
  `,
})
export class CounterPage {
  protected readonly initialCount = signal(18);
}
```

**À retenir**

- `[( )]` = property binding + event binding.
- `model()` déclare une valeur modifiable par l'enfant.
- Le parent peut lier un signal ou une propriété classique.
- Un `model()` ne supporte pas `transform`.

**Piège fréquent** — Écrire `[(count)]="initialCount()"` est invalide : le two-way binding vise le signal lui-même, pas le résultat de son appel.

📖 Documentation officielle : [Two-way binding](https://angular.dev/guide/templates/two-way-binding) · [Model inputs](https://angular.dev/guide/components/inputs)

## 5.4 Projection de contenu

**Définition** — La projection de contenu permet à un composant d'afficher le contenu que son parent place entre ses balises. L'élément `<ng-content>` marque l'emplacement où ce contenu apparaît.

Pour recevoir plusieurs contenus, utilisez plusieurs `<ng-content>` avec l'attribut `select`, qui prend un sélecteur CSS. Un `<ng-content>` sans `select` reçoit tout ce qui n'a pas été capturé ailleurs.

Un contenu par défaut peut être placé à l'intérieur de `<ng-content>` : il s'affiche seulement si aucun contenu ne correspond. L'attribut `ngProjectAs` permet de projeter un élément dans un emplacement dont le sélecteur ne correspond pas à sa balise ; sa valeur est statique.

`<ng-content>` n'est pas un vrai élément : n'y ajoutez ni directive ni style. Ne l'enveloppez pas dans `@if` ou `@for` : Angular crée les nœuds projetés même si l'emplacement est masqué.

**Exemple**

```ts
// src/app/card/card.ts
import { Component } from '@angular/core';

@Component({
  selector: 'app-card',
  template: `
    <div class="card">
      <ng-content select=".card-title">Titre par défaut</ng-content>
      <hr />
      <ng-content />
    </div>
  `,
})
export class Card {}
```

```html
<!-- src/app/welcome-page/welcome-page.html -->
<app-card>
  <h3 class="card-title">Bienvenue</h3>
  <p>Contenu principal de la carte.</p>
</app-card>
```

**À retenir**

- `<ng-content>` marque l'emplacement du contenu projeté.
- `select` filtre par sélecteur CSS ; sans `select`, l'emplacement reçoit le reste.
- Le contenu entre les balises `<ng-content>` est un contenu par défaut.
- `ngProjectAs` accepte uniquement une valeur statique.

**Piège fréquent** — Un sélecteur de classe ou d'attribut dans `select` doit être statique : `[class.active]="isActive()"` côté parent ne correspond pas.

📖 Documentation officielle : [Content projection with ng-content](https://angular.dev/guide/components/content-projection)

## 5.5 Host elements

**Définition** — L'élément hôte est l'élément du DOM qui correspond au sélecteur du composant, par exemple `<app-toggle>`. La propriété `host` du décorateur permet d'y lier des classes, attributs, styles et événements.

Dans l'objet `host`, une clé entre crochets est un binding (`'[class.active]': 'isActive()'`). Une clé entre parenthèses est un écouteur d'événement (`'(keydown)': 'onKey($event)'`). Une clé simple est un attribut statique (`'role': 'switch'`).

Les écouteurs acceptent les préfixes `document:`, `window:` et `body:`.

Les décorateurs `@HostBinding` et `@HostListener` font la même chose sur des membres de classe. La documentation précise qu'ils existent seulement pour la rétrocompatibilité et recommande toujours la propriété `host`.

**Exemple**

```ts
// src/app/toggle/toggle.ts
import { Component, signal } from '@angular/core';

@Component({
  selector: 'app-toggle',
  host: {
    role: 'switch',
    '[attr.aria-checked]': 'checked()',
    '[class.on]': 'checked()',
    '(click)': 'toggle()',
  },
  template: `{{ checked() ? 'Activé' : 'Désactivé' }}`,
})
export class Toggle {
  protected readonly checked = signal(false);

  protected toggle(): void {
    this.checked.update((value) => !value);
  }
}
```

**Avant (ancienne syntaxe)**

```ts
// À éviter : décorateurs conservés pour compatibilité
@HostBinding('class.on') get on() { return this.checked(); }
@HostListener('click') onClick() { this.toggle(); }
```

**À retenir**

- `host` lie classes, attributs, styles et événements à l'élément hôte.
- `[...]` pour un binding, `(...)` pour un événement, une clé simple pour un attribut statique.
- `@HostBinding` et `@HostListener` ne servent qu'à la compatibilité.
- Sur les classes et styles, un binding du template l'emporte sur le `host`.

**Piège fréquent** — Lier la même propriété à la fois dans le template parent et dans `host` : Angular ne réconcilie pas ces bindings, le résultat dépend de l'ordre de détection des changements.

📖 Documentation officielle : [Host elements](https://angular.dev/guide/components/host-elements)

## 5.6 Requêtes sur les enfants

**Définition** — Une requête permet à un composant de récupérer des éléments, composants ou directives de son template (requête de vue) ou du contenu projeté (requête de contenu).

Quatre fonctions existent : `viewChild` et `viewChildren` pour le template du composant, `contentChild` et `contentChildren` pour le contenu projeté. Les versions au singulier retournent un signal d'une valeur (ou `undefined`), les versions au pluriel un signal de tableau.

La variante `.required` (`viewChild.required(...)`) signale une erreur si rien ne correspond et retire `undefined` du type. L'option `read` change ce qui est retourné, par exemple `ElementRef` ou `TemplateRef`.

Par défaut, `contentChildren` ne cherche que parmi les enfants directs ; `descendants: true` étend la recherche. Les requêtes ne traversent jamais la frontière d'un autre composant.

`ElementRef` enveloppe un élément du DOM ; sa propriété `nativeElement` donne l'élément lui-même. `inject()` et `afterNextRender` sont présentés en 5.7.

**Exemple**

```ts
// src/app/search-box/search-box.ts
import { Component, ElementRef, afterNextRender, viewChild } from '@angular/core';

@Component({
  selector: 'app-search-box',
  template: `<input #field type="search" placeholder="Rechercher" />`,
})
export class SearchBox {
  private readonly field = viewChild.required<ElementRef<HTMLInputElement>>('field');

  constructor() {
    afterNextRender(() => this.field().nativeElement.focus());
  }
}
```

**À retenir**

- `viewChild(ren)` interroge le template ; `contentChild(ren)` le contenu projeté.
- Le résultat est un signal : appelez-le pour lire la valeur.
- `.required` impose un résultat ; `read` choisit le type retourné.
- Une cible masquée par `@if` donne `undefined`.

**Piège fréquent** — Lire une requête trop tôt, par exemple dans le constructeur, donne `undefined`, ou l'erreur NG0951 pour une requête `.required`. Attendez le rendu avec `afterNextRender` (section 5.7), ou lisez la requête dans un `computed()`.

📖 Documentation officielle : [Referencing component children with queries](https://angular.dev/guide/components/queries)

## 5.7 Cycle de vie

**Définition** — Le cycle de vie est la suite d'étapes que traverse un composant, de sa création à sa destruction. Angular appelle des méthodes spéciales (« hooks ») à chaque étape.

Ordre à l'initialisation : `constructor`, `ngOnChanges`, `ngOnInit`, `ngDoCheck`, `ngAfterContentInit`, `ngAfterContentChecked`, `ngAfterViewInit`, `ngAfterViewChecked`, puis les fonctions de rendu `afterNextRender` et `afterEveryRender`.

`ngOnChanges` s'exécute quand un input change et reçoit un objet `SimpleChanges`. `ngOnInit` s'exécute une seule fois, quand les inputs ont leur valeur initiale. `ngOnDestroy` s'exécute juste avant la destruction.

Les hooks `ngDoCheck`, `ngAfterContentChecked` et `ngAfterViewChecked` s'exécutent très souvent : évitez-les.

`DestroyRef` offre une alternative à `ngOnDestroy` : `inject(DestroyRef).onDestroy(...)`. `inject()` demande à Angular un objet qu'il sait fournir, ici `DestroyRef` (voir le chapitre 7).

`afterNextRender` et `afterEveryRender` s'appellent dans un contexte d'injection (injection context) : le constructeur ou l'initialisation d'une propriété de la classe. Elles ne s'exécutent pas côté serveur. Elles acceptent des phases (`earlyRead`, `write`, `mixedReadWrite`, `read`).

**Exemple**

```ts
// src/app/clock/clock.ts
import { Component, DestroyRef, OnInit, inject, signal } from '@angular/core';

@Component({
  selector: 'app-clock',
  template: `<p>{{ now().toLocaleTimeString() }}</p>`,
})
export class Clock implements OnInit {
  private readonly destroyRef = inject(DestroyRef);
  protected readonly now = signal(new Date());

  ngOnInit(): void {
    const timer = setInterval(() => this.now.set(new Date()), 1000);
    this.destroyRef.onDestroy(() => clearInterval(timer));
  }
}
```

**À retenir**

- Le constructeur construit ; `ngOnInit` s'exécute une fois, après les premiers inputs.
- `DestroyRef.onDestroy()` est une alternative à `ngOnDestroy` pour le nettoyage.
- `afterNextRender` et `afterEveryRender` servent au DOM et ne s'exécutent pas sur le serveur.
- Évitez `ngDoCheck` et les hooks `*Checked` : ils s'exécutent très souvent.

**Piège fréquent** — Modifier un état non signal dans `ngAfterViewInit` ou un autre hook `ngAfter…` peut provoquer l'erreur `ExpressionChangedAfterItHasBeenCheckedError`. Utilisez un signal.

📖 Documentation officielle : [Component lifecycle](https://angular.dev/guide/components/lifecycle)

## Récapitulatif

| Notion | En bref |
|---|---|
| `input()` | Input signal en lecture seule, avec `alias` et `transform`. |
| `input.required()` | Input obligatoire, erreur de compilation s'il manque. |
| `output()` | Événement personnalisé ; `emit()` l'envoie, `$event` le reçoit. |
| `model()` | Valeur modifiable par l'enfant, liée avec `[( )]`. |
| `<ng-content>` | Emplacement du contenu projeté, avec `select`. |
| `host` | Bindings et écouteurs sur l'élément hôte. |
| `viewChild` / `contentChild` | Requêtes signal sur la vue ou le contenu projeté. |
| `DestroyRef` | Nettoyage à la destruction du composant. |
| `afterNextRender` | Code DOM exécuté après le rendu, jamais sur le serveur. |

## Pour aller plus loin

- [Inputs](https://angular.dev/guide/components/inputs) : inputs signal, model inputs et ancien décorateur `@Input`.
- [Outputs](https://angular.dev/guide/components/outputs) : abonnement programmatique et ancien décorateur `@Output`.
- [Content projection](https://angular.dev/guide/components/content-projection) : emplacements multiples, contenu par défaut, `ngProjectAs`.
- [Host elements](https://angular.dev/guide/components/host-elements) : règles de précédence entre bindings.
- [Component lifecycle](https://angular.dev/guide/components/lifecycle) : ordre complet des hooks et phases de rendu.
