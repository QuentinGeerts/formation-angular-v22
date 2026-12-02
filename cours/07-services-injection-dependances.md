# 7. Services et injection de dépendances

> **Objectifs** : à la fin de ce chapitre, vous savez créer un service et l'injecter avec `inject()`. Vous savez aussi partager un état avec des signaux, utiliser le stockage du navigateur et configurer des providers.
>
> **Prérequis** : chapitres 2 et 3.

## Sommaire

- [7.1 La notion de service](#71-la-notion-de-service)
- [7.2 `@Service()` et `inject()`](#72-service-et-inject)
- [7.3 Choisir entre `@Service` et `@Injectable`](#73-choisir-entre-service-et-injectable)
- [7.4 Partager un état avec des signaux](#74-partager-un-état-avec-des-signaux)
- [7.5 Persister un état côté navigateur](#75-persister-un-état-côté-navigateur)
- [7.6 Providers (avancé)](#76-providers-avancé)
- [7.7 Injection context et injecteurs hiérarchiques (avancé)](#77-injection-context-et-injecteurs-hiérarchiques-avancé)
- [7.8 Injection asynchrone avec `injectAsync()` (avancé)](#78-injection-asynchrone-avec-injectasync-avancé)

## 7.1 La notion de service

**Définition** — Un service est une classe TypeScript qui porte une logique ou des données réutilisables, indépendantes de l'affichage. Angular en crée une instance et la fournit aux classes qui en ont besoin.

Un composant doit rester centré sur son template. Tout ce qui n'est pas de l'affichage peut vivre dans un service : appels réseau, état partagé, authentification, journalisation, fonctions utilitaires.

Ce mécanisme s'appelle l'**injection de dépendances** (DI, pour Dependency Injection). Une classe ne fabrique pas elle-même ce dont elle dépend : elle le reçoit de l'extérieur. Pensez à un restaurant : le cuisinier ne cultive pas ses légumes, ils lui sont livrés.

Cette approche apporte deux avantages. Plusieurs composants partagent la même instance, donc les mêmes données. Et, en test, on peut remplacer un service par une version factice.

**Exemple**

```ts
// src/app/logger.ts
import { Service } from '@angular/core';

@Service()
export class Logger {
  log(message: string): void {
    console.log(`[app] ${message}`);
  }
}
```

La classe `Logger` ne dépend d'aucun composant. N'importe quelle autre classe de l'application peut la demander à Angular.

**À retenir**

- Un service est une simple classe, sans lien avec le template.
- Un service sert à partager de la logique et de l'état entre composants.
- L'injection de dépendances fournit l'instance : on ne l'écrit pas avec `new`.
- Cela facilite les tests, car un service se remplace facilement.

**Piège fréquent** — Écrire `new Logger()` dans un composant. Vous obtenez alors une instance privée, hors du système d'injection, qui ne sera pas partagée.

📖 Documentation officielle : [Dependency injection](https://angular.dev/guide/di) · [Creating and using services](https://angular.dev/guide/di/creating-and-using-services)

## 7.2 `@Service()` et `inject()`

**Définition** — `@Service()` est un décorateur de `@angular/core` qui déclare une classe comme service disponible partout dans l'application. `inject()` est la fonction qui récupère une instance de ce service.

La documentation présente `@Service` comme un raccourci de `@Injectable({ providedIn: 'root' })`. « Root » désigne l'injecteur racine de l'application : le service y est enregistré automatiquement. Il en résulte une seule instance (un singleton), sans déclaration manuelle, et le service est exclu du bundle de production s'il n'est jamais utilisé (tree-shaking).

Un service peut lui-même en injecter un autre. On appelle `inject()` le plus souvent dans un initialiseur de champ ; le constructeur convient aussi (liste complète en 7.7).

`@Service` n'accepte pas l'injection par constructeur : la documentation précise qu'il ne supporte que la fonction `inject()`.

**Exemple**

```ts
// src/app/cart.ts
import { Service } from '@angular/core';

@Service()
export class Cart {
  private readonly items: string[] = [];

  add(item: string): void {
    this.items.push(item);
  }

  list(): string[] {
    return [...this.items];
  }
}
```

```ts
// src/app/cart-badge/cart-badge.ts
import { Component, inject } from '@angular/core';
import { Cart } from '../cart';

@Component({
  selector: 'app-cart-badge',
  template: `
    <button (click)="addBook()">Ajouter un livre</button>
    <p>{{ cart.list().length }} article(s)</p>
  `,
})
export class CartBadge {
  protected readonly cart = inject(Cart);

  protected addBook(): void {
    this.cart.add('Livre');
  }
}
```

Tous les composants qui injectent `Cart` reçoivent la même instance. Attention : un tableau simple n'est pas réactif, donc un autre composant de la page ne verra pas forcément le changement. La section 7.4 règle ce point avec un signal.

### Les options de `@Service()`

- `@Service({ autoProvided: false })` : le service n'est plus fourni à la racine. Vous l'ajoutez vous-même dans un tableau `providers` (par exemple celui d'un composant ou d'une route).
- `@Service({ factory: () => … })` : une fonction construit l'instance. Elle s'exécute dans un contexte d'injection (injection context), donc elle peut appeler `inject()`.

**Avant (ancienne syntaxe)** — l'injection par constructeur, toujours possible avec `@Injectable` :

```ts
// Avant : constructor(private cart: Cart) {}
// Maintenant :
private readonly cart = inject(Cart);
```

**À retenir**

- `@Service()` s'importe depuis `@angular/core`.
- Il fournit le service à la racine, en une seule instance.
- `inject(Logger)` récupère l'instance, le plus souvent dans un initialiseur de champ.
- Pas d'injection par constructeur avec `@Service`.
- `autoProvided: false` désactive la fourniture automatique ; `factory` personnalise la création.

**Piège fréquent** — Appeler `inject()` dans une méthode, par exemple `ngOnInit()` : cela échoue, car il n'y a plus de contexte d'injection (voir 7.7).

📖 Documentation officielle : [Creating and using services](https://angular.dev/guide/di/creating-and-using-services) · [API Service](https://angular.dev/api/core/Service) · [API inject](https://angular.dev/api/core/inject)

## 7.3 Choisir entre `@Service` et `@Injectable`

**Définition** — `@Injectable` est le décorateur historique des services. Il reste valide et reste nécessaire dans certains cas que `@Service` ne couvre pas.

Pour un nouveau service qui n'utilise que `inject()` et vit à la racine, choisissez `@Service`. La documentation compare les deux dans un tableau.

| Fonctionnalité | `@Service` | `@Injectable` |
|---|---|---|
| Injection par constructeur | Non | Oui |
| Singleton racine implicite | Oui | Non (`providedIn: 'root'` requis) |
| Clés `useClass`, `useValue`, `useExisting`, `useFactory` | Non | Oui |
| Autres portées (`platform`…) | Non | Oui |
| Fabrique personnalisée | Oui (`factory`) | Oui |

Gardez donc `@Injectable` dans trois situations : l'injection par constructeur, une configuration avancée de provider, ou une portée autre que la racine.

**Exemple**

```ts
// src/app/legacy-store.ts
import { Injectable } from '@angular/core';

@Injectable({ providedIn: 'root' })
export class LegacyStore {
  readonly name = 'legacy';
}
```

Ce service est équivalent à un `@Service()` simple. Il est utile à connaître, car vous le croiserez dans beaucoup de projets existants.

**À retenir**

- Par défaut, préférez `@Service()` pour les nouveaux services.
- `@Injectable` reste nécessaire pour l'injection par constructeur, les clés `use…` et les portées non racine.
- Les deux fonctionnent avec `inject()`.
- Les deux peuvent coexister dans le même projet.

**Piège fréquent** — Oublier `providedIn: 'root'` sur un `@Injectable` : sans lui, aucun provider n'est enregistré et Angular ne trouve pas le service.

📖 Documentation officielle : [Creating and using services](https://angular.dev/guide/di/creating-and-using-services) · [Defining dependency providers](https://angular.dev/guide/di/defining-dependency-providers)

## 7.4 Partager un état avec des signaux

**Définition** — Un service porteur d'état garde une donnée dans un signal modifiable privé, l'expose en lecture seule, et la modifie uniquement par des méthodes.

Comme le service est un singleton, tous les composants lisent le même signal. Quand il change, chaque template qui le lit se met à jour (chapitre 3).

Le principe : le signal modifiable reste `private`. L'extérieur reçoit soit `asReadonly()`, soit un `computed()` dérivé. Ainsi, personne ne modifie l'état sans passer par vos méthodes, ce qui centralise les règles métier.

**Exemple**

```ts
// src/app/cart-state.ts
import { Service, signal, computed } from '@angular/core';

@Service()
export class CartState {
  private readonly _items = signal<string[]>([]);

  readonly items = this._items.asReadonly();
  readonly count = computed(() => this._items().length);

  add(item: string): void {
    this._items.update((list) => [...list, item]);
  }

  clear(): void {
    this._items.set([]);
  }
}
```

```ts
// src/app/cart-summary/cart-summary.ts
import { Component, inject } from '@angular/core';
import { CartState } from '../cart-state';

@Component({
  selector: 'app-cart-summary',
  template: `
    <p>{{ state.count() }} article(s)</p>
    <button (click)="state.clear()">Vider</button>
  `,
})
export class CartSummary {
  protected readonly state = inject(CartState);
}
```

Le composant lit `count()` mais ne peut pas écrire dans `_items`. Un autre composant qui appelle `state.add('Livre')` fait évoluer cet affichage.

**À retenir**

- Signal modifiable `private`, exposé via `asReadonly()` ou `computed()`.
- Les modifications passent par des méthodes du service.
- Le singleton garantit que tous les composants voient la même valeur.
- Mettez à jour avec `update()` en créant un nouveau tableau, pas en le modifiant sur place.

**Piège fréquent** — Exposer directement le signal modifiable : n'importe quel composant pourrait alors appeler `set()` et contourner vos règles.

📖 Documentation officielle : [Signals](https://angular.dev/guide/signals) · [Creating and using services](https://angular.dev/guide/di/creating-and-using-services)

## 7.5 Persister un état côté navigateur

**Définition** — Persister un état, c'est le conserver dans le navigateur au-delà de la vie de la page. On utilise Web Storage (`localStorage`, `sessionStorage`) ou des cookies.

### Web Storage

L'API Web Storage stocke des paires clé/valeur dans le navigateur. Chaque origine (protocole, domaine et port) dispose de son propre espace : un site ne peut pas lire celui d'un autre.

| | `sessionStorage` | `localStorage` |
|---|---|---|
| Durée de vie | Session de l'onglet ; survit au rechargement | Persiste après la fermeture du navigateur |
| Portée | Par origine | Par origine |

Les clés et les valeurs sont toujours du texte. Pour stocker un objet, on le convertit avec `JSON.stringify()` puis on le relit avec `JSON.parse()`. L'API est synchrone : un gros volume de données ralentit l'interface.

Tout script de la même origine peut lire ces données : n'y rangez jamais de mot de passe ni de jeton d'authentification.

### Cookies

Un cookie est un petit texte que le serveur envoie au navigateur via l'en-tête `Set-Cookie`. Le navigateur le renvoie ensuite au serveur dans l'en-tête `Cookie`, à chaque requête vers lui.

| Attribut | Rôle |
|---|---|
| `Expires` / `Max-Age` | Date d'expiration absolue, ou durée en secondes (`Max-Age` est prioritaire). Sans eux : cookie de session. |
| `Path` | Limite les URL concernées. |
| `Secure` | Envoi en HTTPS uniquement. |
| `HttpOnly` | Cookie inaccessible à JavaScript. |
| `SameSite` | `Strict`, `Lax` ou `None` : contrôle l'envoi entre sites. |

Côté JavaScript, `document.cookie` lit et écrit les cookies sous forme de texte. Une affectation modifie un seul cookie. Les cookies `HttpOnly` n'y apparaissent pas.

**Exemple**

```ts
// src/app/theme-storage.ts (extrait)
// Web Storage : objets sérialisés en JSON
const theme = { name: 'sombre', fontSize: 16 };
localStorage.setItem('theme', JSON.stringify(theme));

const raw = localStorage.getItem('theme'); // null si la clé n'existe pas
const saved = raw ? JSON.parse(raw) : null;

localStorage.removeItem('theme');
```

```ts
// src/app/lang-cookie.ts (extrait)
// Cookie : valeur encodée, durée d'un jour
document.cookie = `lang=${encodeURIComponent('fr')}; Max-Age=86400; Path=/; SameSite=Lax`;
console.log(document.cookie); // « lang=fr; … »
```

Pour relier Web Storage au service de 7.4, le signal lit sa valeur initiale dans `localStorage`. La méthode qui le modifie écrit ensuite la nouvelle valeur.

```ts
// src/app/saved-theme.ts
import { Service, signal } from '@angular/core';

@Service()
export class SavedTheme {
  private readonly _name = signal(localStorage.getItem('theme-name') ?? 'clair');
  readonly name = this._name.asReadonly();

  change(name: string): void {
    this._name.set(name);
    localStorage.setItem('theme-name', name);
  }
}
```

Ces API n'existent pas côté serveur : `localStorage` et `document.cookie` y sont indisponibles (voir le [chapitre 13](13-ssr-hydratation.md)).

**À retenir**

- `localStorage` persiste ; `sessionStorage` dure le temps de la session ; les deux sont propres à l'origine.
- Les valeurs sont du texte : `JSON.stringify()` et `JSON.parse()` pour les objets.
- Ne stockez jamais de secret dans Web Storage.
- Un cookie voyage vers le serveur à chaque requête ; `HttpOnly` et `Secure` le protègent.

**Piège fréquent** — Lire `getItem()` sans tester `null`. TypeScript refuse `JSON.parse()` sur une valeur `string | null`, puis lire une propriété de `null` lève une erreur. Prévoyez aussi des erreurs d'écriture (quota, navigation privée).

📖 Documentation officielle : [Web Storage API (MDN)](https://developer.mozilla.org/fr/docs/Web/API/Web_Storage_API) · [Web Storage API, en anglais (MDN)](https://developer.mozilla.org/en-US/docs/Web/API/Web_Storage_API) · [XSS (MDN)](https://developer.mozilla.org/en-US/docs/Web/Security/Attacks/XSS) · [Cookies HTTP (MDN)](https://developer.mozilla.org/fr/docs/Web/HTTP/Guides/Cookies) · [document.cookie (MDN)](https://developer.mozilla.org/fr/docs/Web/API/Document/cookie)

## 7.6 Providers (avancé)

**Définition** — Un provider est une recette qui indique à Angular comment créer la valeur associée à un identifiant (un token). Il se compose d'une clé `provide` et d'une clé qui décrit la création.

Les services `@Service()` sont fournis automatiquement. Le tableau `providers` sert à les fournir à la main, ou à remplacer une implémentation.

- `useClass` : associe l'identifiant à une autre classe.
- `useValue` : fournit une valeur statique (texte, objet de configuration).
- `useFactory` : appelle une fonction pour produire la valeur ; `deps` liste ses dépendances.
- `useExisting` : crée un alias vers un provider déjà enregistré, sans nouvelle instance.

Une interface TypeScript n'existe pas à l'exécution : on ne peut pas s'en servir d'identifiant. On utilise alors un `InjectionToken`. Angular identifie un token par sa référence d'objet, pas par sa description.

Un `providers` placé dans un composant crée une instance dédiée à ce composant et à ses enfants, détruite avec lui. Cela marche même pour un service fourni à la racine.

**Exemple**

```ts
// src/app/api-config.ts
import { InjectionToken } from '@angular/core';

export interface ApiConfig {
  apiUrl: string;
}

export const API_CONFIG = new InjectionToken<ApiConfig>('api.config');
```

```ts
// src/app/app.config.ts
import { ApplicationConfig } from '@angular/core';
import { API_CONFIG } from './api-config';

export const appConfig: ApplicationConfig = {
  providers: [{ provide: API_CONFIG, useValue: { apiUrl: '/api' } }],
};
```

```ts
// src/app/cart-panel/cart-panel.ts
import { Component, inject } from '@angular/core';
import { CartState } from '../cart-state';

@Component({
  selector: 'app-cart-panel',
  providers: [CartState], // instance propre à ce composant
  template: `<p>{{ state.count() }} article(s)</p>`,
})
export class CartPanel {
  protected readonly state = inject(CartState);
}
```

Ici, `CartPanel` reçoit sa propre instance de `CartState`, distincte de celle de la racine.

**À retenir**

- Les quatre clés : `useClass`, `useValue`, `useFactory`, `useExisting`.
- `InjectionToken` identifie une valeur qui n'est pas une classe.
- Un `providers` de composant crée une instance dédiée.
- `multi: true` permet à plusieurs providers de contribuer à un même token (on obtient un tableau).

**Piège fréquent** — Confondre `useClass` et `useExisting` : le premier crée une instance distincte, le second réutilise l'instance existante.

📖 Documentation officielle : [Defining dependency providers](https://angular.dev/guide/di/defining-dependency-providers)

## 7.7 Injection context et injecteurs hiérarchiques (avancé)

**Définition** — Le contexte d'injection (injection context) est l'état dans lequel Angular autorise `inject()`. Les injecteurs hiérarchiques décrivent où Angular cherche un provider.

### Où appeler `inject()`

D'après la documentation, `inject()` fonctionne :

- dans le constructeur et les initialiseurs de champ d'une classe créée par l'injection (composant, directive, service) ;
- dans la fabrique d'un provider (`useFactory`) ou d'un `InjectionToken` ;
- dans une fonction appelée depuis un tel contexte, comme un guard de route.

Ailleurs, vous obtenez l'erreur NG0203. Si vous disposez d'un injecteur, `runInInjectionContext()` exécute une fonction dans un contexte d'injection. `assertInInjectionContext()` produit un message d'erreur plus clair dans vos fonctions utilitaires.

### Les deux hiérarchies

- **EnvironmentInjector** : configuré par `@Service()` ou par `providers` dans `ApplicationConfig`. Au-dessus de l'injecteur racine se trouvent l'injecteur de plateforme, puis le `NullInjector`, sommet de l'arbre. S'il est atteint, il lève une erreur, ou renvoie `null` avec `optional: true`.
- **ElementInjector** : créé implicitement pour chaque élément du DOM ; il reste vide sauf si un composant ou une directive déclare `providers` ou `viewProviders`.

Ordre de résolution : Angular cherche d'abord dans les ElementInjector, en remontant l'arbre des composants. Puis il consulte les EnvironmentInjector. Sans résultat, c'est une erreur ; le premier provider trouvé l'emporte.

`inject()` accepte des options : `optional` (renvoie `null` si absent), `self`, `skipSelf` et `host`.

**Exemple**

```ts
// src/app/task-runner.ts
import { EnvironmentInjector, Service, inject, runInInjectionContext } from '@angular/core';
import { Logger } from './logger';

@Service()
export class TaskRunner {
  private readonly injector = inject(EnvironmentInjector);

  run(): void {
    // Hors contexte d'injection : on en recrée un.
    runInInjectionContext(this.injector, () => {
      inject(Logger).log('Tâche exécutée');
    });
  }
}
```

**À retenir**

- `inject()` n'est permis que dans un contexte d'injection (NG0203 sinon).
- `runInInjectionContext()` en crée un à partir d'un injecteur.
- Résolution : ElementInjector d'abord, puis EnvironmentInjector.
- `optional`, `self`, `skipSelf`, `host` ajustent la recherche.

**Piège fréquent** — Appeler `inject()` dans un gestionnaire de clic ou dans `ngOnInit()` : à ce moment, le contexte n'existe plus. Injectez dans un champ, puis utilisez la valeur dans la méthode.

📖 Documentation officielle : [Injection context](https://angular.dev/guide/di/dependency-injection-context) · [Hierarchical injectors](https://angular.dev/guide/di/hierarchical-dependency-injection) · [API inject](https://angular.dev/api/core/inject)

## 7.8 Injection asynchrone avec `injectAsync()` (avancé)

**Définition** — `injectAsync()` charge un service à la demande : son code est placé dans un fichier JavaScript séparé (un chunk). Ce fichier est téléchargé à la première utilisation.

La fonction vient de `@angular/core`. Vous lui passez une fonction qui renvoie un `import()` dynamique. Elle renvoie une fonction qui, une fois appelée, donne une promesse de l'instance.

Le service doit être fourni automatiquement : `@Service()` ou `@Injectable({ providedIn: 'root' })`. Sinon, Angular ne peut pas le construire après chargement.

Le premier appel déclenche l'`import()`. Les appels suivants réutilisent la même promesse : le chunk n'est téléchargé qu'une fois. Le service reste un singleton et peut injecter d'autres services.

Une option `prefetch` démarre le téléchargement plus tôt. Elle attend une fonction qui renvoie une promesse ; `onIdle`, fournie par Angular, attend que le navigateur soit inactif.

**Exemple**

```ts
// src/app/report/report.ts
import { Component, injectAsync, onIdle } from '@angular/core';

@Component({
  selector: 'app-report',
  template: `<button (click)="export()">Exporter</button>`,
})
export class Report {
  private readonly exporter = injectAsync(
    () => import('../report-exporter').then((m) => m.ReportExporter),
    { prefetch: onIdle },
  );

  protected async export(): Promise<void> {
    const exporter = await this.exporter();
    exporter.export();
  }
}
```

Si le fichier exporte la classe par défaut (`export default class`), `injectAsync(() => import('../report-exporter'))` suffit.

**À retenir**

- `injectAsync()` s'importe de `@angular/core` et est stable depuis la v22.0.
- Le service doit être auto-fourni (`@Service()` ou `providedIn: 'root'`).
- Il retourne une fonction qui donne une promesse de l'instance.
- `prefetch` (par exemple `onIdle`) anticipe le téléchargement.

**Piège fréquent** — Importer aussi le service de façon statique ailleurs : le code revient alors dans le bundle principal. Le chargement différé ne sert plus à rien.

📖 Documentation officielle : [Lazy loading services](https://angular.dev/guide/di/lazy-loading-services) · [API injectAsync](https://angular.dev/api/core/injectAsync)

## Récapitulatif

| Notion | En bref |
|---|---|
| Service | Classe qui porte logique et état, indépendante des templates. |
| `@Service()` | Service fourni à la racine, un seul exemplaire, `inject()` uniquement. |
| `inject()` | Récupère un service dans un contexte d'injection, en général un initialiseur de champ. |
| `@Injectable` | Décorateur historique : constructeur, clés `use…`, autres portées. |
| État partagé | Signal privé, exposé par `asReadonly()` ou `computed()`. |
| Web Storage | Texte par origine ; `localStorage` persiste, `sessionStorage` dure la session. |
| Cookie | Envoyé au serveur à chaque requête ; attributs `Secure`, `HttpOnly`, `SameSite`. |
| Provider | Recette de création : `useClass`, `useValue`, `useFactory`, `useExisting`. |
| `InjectionToken` | Identifiant pour une valeur qui n'est pas une classe. |
| Contexte d'injection | Zone où `inject()` est permis ; `runInInjectionContext()` en crée un. |
| `injectAsync()` | Charge un service à la demande, avec `prefetch` possible. |

## Pour aller plus loin

- [Dependency injection](https://angular.dev/guide/di) : la vue d'ensemble et les pages liées.
- [Lazy loading services](https://angular.dev/guide/di/lazy-loading-services) : le chargement différé des services avec `injectAsync()`.
- [Injection API inject](https://angular.dev/api/core/inject) : signatures et options de `inject()`.
- [Cookies HTTP (MDN)](https://developer.mozilla.org/fr/docs/Web/HTTP/Guides/Cookies) : attributs et sécurité des cookies.
