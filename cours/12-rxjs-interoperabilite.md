# 12. RxJS et interopérabilité

> **Objectifs** : à la fin de ce chapitre, vous savez lire et écrire du code RxJS courant (Observable, `Subject`, opérateurs) et passer d'un Observable à un signal, et inversement.
>
> **Prérequis** : chapitres 8 et 9.

## Sommaire

- [12.1 Les Observables : principe et historique](#121-les-observables--principe-et-historique)
- [12.2 `Subject` et `BehaviorSubject`](#122-subject-et-behaviorsubject)
- [12.3 Les opérateurs essentiels](#123-les-opérateurs-essentiels)
- [12.4 Passerelles : `toSignal()` et `toObservable()`](#124-passerelles--tosignal-et-toobservable)

## 12.1 Les Observables : principe et historique

**Définition** — Un Observable est un flux de valeurs produites dans le temps, auquel on s'abonne avec `subscribe()` pour réagir à chaque valeur.

Un Observable est paresseux : il ne produit rien tant que personne ne s'abonne. L'abonné fournit un observateur avec trois méthodes : `next` (une valeur arrive), `error` (le flux échoue) et `complete` (le flux se termine). Après `error` ou `complete`, plus aucune valeur n'est émise.

`subscribe()` renvoie un objet `Subscription`. Son `unsubscribe()` coupe le flux. Un Observable qui ne se termine pas (un minuteur, un événement) doit être désabonné, sinon il continue de consommer de la mémoire.

Le [chapitre 8](08-http.md) a présenté `subscribe()` pour HTTP. Ici, on décrit le fonctionnement général.

Historiquement, RxJS est partout dans Angular : `HttpClient`, événements du router, `valueChanges` des Reactive Forms. Depuis l'arrivée des signaux, l'état de l'interface se gère avec des signaux, plus simples à lire dans un template. RxJS garde sa place pour les flux d'événements complexes : annulation, temporisation, combinaison.

**Exemple**

```ts
// src/app/ticker/ticker.ts
import { Component, OnDestroy } from '@angular/core';
import { Observable, Subscription } from 'rxjs';

@Component({ selector: 'app-ticker', template: `<p>Voir la console</p>` })
export class Ticker implements OnDestroy {
  private readonly seconds$ = new Observable<number>((observer) => {
    let n = 0;
    const id = setInterval(() => observer.next(n++), 1000);
    return () => clearInterval(id); // nettoyage appelé au désabonnement
  });

  private readonly subscription: Subscription = this.seconds$.subscribe({
    next: (value) => console.log('Seconde', value),
    error: (err) => console.error(err),
    complete: () => console.log('Terminé'),
  });

  ngOnDestroy(): void {
    this.subscription.unsubscribe();
  }
}
```

Ce flux ne se termine jamais : sans `unsubscribe()`, le minuteur continuerait après la destruction du composant. Par convention, un nom d'Observable se termine par `$` (`seconds$`).

**À retenir**

- Un Observable est un flux paresseux : rien ne se passe sans `subscribe()`.
- Trois notifications : `next`, `error`, `complete`.
- Désabonnez-vous des flux qui ne se terminent pas ; un flux terminé n'exige rien.
- Les signaux gèrent l'état de l'interface ; RxJS gère les flux d'événements complexes.

**Piège fréquent** — S'abonner dans un composant sans jamais se désabonner : le traitement continue après la destruction du composant (voir 12.3 pour `takeUntilDestroyed`).

📖 Documentation officielle : [RxJS : Observable](https://rxjs.dev/guide/observable)

## 12.2 `Subject` et `BehaviorSubject`

**Définition** — Un `Subject` est à la fois un Observable et un observateur : on y pousse des valeurs avec `next()`, et plusieurs abonnés les reçoivent. Un `BehaviorSubject` y ajoute une valeur courante.

Imaginez une station de radio : le `Subject` émet, et chaque auditeur connecté reçoit le programme en direct. Un auditeur qui arrive en retard n'entend pas ce qui a déjà été diffusé.

Le `BehaviorSubject` se crée avec une valeur initiale et mémorise la dernière valeur émise. Tout nouvel abonné la reçoit aussitôt. Sa propriété `value` (ou `getValue()`) permet de la lire de façon synchrone.

Ce second type a longtemps servi à partager un état dans un service. Le service garde un `BehaviorSubject` privé et expose un Observable en lecture seule avec `asObservable()`. Les signaux (voir le [chapitre 3](03-signaux-fondamentaux.md)) rendent ce modèle superflu.

**Exemple**

Avant (ancienne syntaxe) : un service à état fondé sur `BehaviorSubject`.

```ts
// src/app/cart/cart-store.ts
import { Injectable } from '@angular/core';
import { BehaviorSubject } from 'rxjs';

@Injectable({ providedIn: 'root' })
export class CartStore {
  private readonly countSubject = new BehaviorSubject<number>(0);
  readonly count$ = this.countSubject.asObservable();

  add(): void {
    this.countSubject.next(this.countSubject.value + 1);
  }
}
```

Équivalent en signaux avec `@Service()` (voir le [chapitre 7](07-services-injection-dependances.md)), plus court et lisible directement dans un template :

```ts
// src/app/cart/cart-store.ts
import { Service, signal } from '@angular/core';

@Service()
export class CartStore {
  private readonly _count = signal(0);
  readonly count = this._count.asReadonly();

  add(): void {
    this._count.update((n) => n + 1);
  }
}
```

**À retenir**

- `Subject` : `next()` pousse une valeur, les abonnés la reçoivent ; pas de mémoire.
- `BehaviorSubject` : valeur initiale obligatoire, dernière valeur rejouée aux nouveaux abonnés, lecture synchrone avec `value`.
- Exposez `asObservable()` plutôt que le `Subject` lui-même.
- Pour un nouvel état partagé, préférez un signal dans un `@Service()`.

**Piège fréquent** — Exposer le `BehaviorSubject` en public : n'importe quel composant peut alors appeler `next()` et casser l'état.

📖 Documentation officielle : [RxJS : Subject](https://rxjs.dev/guide/subject) · [Service](https://angular.dev/api/core/Service)

## 12.3 Les opérateurs essentiels

**Définition** — Un opérateur est une fonction qui transforme un Observable en un autre ; on les enchaîne dans `pipe()`.

Chaque opérateur reçoit le flux précédent et en renvoie un nouveau. Le flux d'origine n'est pas modifié. Tous s'importent depuis `'rxjs'`, sauf `takeUntilDestroyed`.

| Opérateur | Rôle |
|---|---|
| `map` | Transforme chaque valeur. |
| `filter` | Ne garde que les valeurs qui satisfont une condition. |
| `tap` | Exécute un effet de bord (journalisation) sans changer la valeur. |
| `switchMap` | Passe à un nouvel Observable interne et annule le précédent. |
| `debounceTime` | Attend un temps de silence avant d'émettre la dernière valeur. |
| `distinctUntilChanged` | Ignore une valeur identique à la précédente. |
| `catchError` | Remplace une erreur par un Observable de secours. |
| `takeUntilDestroyed` | Arrête le flux à la destruction du composant (`@angular/core/rxjs-interop`). |

`switchMap` est le plus utile pour la recherche : si l'utilisateur tape un nouveau mot, la requête précédente est annulée. `takeUntilDestroyed()` s'utilise sans argument dans un contexte d'injection (injection context) : constructeur ou initialiseur de champ. Ailleurs, passez-lui un `DestroyRef` : `takeUntilDestroyed(this.destroyRef)`.

**Exemple**

```ts
// src/app/search/search.ts
import { Component, inject } from '@angular/core';
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';
import { FormControl, ReactiveFormsModule } from '@angular/forms';
import { catchError, debounceTime, distinctUntilChanged, filter, of, switchMap } from 'rxjs';
import { HttpClient } from '@angular/common/http';

@Component({
  selector: 'app-search',
  imports: [ReactiveFormsModule],
  template: `<input [formControl]="query" />`,
})
export class Search {
  private readonly http = inject(HttpClient);
  protected readonly query = new FormControl('', { nonNullable: true });

  constructor() {
    this.query.valueChanges
      .pipe(
        debounceTime(300),
        distinctUntilChanged(),
        filter((text) => text.length >= 3),
        switchMap((text) =>
          this.http.get<string[]>('/api/search', { params: { q: text } }).pipe(catchError(() => of([]))),
        ),
        takeUntilDestroyed(),
      )
      .subscribe((results) => console.log(results));
  }
}
```

`FormControl` et `valueChanges` sont présentés au [chapitre 11](11-formulaires.md), section 11.8.

**À retenir**

- `pipe()` enchaîne les opérateurs, dans l'ordre.
- `switchMap` annule la requête précédente ; `debounceTime` et `distinctUntilChanged` limitent les appels.
- `catchError` placé dans le `switchMap` évite qu'une erreur ne termine tout le flux.
- `takeUntilDestroyed()` remplace le désabonnement manuel.

**Piège fréquent** — Placer `catchError` à la fin du `pipe()` principal : après l'erreur, le flux est terminé et la recherche ne réagit plus.

📖 Documentation officielle : [RxJS : opérateurs](https://rxjs.dev/guide/operators) · [takeUntilDestroyed](https://angular.dev/ecosystem/rxjs-interop/take-until-destroyed)

## 12.4 Passerelles : `toSignal()` et `toObservable()`

**Définition** — `toSignal()` convertit un Observable en signal ; `toObservable()` convertit un signal en Observable. Les deux s'importent de `@angular/core/rxjs-interop`.

`toSignal()` s'abonne immédiatement et se désabonne à la destruction du composant. Tant que l'Observable n'a rien émis, le signal vaut `undefined`, sauf si vous fournissez `initialValue`. Avec `requireSync: true`, Angular exige que l'Observable émette dès l'abonnement (un `BehaviorSubject`) : le signal a alors toujours une valeur.

Une erreur de l'Observable est levée à la lecture du signal.

`toObservable()` observe le signal avec un effet. La première valeur peut être émise tout de suite, les suivantes sont asynchrones. Si le signal change plusieurs fois d'affilée, seule la dernière valeur stable est émise.

Les deux fonctions s'appellent normalement dans un contexte d'injection. La documentation présente aussi `rxResource()`, variante de `resource` (voir le [chapitre 9](09-signaux-avances.md)) dont la fonction `stream` renvoie un Observable.

**Exemple**

Première variante : `toObservable()` pour appliquer des opérateurs, puis `toSignal()` pour revenir à un signal.

```ts
// src/app/search/search-debounced.ts
import { Component, inject, signal } from '@angular/core';
import { toObservable, toSignal } from '@angular/core/rxjs-interop';
import { HttpClient } from '@angular/common/http';
import { debounceTime, switchMap } from 'rxjs';

@Component({
  selector: 'app-search-debounced',
  template: `
    <input (input)="query.set($any($event.target).value)" />
    <p>{{ results().length }} résultat(s)</p>
  `,
})
export class SearchDebounced {
  private readonly http = inject(HttpClient);
  protected readonly query = signal('');

  protected readonly results = toSignal(
    toObservable(this.query).pipe(
      debounceTime(300),
      switchMap((q) => this.http.get<string[]>('/api/search', { params: { q } })),
    ),
    { initialValue: [] as string[] },
  );
}
```

Seconde variante, indépendante de la première : `rxResource()` avec `params` et `stream`.

```ts
// src/app/search/search-resource.ts
import { Component, inject, signal } from '@angular/core';
import { rxResource } from '@angular/core/rxjs-interop';
import { HttpClient } from '@angular/common/http';

@Component({
  selector: 'app-search-resource',
  template: `
    <input (input)="query.set($any($event.target).value)" />
    <p>{{ found.hasValue() ? found.value().length : 0 }} résultat(s)</p>
  `,
})
export class SearchResource {
  private readonly http = inject(HttpClient);
  protected readonly query = signal('');

  protected readonly found = rxResource({
    params: () => this.query(),
    stream: ({ params }) => this.http.get<string[]>('/api/search', { params: { q: params } }),
  });
}
```

**À retenir**

- `toSignal(obs$, { initialValue })` donne un signal toujours défini.
- `requireSync: true` convient aux Observables synchrones comme `BehaviorSubject`.
- `toObservable(signal)` permet d'appliquer des opérateurs RxJS à un signal.
- `rxResource` utilise `params` et `stream` à la place de `loader`.

**Piège fréquent** — Appeler `toSignal()` dans une méthode appelée plus tard (par exemple un clic) : il n'y a plus de contexte d'injection. Créez le signal en champ de classe, ou fournissez un `Injector`.

📖 Documentation officielle : [Interopérabilité RxJS](https://angular.dev/ecosystem/rxjs-interop)

## Récapitulatif

| Notion | En bref |
|---|---|
| Observable | Flux paresseux de valeurs ; `next`, `error`, `complete` ; `subscribe()` démarre le flux. |
| `Subscription` | Résultat de `subscribe()` ; `unsubscribe()` coupe le flux. |
| `Subject` | Observable dans lequel on pousse des valeurs avec `next()` ; sans mémoire. |
| `BehaviorSubject` | `Subject` avec valeur initiale, valeur courante (`value`) rejouée aux nouveaux abonnés. |
| `pipe()` | Enchaîne des opérateurs sans modifier le flux d'origine. |
| Opérateurs | `map`, `filter`, `tap`, `switchMap`, `debounceTime`, `distinctUntilChanged`, `catchError`. |
| `takeUntilDestroyed()` | Arrête un flux à la destruction du composant ou du service. |
| `toSignal()` | Observable vers signal ; `initialValue` ou `requireSync`. |
| `toObservable()` | Signal vers Observable ; émet la dernière valeur stable. |
| `rxResource()` | Variante de `resource` dont le chargement passe par un Observable (`stream`). |

## Pour aller plus loin

- [Interopérabilité RxJS](https://angular.dev/ecosystem/rxjs-interop) : `toSignal`, `toObservable` et `rxResource` en détail.
- [Se désabonner avec takeUntilDestroyed](https://angular.dev/ecosystem/rxjs-interop/take-until-destroyed) : usage avec ou sans contexte d'injection.
- [RxJS : Observable](https://rxjs.dev/guide/observable) : les concepts de base du flux.
- [RxJS : opérateurs](https://rxjs.dev/guide/operators) : le principe des opérateurs et de `pipe()`.
