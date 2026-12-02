# 9. Signaux avancés

> **Objectifs** : à la fin de ce chapitre, vous savez dériver un état modifiable avec `linkedSignal`, charger des données avec `resource`, temporiser un signal avec `debounced()`, réagir aux changements avec `effect` et lire un signal sans créer de dépendance.
>
> **Prérequis** : chapitres 3 et 8.

## Sommaire

- [9.1 État dépendant avec `linkedSignal`](#91-état-dépendant-avec-linkedsignal)
- [9.2 Réactivité asynchrone avec `resource`](#92-réactivité-asynchrone-avec-resource)
- [9.3 Signaux debounced avec `debounced()` (expérimental)](#93-signaux-debounced-avec-debounced-expérimental)
- [9.4 Effets de bord : `effect` et `afterRenderEffect`](#94-effets-de-bord--effect-et-afterrendereffect)
- [9.5 Lecture sans dépendance avec `untracked`](#95-lecture-sans-dépendance-avec-untracked)

## 9.1 État dépendant avec `linkedSignal`

**Définition** — Un `linkedSignal` est un signal modifiable dont la valeur initiale est calculée à partir d'autres signaux. Quand ces signaux changent, il est recalculé et écrase la valeur choisie à la main.

Un `computed()` (chapitre 3) est en lecture seule, et un `signal()` n'a pas de valeur dérivée. `linkedSignal` combine les deux : il se comporte comme un signal (`set()`, `update()`), mais il se « réinitialise » quand sa source change.

Pensez à une liste déroulante : l'option choisie doit revenir à une valeur valide dès que la liste est remplacée.

La **forme courte** prend une fonction, comme `computed()`.

La **forme `source` / `computation`** reçoit en plus l'état précédent (`previous.source` et `previous.value`). Elle permet de conserver le choix de l'utilisateur quand il existe encore. Avec cette forme, précisez les deux types génériques : celui de la source, puis celui de la valeur.

**Exemple**

```ts
// src/app/shipping/shipping.ts
import { Component, linkedSignal, signal } from '@angular/core';

interface ShippingMethod { id: number; name: string; }

@Component({
  selector: 'app-shipping',
  template: `<p>Choix : {{ selected().name }}</p>`,
})
export class Shipping {
  protected readonly options = signal<ShippingMethod[]>([
    { id: 0, name: 'Ground' },
    { id: 1, name: 'Air' },
  ]);

  // Forme courte : revient à la première option si la liste change
  private readonly first = linkedSignal(() => this.options()[0]);

  // Forme source / computation : garde le choix s'il existe encore
  protected readonly selected = linkedSignal<ShippingMethod[], ShippingMethod>({
    source: this.options,
    computation: (newOptions, previous) =>
      newOptions.find((o) => o.id === previous?.value.id) ?? newOptions[0],
  });
}
```

Si `options` change, `selected` conserve l'option de même `id`, sinon il retombe sur la première.

**À retenir**

- `linkedSignal` est un signal modifiable dont la valeur par défaut vient d'un calcul.
- Il est recalculé quand sa `source` ou un signal lu dans le calcul change.
- `previous.value` permet de préserver l'état antérieur ; `previous` vaut `undefined` au premier calcul.
- La `source` peut être n'importe quel signal, y compris un `input()` ou un `computed()`.

**Piège fréquent** — Utiliser un `effect` pour recopier un signal dans un autre. La documentation recommande `computed` ou `linkedSignal` (voir la section 9.4).

📖 Documentation officielle : [Dependent state with linkedSignal](https://angular.dev/guide/signals/linked-signal)

## 9.2 Réactivité asynchrone avec `resource`

**Définition** — Une `resource` exécute une opération asynchrone, comme un chargement de données, chaque fois que ses signaux sources changent. Elle expose le résultat sous forme de signaux.

Une resource est faite pour **lire** des données, pas pour les modifier (pas de création ni de suppression). Vous la configurez avec deux options principales :

- `params` : une fonction réactive. Quand les signaux qu'elle lit changent, le chargement repart. Si elle renvoie `undefined`, le chargement ne s'exécute pas et le statut passe à `'idle'`.
- `loader` : une fonction asynchrone qui reçoit `params`, `previous` (le statut précédent) et `abortSignal`. Transmettez `abortSignal` à `fetch` : si `params` change pendant un chargement, la requête en cours est annulée.

**Exemple**

```ts
// src/app/user-card/user-card.ts
import { Component, input, resource } from '@angular/core';

@Component({
  selector: 'app-user-card',
  template: `
    @if (user.hasValue()) {
      <p>{{ user.value().name }}</p>
    } @else if (user.error()) {
      <p>Chargement impossible.</p>
    } @else if (user.isLoading()) {
      <p>Chargement…</p>
    }
    <button (click)="user.reload()">Recharger</button>
  `,
})
export class UserCard {
  readonly userId = input.required<number>();

  protected readonly user = resource({
    params: () => ({ id: this.userId() }),
    loader: ({ params, abortSignal }) =>
      fetch(`/api/users/${params.id}`, { signal: abortSignal }).then((r) => r.json()),
  });
}
```

La resource expose `value()`, `hasValue()`, `error()`, `isLoading()` et `status()`. Les statuts sont `'idle'`, `'loading'` (les paramètres ont changé) et `'reloading'` (après `reload()`, l'ancienne valeur est conservée). Les autres sont `'resolved'`, `'error'` et `'local'` (valeur fixée avec `set()` ou `update()`).

D'autres variantes existent. `rxResource` s'appuie sur un Observable au lieu d'une promesse (voir le [chapitre 12](12-rxjs-interoperabilite.md)). `httpResource` enveloppe `HttpClient` et passe par les interceptors (voir le [chapitre 8](08-http.md)).

**À retenir**

- `resource()` est documentée comme stable depuis la v22.0.
- `params` déclenche le chargement ; `loader` le réalise ; `abortSignal` l'annule.
- Lire `value()` en statut `'error'` lève une erreur : testez `hasValue()` d'abord.
- `reload()` relance le chargement avec les mêmes paramètres.

**Piège fréquent** — Utiliser une resource pour une écriture (POST, DELETE). Elle est prévue pour la lecture ; utilisez `HttpClient` pour les mutations.

📖 Documentation officielle : [Async reactivity with resources](https://angular.dev/guide/signals/resource) · [API resource](https://angular.dev/api/core/resource)

## 9.3 Signaux debounced avec `debounced()` (expérimental)

**Définition** — `debounced()` crée, à partir d'un signal source, une resource dont la valeur suit la source avec un délai. Elle n'est mise à jour qu'une fois la source stable pendant la durée indiquée.

Le « debounce » (antirebond) évite de réagir à chaque frappe. Sans lui, un champ de recherche enverrait une requête à chaque lettre. `debounced()` est importée depuis `@angular/core` et se combine naturellement avec `resource`.

**Exemple**

```ts
// src/app/search/search.ts
import { Component, debounced, resource, signal } from '@angular/core';

@Component({
  selector: 'app-search',
  template: `
    <input (input)="query.set($any($event.target).value)" />
    <p>{{ results.hasValue() ? results.value().length : 0 }} résultat(s)</p>
  `,
})
export class Search {
  protected readonly query = signal('');
  private readonly debouncedQuery = debounced(this.query, 300);

  protected readonly results = resource({
    params: () => this.debouncedQuery.value(),
    loader: ({ params, abortSignal }) =>
      fetch(`/api/search?q=${params}`, { signal: abortSignal }).then((r) => r.json()),
  });
}
```

Le résultat est une resource : `value()` donne la valeur temporisée. Pendant que le minuteur tourne, `status()` vaut `'loading'` et `value()` conserve la dernière valeur résolue.

Le deuxième argument est une durée en millisecondes, ou une fonction qui renvoie une `Promise<void>`. L'option `equal` remplace la comparaison par défaut (`Object.is`).

Sa signature est `debounced<T>(source, wait, options?)` et elle renvoie une `Resource<T>`. Elle doit être appelée dans un contexte d'injection (injection context), par exemple un constructeur ou un initialiseur de champ. Ailleurs, passez un `Injector` avec l'option `injector`.

**Risque d'une API expérimentale** — La documentation indique que `debounced()` est expérimentale et « might change before it is stable ». Sa signature ou son comportement peuvent donc évoluer dans une version mineure. Isolez son usage dans un seul endroit de l'application, afin de la modifier facilement.

Pour temporiser un champ de formulaire, utilisez plutôt `debounce()` de `@angular/forms/signals` (voir le [chapitre 11](11-formulaires.md)).

**À retenir**

- `debounced(source, durée)` renvoie une resource dont `value()` est la valeur temporisée.
- L'API est expérimentale : elle peut changer avant de devenir stable.
- Appelez-la dans un contexte d'injection, ou fournissez un `injector`.
- Pour les formulaires, préférez `debounce()` (chapitre 11).

📖 Documentation officielle : [Debounced signals](https://angular.dev/guide/signals/debounced) · [API debounced](https://angular.dev/api/core/debounced)

## 9.4 Effets de bord : `effect` et `afterRenderEffect`

**Définition** — Un `effect` est une fonction qui s'exécute au moins une fois, puis à chaque changement d'un signal qu'elle lit. Il sert à synchroniser l'état avec du code qui ne connaît pas les signaux.

Les cas légitimes : journaliser une valeur, synchroniser avec `localStorage`, ou piloter un comportement du DOM que le template ne sait pas exprimer. Alimenter un graphique ou une bibliothèque tierce en fait partie.

**Dernier recours.** Ne propagez pas un état d'un signal à un autre avec un `effect`. Cela peut provoquer des erreurs `ExpressionChangedAfterItHasBeenChecked`, des mises à jour circulaires ou des cycles supplémentaires.

Préférez `computed()` pour une valeur dérivée et `linkedSignal` pour une valeur dérivée et modifiable.

Un `effect` se crée dans un contexte d'injection (constructeur, initialiseur de champ), ou avec l'option `injector`. Créé dans un composant, il est détruit avec lui ; créé dans un service racine, il vit aussi longtemps que l'application. La fonction reçoit `onCleanup`, qui enregistre un nettoyage exécuté avant la prochaine exécution ou à la destruction.

`afterRenderEffect` s'exécute **après** qu'Angular a écrit le DOM, alors qu'un `effect` s'exécute avant. Il convient pour lire ou mesurer le DOM. Il ne s'exécute que côté navigateur, jamais côté serveur.

**Exemple**

```ts
// src/app/chat/chat.ts
import { afterRenderEffect, Component, effect, ElementRef, signal, viewChild } from '@angular/core';

@Component({
  selector: 'app-chat',
  template: `
    <ul #list>@for (m of messages(); track $index) { <li>{{ m }}</li> }</ul>
  `,
})
export class Chat {
  protected readonly messages = signal<string[]>([]);
  private readonly list = viewChild.required<ElementRef<HTMLElement>>('list');

  constructor() {
    // Journalisation : API non réactive, avec nettoyage
    effect((onCleanup) => {
      const count = this.messages().length;
      const timer = setTimeout(() => console.log(`${count} messages`), 1000);
      onCleanup(() => clearTimeout(timer));
    });

    // Après le rendu : défiler vers le bas
    afterRenderEffect(() => {
      this.messages();
      const el = this.list().nativeElement;
      el.scrollTop = el.scrollHeight;
    });
  }
}
```

`afterRenderEffect` accepte aussi des phases (`earlyRead`, `write`, `mixedReadWrite`, `read`) pour éviter des recalculs de mise en page. Sans précision, le code s'exécute en phase `mixedReadWrite`.

**À retenir**

- `effect` réagit aux signaux lus, de façon asynchrone pendant la détection de changements.
- Réservez-le aux API non réactives ; pour de l'état dérivé, utilisez `computed` ou `linkedSignal`.
- `onCleanup` annule un minuteur ou une requête avant la ré-exécution.
- `afterRenderEffect` s'exécute après le rendu, côté navigateur uniquement.

**Piège fréquent** — Lire un signal après un `await` dans un effet asynchrone : cette lecture n'est pas suivie. Lisez les signaux avant le `await`.

📖 Documentation officielle : [Side effects for non-reactives APIs](https://angular.dev/guide/signals/effect) · [Signals](https://angular.dev/guide/signals)

## 9.5 Lecture sans dépendance avec `untracked`

**Définition** — `untracked(fn)` exécute une fonction dans un contexte non réactif : les signaux lus à l'intérieur ne deviennent pas des dépendances.

Dans un `effect` ou un `computed`, chaque signal lu est suivi. Parfois, vous voulez une valeur sans que son changement relance le calcul : `untracked` ouvre cette parenthèse.

La fonction peut renvoyer une valeur ; la signature est `untracked<T>(fn: () => T): T`.

**Exemple**

```ts
// src/app/session/session.ts
import { Component, effect, signal, untracked } from '@angular/core';

@Component({
  selector: 'app-session',
  template: `<button (click)="counter.update((n) => n + 1)">Clic</button>`,
})
export class Session {
  private readonly currentUser = signal('Alice');
  protected readonly counter = signal(0);

  constructor() {
    effect(() => {
      // Relancé seulement quand currentUser change
      const user = this.currentUser();
      const clicks = untracked(this.counter);
      console.log(`${user} : ${clicks} clic(s)`);
    });
  }
}
```

`untracked` sert aussi à entourer l'appel à un service externe, par exemple de journalisation. Les signaux que ce service lit en interne ne deviennent alors pas des dépendances.

**À retenir**

- `untracked(fn)` lit des signaux sans créer de dépendance.
- Il renvoie la valeur retournée par `fn`.
- Il sert surtout dans un `effect` ou un `computed`.

**Piège fréquent** — Abuser de `untracked` pour « faire taire » un effet : si une valeur doit déclencher le calcul, laissez-la suivie.

📖 Documentation officielle : [Signals](https://angular.dev/guide/signals) · [API untracked](https://angular.dev/api/core/untracked)

## Récapitulatif

| Notion | En bref |
|---|---|
| `linkedSignal` | Signal modifiable recalculé quand sa source change. |
| `previous` | Donne la source et la valeur précédentes dans `computation`. |
| `resource()` | Charge des données de façon réactive avec `params` et `loader`. |
| `abortSignal` | Annule le chargement en cours quand les paramètres changent. |
| `debounced()` | Resource temporisée issue d'un signal ; expérimentale. |
| `effect` | Synchronise avec une API non réactive ; dernier recours. |
| `onCleanup` | Nettoie avant la ré-exécution ou la destruction. |
| `afterRenderEffect` | Effet exécuté après le rendu, côté navigateur. |
| `untracked` | Lit un signal sans créer de dépendance. |

## Pour aller plus loin

- [Signals](https://angular.dev/guide/signals) : vue d'ensemble, contextes réactifs et interopérabilité RxJS.
- [Route resources](https://angular.dev/guide/routing/data-fetching-with-resources) : resources liées au routing (chapitre 10).
- [httpResource](https://angular.dev/guide/http/http-resource) : lecture réactive via HttpClient.
