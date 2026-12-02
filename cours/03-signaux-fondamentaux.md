# 3. Signaux, les fondamentaux

> **Objectifs** : à la fin de ce chapitre, vous savez créer un signal, le modifier, en dériver une valeur, en exposer une version en lecture seule et l'utiliser dans un composant.
>
> **Prérequis** : chapitre 2.

## Sommaire

- [3.1 La notion de signal](#31-la-notion-de-signal)
- [3.2 `signal()`, `set()` et `update()`](#32-signal-set-et-update)
- [3.3 `computed()`](#33-computed)
- [3.4 Signaux en lecture seule](#34-signaux-en-lecture-seule)
- [3.5 Les signaux dans un composant](#35-les-signaux-dans-un-composant)

## 3.1 La notion de signal

**Définition** — Un signal est un conteneur léger autour d'une valeur. Angular sait quand cette valeur est lue et quand elle change, et peut donc mettre à jour uniquement ce qui en dépend.

On peut voir un signal comme une cellule de tableur. Une autre cellule qui y fait référence se recalcule dès que la première change. C'est le principe de la **réactivité** : l'écran suit automatiquement l'état.

Un signal se lit en l'appelant comme une fonction : `count()`. Les parenthèses ne sont pas facultatives. Elles permettent à Angular de repérer qui lit quelle valeur, et donc de savoir quoi rafraîchir.

Il existe deux familles de signaux. Les signaux **modifiables** (writable) se créent avec `signal()`. Les signaux **calculés** (computed) se dérivent d'autres signaux et ne se modifient pas directement.

Les sections suivantes détaillent chacun.

**Exemple**

```ts
// Extrait, hors composant
import { signal } from '@angular/core';

const firstName = signal('Morgan');

console.log(firstName()); // Morgan
```

La fonction `signal()` reçoit la valeur initiale. Le signal est ensuite lu en l'appelant.

**À retenir**

- Un signal enveloppe une valeur et notifie Angular quand elle change.
- On le lit en l'appelant : `firstName()`.
- Deux types : modifiable (`signal()`) et calculé (`computed()`).
- Dans un template, la lecture d'un signal déclenche la mise à jour de l'écran quand il change.

**Piège fréquent** — Écrire `firstName` au lieu de `firstName()` : on manipule alors la fonction elle-même et non sa valeur.

📖 Documentation officielle : [Signals (essentials)](https://angular.dev/essentials/signals) · [Signals (guide)](https://angular.dev/guide/signals)

## 3.2 `signal()`, `set()` et `update()`

**Définition** — `signal(valeurInitiale)` crée un signal modifiable, de type `WritableSignal`. On remplace sa valeur avec `set()` ou on la calcule à partir de l'ancienne avec `update()`.

- `set(nouvelleValeur)` remplace la valeur par une valeur donnée.
- `update(fn)` reçoit la valeur actuelle et retourne la nouvelle. Utilisez-la quand le résultat dépend de l'ancienne valeur, comme pour un compteur.

Le type du signal est déduit de la valeur initiale. Pour une valeur qui peut être vide, précisez-le : `signal<string | null>(null)`.

Par défaut, Angular compare l'ancienne et la nouvelle valeur avec l'égalité de référence (`Object.is()`). Si la valeur est identique, personne n'est notifié.

Pour un objet ou un tableau, créez une **nouvelle** instance plutôt que de modifier l'existante. L'option `equal` permet de fournir une autre comparaison.

**Exemple**

```ts
// Extrait, hors composant
import { signal } from '@angular/core';

const count = signal(0);
count.set(3);
count.update((value) => value + 1);
console.log(count()); // 4

const tags = signal<string[]>(['angular']);
tags.update((list) => [...list, 'signals']);
console.log(tags()); // ['angular', 'signals']
```

Le dernier appel crée un nouveau tableau (`[...list, 'signals']`) au lieu d'ajouter dans l'ancien : le signal détecte ainsi un changement.

**À retenir**

- `signal(initial)` crée un `WritableSignal`.
- `set(valeur)` remplace ; `update(fn)` calcule à partir de l'ancienne valeur.
- La comparaison par défaut est `Object.is()` : modifiez un objet ou un tableau en créant une nouvelle instance.
- L'option `equal` personnalise la comparaison.

**Piège fréquent** — Modifier un tableau en place (`list.push(...)`) puis appeler `set(list)` avec la même référence : le signal ne voit aucun changement et ne notifie personne.

📖 Documentation officielle : [Signals (guide)](https://angular.dev/guide/signals) · [Signals (essentials)](https://angular.dev/essentials/signals)

## 3.3 `computed()`

**Définition** — `computed(() => …)` crée un signal dont la valeur est **dérivée** d'autres signaux. Il est en lecture seule : on ne peut pas le modifier directement, et il n'a ni `set()` ni `update()`.

Un signal calculé se met à jour tout seul quand les signaux qu'il lit changent. Trois propriétés le caractérisent :

- **Évaluation paresseuse** : la fonction de dérivation ne s'exécute pas tant que personne ne lit la valeur pour la première fois.
- **Mémoïsation** : le résultat est mis en cache. La fonction n'est recalculée que lorsqu'une de ses dépendances change.
- **Dépendances dynamiques** : seuls les signaux réellement lus pendant l'évaluation sont suivis. Si un signal n'est lu que dans une branche d'un `if` qui n'est pas exécutée, il n'est pas une dépendance à ce moment-là.

Pour un calcul coûteux, la mémoïsation évite de refaire le travail à chaque lecture. Un calcul simple, comme un total, se range dans un `computed()` plutôt que dans un second signal à synchroniser à la main.

**Exemple**

```ts
// Extrait, hors composant
import { computed, signal } from '@angular/core';

const price = signal(20);
const quantity = signal(2);
const total = computed(() => price() * quantity());

console.log(total()); // 40
quantity.set(3);
console.log(total()); // 60

const showTotal = signal(false);
const label = computed(() => (showTotal() ? `Total : ${total()}` : 'Masqué'));
```

Dans `label`, `total()` n'est lu que si `showTotal()` est vrai : c'est un exemple de dépendance dynamique.

**À retenir**

- `computed()` dérive une valeur ; il est en lecture seule.
- Paresseux : calculé à la première lecture. Mémoïsé : recalculé uniquement si une dépendance change.
- Les dépendances sont celles lues réellement à chaque évaluation.
- Préférez `computed()` à un second signal synchronisé à la main.

**Piège fréquent** — Appeler `set()` sur un signal calculé : c'est une erreur de compilation. Pour une valeur dérivée qui doit aussi pouvoir être modifiée, voir `linkedSignal` au chapitre 9.

📖 Documentation officielle : [Signals (guide)](https://angular.dev/guide/signals) · [Signals (essentials)](https://angular.dev/essentials/signals)

## 3.4 Signaux en lecture seule

**Définition** — Un signal en lecture seule se lit mais ne se modifie pas. Son type est `Signal<T>`, alors qu'un signal modifiable est un `WritableSignal<T>`, qui ajoute `set()` et `update()`.

La méthode `asReadonly()` d'un signal modifiable retourne une vue en lecture seule. Cette vue suit toutes les modifications du signal d'origine, mais n'a ni `set()` ni `update()`. Elle sert à exposer une valeur à l'extérieur sans permettre de la changer.

Le principe : celui qui possède l'état est seul à le modifier. Les autres, par exemple un autre composant ou un service (chapitre 7), lisent seulement.

Les signaux calculés sont déjà de type `Signal`. Une fonction qui ne fait que lire un signal peut donc déclarer un paramètre `Signal<number>`. Elle accepte alors un signal modifiable comme un signal calculé.

La lecture seule empêche de remplacer la valeur, pas de modifier l'intérieur d'un objet. Évitez cette modification en place.

**Exemple**

```ts
// src/app/counter/counter-state.ts
import { signal, type Signal } from '@angular/core';

export class CounterState {
  private readonly _count = signal(0);
  readonly count: Signal<number> = this._count.asReadonly();

  increment(): void {
    this._count.update((value) => value + 1);
  }
}
```

De l'extérieur, `state.count()` fonctionne, mais `state.count.set(5)` est refusé par TypeScript. Seule la méthode `increment()` modifie l'état.

**À retenir**

- `Signal<T>` : lecture seule. `WritableSignal<T>` : lecture et écriture.
- `asReadonly()` expose une vue en lecture seule qui reste synchronisée.
- Un signal calculé est toujours en lecture seule.
- Le signal modifiable reste `private` ; la version lecture seule est publique.

**Piège fréquent** — Croire que `asReadonly()` rend l'objet contenu immuable : seul le remplacement de la valeur est empêché, pas la modification interne d'un objet.

📖 Documentation officielle : [Signals (guide)](https://angular.dev/guide/signals) · [Signals (essentials)](https://angular.dev/essentials/signals)

## 3.5 Les signaux dans un composant

**Définition** — Dans un composant, l'état se range dans des signaux, propriétés de la classe. Les valeurs dérivées se rangent dans des `computed()`. Le template lit ces signaux en les appelant, et Angular rafraîchit la partie de l'écran concernée quand l'un d'eux change.

**Pourquoi les signaux sont indispensables.** Depuis la version 21, Angular fonctionne par défaut en mode zoneless, c'est-à-dire sans zone.js. Sans zone.js, Angular ne vérifie plus l'écran après n'importe quelle tâche asynchrone : il attend d'être prévenu. La documentation cite notamment l'exécution d'un écouteur d'événement du template, comme `(click)`, et la mise à jour d'un signal lu dans un template.

La stratégie OnPush, par défaut depuis la version 22, va dans le même sens. Un composant n'est revérifié que dans des cas précis, dont le changement d'un signal lu dans son template. Seuls les composants qui lisent ce signal sont rafraîchis.

Une propriété ordinaire modifiée hors d'un événement du template ne prévient personne. C'est le cas dans un `setTimeout` ou après une requête HTTP : l'écran reste obsolète. Un signal prévient Angular dans tous les cas.

**Conventions.** Les signaux sont `readonly` (c'est la propriété qui est constante, pas la valeur). Les membres utilisés uniquement par le template sont `protected`.

Les fonctions voisines viennent plus tard : `effect` et `linkedSignal` au chapitre 9, `input()` au chapitre 5.

**Exemple**

```ts
// src/app/signal-counter/signal-counter.ts
import { Component, computed, signal } from '@angular/core';

@Component({
  selector: 'app-signal-counter',
  template: `
    <p>Valeur : {{ count() }}</p>
    <p>Double : {{ double() }}</p>
    <button (click)="increment()">+1</button>
    <button (click)="reset()">Remettre à zéro</button>
  `,
})
export class SignalCounter {
  protected readonly count = signal(0);
  protected readonly double = computed(() => this.count() * 2);

  protected increment(): void {
    this.count.update((value) => value + 1);
  }

  protected reset(): void {
    this.count.set(0);
  }
}
```

Un clic sur le premier bouton modifie `count`. Angular rafraîchit alors les deux paragraphes, car le template lit `count()` et `double()`.

**À retenir**

- État dans des signaux `readonly`, valeurs dérivées dans des `computed()`, lecture avec `()` dans le template.
- Zoneless (défaut depuis la v21) et OnPush (défaut depuis la v22) s'appuient sur des notifications : un signal lu dans un template en fait partie.
- Les membres du template sont `protected` ; les signaux sont `readonly`.
- Une propriété ordinaire modifiée hors d'un événement du template (minuteur, requête HTTP) ne notifie pas Angular.

**Piège fréquent** — Affecter une nouvelle valeur directement (`this.count = 5`) : c'est refusé pour une propriété `readonly`. Passez toujours par `set()` ou `update()`.

📖 Documentation officielle : [Signals (essentials)](https://angular.dev/essentials/signals) · [Zoneless](https://angular.dev/guide/zoneless) · [OnPush](https://angular.dev/best-practices/skipping-subtrees)

## Récapitulatif

| Notion | En bref |
|---|---|
| Signal | Conteneur de valeur dont les lectures et changements sont suivis par Angular. |
| Lecture | On appelle le signal : `count()`. |
| `signal()` | Crée un `WritableSignal` avec une valeur initiale. |
| `set()` / `update()` | Remplace la valeur / la calcule à partir de l'ancienne. |
| Égalité | `Object.is()` par défaut ; créez une nouvelle instance pour un objet ou un tableau. |
| `computed()` | Valeur dérivée, en lecture seule, paresseuse, mémoïsée, aux dépendances dynamiques. |
| `Signal` et `WritableSignal` | Types lecture seule et lecture-écriture. |
| `asReadonly()` | Vue en lecture seule d'un signal modifiable. |
| Dans un composant | Signaux `readonly`, membres du template `protected`, lecture avec `()`. |
| Zoneless et OnPush | Les signaux lus dans un template et les événements du template préviennent Angular ; une propriété ordinaire modifiée ailleurs, non. |

## Pour aller plus loin

- [Signals essentials](https://angular.dev/essentials/signals) : introduction courte aux signaux.
- [Signals](https://angular.dev/guide/signals) : guide complet (égalité, `computed`, `untracked`, effets).
- [Zoneless](https://angular.dev/guide/zoneless) : fonctionnement sans zone.js et notifications de mise à jour.
- [OnPush et sous-arbres](https://angular.dev/best-practices/skipping-subtrees) : quand un composant est revérifié.
