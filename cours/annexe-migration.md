# Annexe — Migration pour développeurs expérimentés

> **Objectifs** : à la fin de cette annexe, vous savez traduire neuf pratiques de l'ancien Angular en v22 et citer la migration officielle quand elle existe.
>
> **Prérequis** : aucun ; cette annexe s'adresse aux développeurs qui connaissent une version antérieure d'Angular.

## Sommaire

- [A.1 De `@Input` et `@Output` à `input()`, `output()` et `model()`](#a1-de-input-et-output-à-input-output-et-model)
- [A.2 De `*ngIf`, `*ngFor` et `*ngSwitch` à `@if`, `@for` et `@switch`](#a2-de-ngif-ngfor-et-ngswitch-à-if-for-et-switch)
- [A.3 Des NgModules aux composants standalone](#a3-des-ngmodules-aux-composants-standalone)
- [A.4 De l'injection par constructeur à `inject()`](#a4-de-linjection-par-constructeur-à-inject)
- [A.5 De `providedIn: 'root'` à `@Service()`](#a5-de-providedin-root-à-service)
- [A.6 De `ChangeDetectionStrategy.Default` à `Eager`](#a6-de-changedetectionstrategydefault-à-eager)
- [A.7 De Zone.js au mode zoneless](#a7-de-zonejs-au-mode-zoneless)
- [A.8 Des Reactive Forms aux Signal Forms](#a8-des-reactive-forms-aux-signal-forms)
- [A.9 De Karma et Jasmine à Vitest](#a9-de-karma-et-jasmine-à-vitest)

## A.1 De `@Input` et `@Output` à `input()`, `output()` et `model()`

**Définition** — Les entrées et sorties d'un composant ne sont plus des propriétés décorées, mais des fonctions. `input()` crée un signal en lecture seule, `output()` un émetteur d'événements, et `model()` une entrée que le composant peut aussi modifier (two-way binding).

L'ancienne API reste entièrement prise en charge. La documentation recommande toutefois les fonctions pour les nouveaux projets.

Un `input()` est un signal : on le lit en l'appelant, `this.name()`. Il s'intègre donc à `computed()` et au template sans détection de changements supplémentaire.

Un `model()` remplace la paire `@Input() value` et `@Output() valueChange`. Angular crée automatiquement la sortie `valueChange`, ce qui permet d'écrire `[(value)]` dans le parent.

**Exemple**

**Avant (ancienne syntaxe)**

```ts
// src/app/rating/rating.ts
import { Component, EventEmitter, Input, Output } from '@angular/core';

@Component({
  selector: 'app-rating',
  template: `<button (click)="up()">{{ value }}</button>`,
})
export class Rating {
  @Input() value = 0;
  @Output() valueChange = new EventEmitter<number>();

  up(): void {
    this.valueChange.emit(this.value + 1);
  }
}
```

**Après (v22)**

```ts
// src/app/rating/rating.ts
import { Component, model } from '@angular/core';

@Component({
  selector: 'app-rating',
  template: `<button (click)="up()">{{ value() }}</button>`,
})
export class Rating {
  readonly value = model(0);

  protected up(): void {
    this.value.update((v) => v + 1);
  }
}
```

Pour une entrée seule et une sortie seule, utilisez `input<string>()`, `input.required<number>()` et `output<string>()`. Le chapitre 5 détaille ces trois fonctions (voir le [chapitre 5](05-communication-composants.md)).

**À retenir**

- Migration automatique des entrées : `npx ng generate @angular/core:signal-input-migration` (options `--path`, `--best-effort-mode`, `--insert-todos`).
- Migration automatique des sorties : `npx ng generate @angular/core:output-migration` (option `--path`).
- Les références à une entrée migrée deviennent des appels : `name` devient `name()`.
- Aucune migration automatique dédiée à `model()` n'apparaît dans la documentation consultée : la paire entrée et sortie se convertit à la main.

**Piège fréquent** — Oublier les parenthèses après la migration d'une entrée : dans le template ou dans le code TypeScript, `name` désigne désormais le signal, pas sa valeur.

📖 Documentation officielle : [Inputs](https://angular.dev/guide/components/inputs) · [Outputs](https://angular.dev/guide/components/outputs) · [Migration vers `input()`](https://angular.dev/reference/migrations/signal-inputs) · [Migration vers `output()`](https://angular.dev/reference/migrations/outputs)

## A.2 De `*ngIf`, `*ngFor` et `*ngSwitch` à `@if`, `@for` et `@switch`

**Définition** — Le control flow est une syntaxe intégrée au template : les blocs `@if`, `@for` et `@switch` remplacent les directives structurelles `*ngIf`, `*ngFor` et `*ngSwitch`.

Ces blocs ne demandent aucun import dans le composant. Le bloc `@for` impose une expression `track` qui dit à Angular comment relier chaque élément à son nœud du DOM. Il propose aussi un bloc `@empty` pour une collection vide.

Le bloc `@switch` compare avec `===` et n'a pas de fallthrough : pas besoin de `break`. La documentation indique par ailleurs que `@for` privilégie la réutilisation des vues.

**Exemple**

**Avant (ancienne syntaxe)**

```html
<!-- src/app/product-list/product-list.html -->
<ul *ngIf="products.length > 0; else empty">
  <li *ngFor="let product of products; trackBy: trackById">{{ product.name }}</li>
</ul>
<ng-template #empty><p>Aucun produit.</p></ng-template>
```

**Après (v22)**

```html
<!-- src/app/product-list/product-list.html -->
@if (products().length > 0) {
  <ul>
    @for (product of products(); track product.id) {
      <li>{{ product.name }}</li>
    }
  </ul>
} @else {
  <p>Aucun produit.</p>
}
```

On peut aussi écrire `@for … { … } @empty { … }` pour regrouper la liste et son cas vide. Voir le [chapitre 4](04-templates-avances.md) pour `@switch` et `@for` en détail.

**À retenir**

- Migration automatique : `npx ng generate @angular/core:control-flow` (options `--path` et `--format`).
- `track` est obligatoire dans `@for` ; préférez une propriété unique comme `id`.
- `*ngIf`, `*ngFor` et `*ngSwitch` sont dépréciés depuis la v20 ; leur retrait est prévu dans une future version majeure.
- Après migration, `NgIf`, `NgFor`, `NgSwitch` (ou `CommonModule`) peuvent quitter le tableau `imports` : les blocs n'en demandent aucun.

**Piège fréquent** — Reprendre `trackBy` : une fonction n'est plus nécessaire. Écrivez directement l'expression, par exemple `track product.id`.

📖 Documentation officielle : [Control flow](https://angular.dev/guide/templates/control-flow) · [Migration vers le control flow](https://angular.dev/reference/migrations/control-flow)

## A.3 Des NgModules aux composants standalone

**Définition** — Un composant standalone déclare lui-même ses dépendances dans `imports`. Il n'est plus rattaché à un `@NgModule` par `declarations`, et l'application démarre avec `bootstrapApplication`.

Un NgModule déclare des composants, des directives et des pipes, et fournit des providers à ceux qui l'importent. La documentation recommande les composants standalone pour tout nouveau code. Elle garde les NgModules pour comprendre le code existant.

Un composant resté dans un NgModule doit porter `standalone: false`. En v22, la valeur par défaut est standalone : on n'écrit plus rien.

**Exemple**

**Avant (ancienne syntaxe)**

```ts
// src/app/app.module.ts
import { NgModule } from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';
import { AppComponent } from './app.component';
import { ProductListComponent } from './product-list.component';

@NgModule({
  declarations: [AppComponent, ProductListComponent],
  imports: [BrowserModule],
  bootstrap: [AppComponent],
})
export class AppModule {}
```

**Après (v22)**

```ts
// src/main.ts
import { bootstrapApplication } from '@angular/platform-browser';
import { appConfig } from './app/app.config';
import { App } from './app/app';

bootstrapApplication(App, appConfig).catch((err) => console.error(err));
```

Le composant `ProductList` s'ajoute dans `imports` du composant qui l'utilise (voir le [chapitre 2](02-composants-architecture-templates.md) et le [chapitre 1](01-introduction.md), section 1.5).

**À retenir**

- Migration automatique : `npx ng generate @angular/core:standalone`, en trois passes à lancer dans cet ordre.
- Passe 1 : « Convert all components, directives and pipes to standalone ».
- Passe 2 : « Remove unnecessary NgModule classes ».
- Passe 3 : « Bootstrap the application using standalone APIs ».
- Vérifiez que le projet compile et fonctionne entre chaque passe.

**Piège fréquent** — Supprimer les modules avant d'avoir converti les déclarations : respectez l'ordre des trois passes.

📖 Documentation officielle : [NgModules](https://angular.dev/guide/ngmodules/overview) · [Migration vers standalone](https://angular.dev/reference/migrations/standalone)

## A.4 De l'injection par constructeur à `inject()`

**Définition** — La fonction `inject()` récupère une dépendance sans passer par les paramètres du constructeur. Elle s'appelle dans un contexte d'injection (injection context), le plus souvent l'initialiseur d'un champ.

La documentation liste les contextes d'injection valides :

- le constructeur et les initialiseurs de champs d'une classe créée par l'injection de dépendances ;
- une fonction `factory` ;
- une fonction exécutée dans un contexte d'injection, comme un guard.

Hors de ces contextes, l'appel lève l'erreur NG0203.

Chaque paramètre du constructeur devient un champ initialisé avec `inject()`. `@Inject(TOKEN)` devient `inject(TOKEN)`, et `@Optional()` devient l'option `{ optional: true }`.

**Exemple**

**Avant (ancienne syntaxe)**

```ts
// src/app/profile/profile.ts
import { Component, Inject, Optional } from '@angular/core';
import { UserApi } from './user-api';
import { API_URL } from './api-url';

@Component({ selector: 'app-profile', template: '' })
export class Profile {
  constructor(
    private userApi: UserApi,
    @Inject(API_URL) @Optional() readonly apiUrl: string,
  ) {}
}
```

**Après (v22)**

```ts
// src/app/profile/profile.ts
import { Component, inject } from '@angular/core';
import { UserApi } from './user-api';
import { API_URL } from './api-url';

@Component({ selector: 'app-profile', template: '' })
export class Profile {
  private readonly userApi = inject(UserApi);
  readonly apiUrl = inject(API_URL, { optional: true });
}
```

Voir le [chapitre 7](07-services-injection-dependances.md) pour les injecteurs et le contexte d'injection.

**À retenir**

- Migration automatique : `npx ng generate @angular/core:inject`.
- Options : `path`, `migrateAbstractClasses`, `backwardsCompatibleConstructors`, `nonNullableOptional`. Vérifiez leur syntaxe avec `--help`.
- `@Optional()` devient `{ optional: true }`.
- Cette migration prépare la suivante : `@Service()` refuse l'injection par constructeur.

**Piège fréquent** — Appeler `inject()` dans une méthode (un clic, un `setTimeout`) : le contexte d'injection n'existe plus, et Angular lève NG0203.

📖 Documentation officielle : [Contexte d'injection](https://angular.dev/guide/di/dependency-injection-context) · [Migration vers `inject()`](https://angular.dev/reference/migrations/inject-function)

## A.5 De `providedIn: 'root'` à `@Service()`

**Définition** — `@Service()`, importé de `@angular/core`, rend une classe injectable. La documentation le présente comme un raccourci moderne de `@Injectable({ providedIn: 'root' })` : le service est fourni à la racine, en singleton.

L'option `autoProvided: false` supprime la fourniture automatique. Il faut alors ajouter le service au tableau `providers` d'une route ou d'un composant.

`@Service()` a des limites. Il ne gère pas l'injection par constructeur, seulement `inject()`.

Il n'a ni `useClass`, ni `useValue`, ni `useExisting`, ni `useFactory` (il propose une option `factory`). Il n'a pas non plus de scope hors racine comme `providedIn: 'platform'`. Dans ces cas, gardez `@Injectable`.

**Exemple**

**Avant (ancienne syntaxe)**

```ts
// src/app/cart/cart-service.ts
import { Injectable } from '@angular/core';

@Injectable({ providedIn: 'root' })
export class CartService {}
```

**Après (v22)**

```ts
// src/app/cart/cart-service.ts
import { Service } from '@angular/core';

@Service()
export class CartService {}
```

Un `@Injectable()` sans option devient `@Service({ autoProvided: false })` : le comportement est conservé, vous devez toujours le fournir à la main (voir le [chapitre 7](07-services-injection-dependances.md)).

**À retenir**

- Migration automatique : `npx ng generate @angular/core:service` (option `--path`). La page la dit disponible depuis la v22.1.
- Sont ignorées : les classes (ou leur plus proche ancêtre) injectées par constructeur, les `@Injectable` avec une option autre que `providedIn`, et les `providedIn` différents de `'root'`.
- Si rien n'est migré, lancez d'abord la migration `inject()` (section A.4), puis relancez celle-ci.

**Piège fréquent** — Garder un constructeur avec paramètres dans un service migré : `@Service()` ne le prend pas en charge.

📖 Documentation officielle : [Créer et utiliser des services](https://angular.dev/guide/di/creating-and-using-services) · [Migration `Injectable` vers `Service`](https://angular.dev/reference/migrations/injectable-to-service)

## A.6 De `ChangeDetectionStrategy.Default` à `Eager`

**Définition** — Depuis la v22, la stratégie par défaut de détection de changements est `OnPush`. La valeur `ChangeDetectionStrategy.Default` est dépréciée : elle équivaut à `Eager` et sera supprimée.

Avec `Eager`, un composant est vérifié dès que le parcours de détection l'atteint. Avec `OnPush`, un sous-arbre n'est revérifié que dans quatre cas :

- de nouvelles entrées arrivent par binding ;
- un événement est géré dans le sous-arbre ;
- un composant est marqué pour vérification (`markForCheck`, `AsyncPipe`) ;
- un signal lu dans le template change.

Les signaux déclenchent bien la mise à jour d'un composant `OnPush`. L'état en signaux, vu aux chapitres 3 et 9, est donc le compagnon naturel de ce défaut.

**Exemple**

**Avant (ancienne syntaxe)**

```ts
// src/app/legacy-panel/legacy-panel.ts
import { ChangeDetectionStrategy, Component } from '@angular/core';

@Component({
  selector: 'app-legacy-panel',
  template: `<p>{{ title }}</p>`,
  changeDetection: ChangeDetectionStrategy.Default,
})
export class LegacyPanel {
  title = 'Panneau';
}
```

**Après (v22)**

```ts
// src/app/legacy-panel/legacy-panel.ts
import { ChangeDetectionStrategy, Component } from '@angular/core';

@Component({
  selector: 'app-legacy-panel',
  template: `<p>{{ title }}</p>`,
  // Conserve l'ancien comportement, le temps de migrer vers les signaux
  changeDetection: ChangeDetectionStrategy.Eager,
})
export class LegacyPanel {
  title = 'Panneau';
}
```

Pour adopter le défaut, supprimez simplement la ligne `changeDetection` et passez l'état en signaux. Le [chapitre 1](01-introduction.md), section 1.6, présente le contexte.

**À retenir**

- `OnPush` est le défaut depuis la v22 ; `Default` est déprécié et équivaut à `Eager`.
- `ng update` ajoute `ChangeDetectionStrategy.Eager` aux composants sans stratégie explicite et renomme `Default` en `Eager` : le comportement ne change pas. Les composants déjà en `OnPush` restent inchangés.
- Retirez ensuite `Eager` composant par composant, après avoir passé son état en signaux.

**Piège fréquent** — Retirer `Eager` d'un composant qui modifie encore des propriétés ordinaires : l'affichage ne se met plus à jour. Utilisez un signal avant de retirer `Eager`.

📖 Documentation officielle : [API ChangeDetectionStrategy](https://angular.dev/api/core/ChangeDetectionStrategy) · [Ignorer des sous-arbres](https://angular.dev/best-practices/skipping-subtrees)

## A.7 De Zone.js au mode zoneless

**Définition** — Zone.js est une bibliothèque qui interceptait les opérations asynchrones pour dire à Angular quand vérifier l'affichage. En mode zoneless, Angular se fie à des notifications explicites, comme la mise à jour d'un signal.

La documentation indique : « Zoneless is the default in Angular v21+ ». Aucune action n'est nécessaire sur un projet récent. Vérifiez seulement qu'aucun `provideZoneChangeDetection` ne remplace ce défaut.

Pour garder Zone.js, utilisez `provideZoneChangeDetection()`. Les notifications reconnues en zoneless sont les suivantes :

- `markForCheck()`, appelé par `AsyncPipe` ;
- `ComponentRef.setInput` ;
- la mise à jour d'un signal lu dans un template ;
- les callbacks d'événements du template ou de l'hôte ;
- l'attachement d'une vue marquée sale.

**Exemple**

**Avant (ancienne syntaxe)**

```json
{
  "polyfills": ["zone.js"]
}
```

**Après (v22)**

```json
{
  "polyfills": []
}
```

Ce réglage se trouve dans les cibles `build` et `test` de `angular.json`. Il faut aussi retirer `zone.js/testing` des tests, supprimer les `import 'zone.js'` d'un éventuel `polyfills.ts`, puis désinstaller le paquet.

```bash
npm uninstall zone.js
```

Dans `TestBed`, le mode zoneless est le défaut : attendez `await fixture.whenStable()` plutôt que d'appeler `fixture.detectChanges()`. Pour les concepts, voir le [chapitre 1](01-introduction.md), section 1.6.

**À retenir**

- Zoneless est le défaut depuis la v21 (page `guide/zoneless`).
- Retirez Zone.js des `polyfills` de `build` et `test`, puis `npm uninstall zone.js`.
- Remplacez `onStable`, `onMicrotaskEmpty` et `isStable` de `NgZone` par `afterNextRender` ou `afterEveryRender`.
- `NgZone.run` et `runOutsideAngular` restent compatibles.
- Le serveur MCP de la CLI expose l'outil `onpush_zoneless_migration`, qui propose un plan de migration (voir le chapitre 16).

**Piège fréquent** — Les formulaires réactifs : `setValue` ou `patchValue` ne notifient pas Angular en zoneless. Passez par des signaux, ou connectez les observables à `markForCheck()`.

📖 Documentation officielle : [Zoneless](https://angular.dev/guide/zoneless)

## A.8 Des Reactive Forms aux Signal Forms

**Définition** — Les Signal Forms décrivent un formulaire à partir d'un signal qui contient le modèle. La fonction `form()` en dérive des champs, et les règles de validation se déclarent dans un schéma. Les Reactive Forms reposent sur des objets `FormControl` et `FormGroup` et sur des Observables.

La page de comparaison de la documentation donne le statut « Stable (v22+) » pour les Signal Forms. Les Reactive Forms restent stables aussi. La documentation les juge adaptés à une application existante, et réserve les Signal Forms surtout aux nouvelles applications construites avec des signaux.

Les fonctions s'importent de `@angular/forms/signals`, et la directive `FormField` se met dans `imports`.

**Exemple**

**Avant (ancienne syntaxe)**

```ts
// src/app/login/login.ts
import { Component } from '@angular/core';
import { FormControl, FormGroup, ReactiveFormsModule, Validators } from '@angular/forms';

@Component({
  selector: 'app-login',
  imports: [ReactiveFormsModule],
  template: `
    <form [formGroup]="loginForm">
      <input type="email" formControlName="email" />
    </form>
  `,
})
export class Login {
  protected readonly loginForm = new FormGroup({
    email: new FormControl('', [Validators.required, Validators.email]),
  });
}
```

**Après (v22)**

```ts
// src/app/login/login.ts
import { Component, signal } from '@angular/core';
import { email, form, FormField, required } from '@angular/forms/signals';

@Component({
  selector: 'app-login',
  imports: [FormField],
  template: `<input type="email" [formField]="loginForm.email" />`,
})
export class Login {
  private readonly loginModel = signal({ email: '' });

  protected readonly loginForm = form(this.loginModel, (schemaPath) => {
    required(schemaPath.email, { message: 'Email requis' });
    email(schemaPath.email, { message: 'Email invalide' });
  });
}
```

Le [chapitre 11](11-formulaires.md) détaille les Signal Forms et les Reactive Forms.

**À retenir**

- Pas de commande de migration automatique dans les pages lues.
- Migration progressive « descendante » : `compatForm()` conserve des `FormControl` existants dans un modèle en signal (import depuis `@angular/forms/signals/compat`).
- Migration « ascendante » : `SignalFormControl` convertit les feuilles d'un `FormGroup` en gardant la structure parente (même import).
- `enable()`, `disable()`, `addValidators()` et `setErrors()` ne sont pas pris en charge côté `SignalFormControl` ; on utilise des règles comme `disabled` et `applyWhen`.

**Piège fréquent** — Chercher un équivalent de `valueChanges` : la documentation n'en décrit pas pour les Signal Forms, la valeur se lit via le signal.

📖 Documentation officielle : [Signal Forms, aperçu](https://angular.dev/guide/forms/signals/overview) · [Comparaison des systèmes de formulaires](https://angular.dev/guide/forms/signals/comparison) · [Migrer depuis Reactive Forms](https://angular.dev/guide/forms/signals/migration)

## A.9 De Karma et Jasmine à Vitest

**Définition** — Vitest est le lanceur de tests par défaut de `ng test`. Karma (lanceur dans un navigateur) et Jasmine (framework de test : `describe`, `it`, `expect`, espions) restent possibles, mais un projet existant doit migrer à la main sa configuration.

La commande `ng test` accepte `--runner` avec les valeurs `vitest` (défaut) et `karma`. Dans `angular.json`, la cible `test` utilise le builder `@angular/build:unit-test`.

La documentation qualifie la migration d'un projet existant d'expérimentale. Elle exige le système de build `application`, celui des nouveaux projets.

**Exemple**

**Avant (ancienne syntaxe)**

```ts
// src/app/cart/cart.spec.ts (Jasmine)
fdescribe('Cart', () => {
  it('appelle onSave', () => {
    const onSave = jasmine.createSpy('onSave');
    spyOn(console, 'warn');

    onSave();

    expect(onSave).toHaveBeenCalled();
  });
});
```

**Après (v22)**

```ts
// src/app/cart/cart.spec.ts (Vitest)
describe.only('Cart', () => {
  it('appelle onSave', () => {
    const onSave = vi.fn();
    vi.spyOn(console, 'warn');

    onSave();

    expect(onSave).toHaveBeenCalled();
  });
});
```

Les fonctions globales de Vitest (`describe`, `it`, `expect`, `vi`) s'utilisent sans import : c'est la configuration par défaut d'un projet Angular v22. L'option `--add-imports` du schematic ne sert que si vous avez désactivé ces globales.

Pour installer Vitest et configurer la cible, suivez le guide officiel. Il demande `vitest` et `jsdom` (ou `happy-dom`) en dépendances de développement, le builder `@angular/build:unit-test`, puis la suppression de `karma.conf.js` et des paquets Karma. Voir le [chapitre 14](14-testing.md).

**À retenir**

- Conversion des fichiers : `npx ng generate @schematics/angular:refactor-jasmine-vitest` (options `--project`, `--include`, `--add-imports`).
- Ce schematic n'installe pas Vitest, ne modifie pas `angular.json` et ne retire pas Karma.
- Correspondances : `jasmine.createSpy` devient `vi.fn`, `spyOn` devient `vi.spyOn`, `fdescribe` devient `describe.only`.
- Les spies complexes ou imbriqués demandent une relecture manuelle.
- Les réglages de `karma.conf.js` ne sont pas migrés automatiquement.

**Piège fréquent** — Garder `fakeAsync` et `waitForAsync` sans précaution : ils exigent le patch `zone.js/plugins/vitest-patch`. La documentation conseille plutôt `async` natif et les faux timers de Vitest.

📖 Documentation officielle : [Migrer vers Vitest](https://angular.dev/guide/testing/migrating-to-vitest) · [ng test](https://angular.dev/cli/test)

## Récapitulatif

| Notion | En bref |
|---|---|
| `input()`, `output()`, `model()` | Entrées et sorties en fonctions ; migrations `signal-input-migration` et `output-migration`. |
| `@if`, `@for`, `@switch` | Control flow du template ; migration `@angular/core:control-flow`. |
| Standalone | Composants sans NgModule ; migration `@angular/core:standalone` en trois passes. |
| `inject()` | Injection hors constructeur ; migration `@angular/core:inject`. |
| `@Service()` | Raccourci de `@Injectable({ providedIn: 'root' })` ; migration `@angular/core:service`. |
| `Eager` | Remplace `Default` (déprécié) ; `OnPush` est le défaut depuis la v22. |
| Zoneless | Défaut depuis la v21 ; retirer `zone.js` des polyfills. |
| Signal Forms | Formulaires pilotés par un signal, stables en v22 ; `compatForm()` pour migrer par étapes. |
| Vitest | Lanceur par défaut de `ng test` ; schematic `refactor-jasmine-vitest` pour les specs. |

## Pour aller plus loin

- [Angular Update Guide](https://angular.dev/update-guide) : les étapes personnalisées pour passer d'une version à une autre.
- [Migrations automatiques](https://angular.dev/reference/migrations) : la liste des schematics fournis par `@angular/core`.
- [Zoneless](https://angular.dev/guide/zoneless) : la procédure complète pour retirer Zone.js.
- [Migrer vers Vitest](https://angular.dev/guide/testing/migrating-to-vitest) : les étapes et les équivalences Jasmine.
- [ng update](https://angular.dev/cli/update) : les options de la commande de mise à jour.
