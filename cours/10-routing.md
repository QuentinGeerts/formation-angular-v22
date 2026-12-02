# 10. Routing

> **Objectifs** : à la fin de ce chapitre, vous savez déclarer des routes, les afficher, naviguer entre elles, lire leur état, charger du code et des données à la demande et protéger l'accès aux pages.
>
> **Prérequis** : chapitres 7 à 9.

## Sommaire

- [10.1 Définir les routes](#101-définir-les-routes)
- [10.2 Afficher les routes avec `<router-outlet>`](#102-afficher-les-routes-avec-router-outlet)
- [10.3 Naviguer](#103-naviguer)
- [10.4 Lire l'état de la route](#104-lire-létat-de-la-route)
- [10.5 Redirections et page 404](#105-redirections-et-page-404)
- [10.6 Lazy loading](#106-lazy-loading)
- [10.7 Guards](#107-guards)
- [10.8 Resolvers](#108-resolvers)
- [10.9 Data fetching avec les resources](#109-data-fetching-avec-les-resources)

## 10.1 Définir les routes

**Définition** — Une route associe un chemin d'URL à un composant. L'ensemble des routes d'une application forme un tableau de type `Routes`, déclaré au démarrage avec `provideRouter()`.

Dans un projet créé par la CLI, les routes se trouvent dans `src/app/app.routes.ts`. Chaque objet de route porte au minimum un `path` et un `component`. La propriété `title` fixe le titre de la page à chaque activation de la route ; la documentation précise qu'il est nécessaire pour l'accessibilité.

Un chemin peut contenir un **paramètre**, préfixé par deux-points : `'product/:id'`. Le nom commence par une lettre. Angular utilise la **première route qui correspond** : placez donc `'products/new'` avant `'products/:id'`.

**Exemple**

```ts
// src/app/app.routes.ts
import { Routes } from '@angular/router';
import { Home } from './home/home';
import { ProductDetail } from './product-detail/product-detail';

export const routes: Routes = [
  { path: '', component: Home, title: 'Accueil' },
  { path: 'product/:id', component: ProductDetail, title: 'Produit' },
];
```

```ts
// src/app/app.config.ts
import { ApplicationConfig } from '@angular/core';
import { provideRouter } from '@angular/router';
import { routes } from './app.routes';

export const appConfig: ApplicationConfig = {
  providers: [provideRouter(routes)],
};
```

**À retenir**

- `Routes` est un tableau d'objets avec `path`, `component`, `title`, etc.
- `provideRouter(routes)` enregistre les routes dans `app.config.ts`.
- `:id` déclare un paramètre de route.
- Le premier chemin qui correspond l'emporte : l'ordre compte.

**Piège fréquent** — Oublier `provideRouter(routes)` dans `app.config.ts` : les routes sont écrites, mais le routeur n'est jamais configuré.

📖 Documentation officielle : [Define routes](https://angular.dev/guide/routing/define-routes)

## 10.2 Afficher les routes avec `<router-outlet>`

**Définition** — `<router-outlet>` est l'emplacement du template où le routeur affiche le composant de la route active.

`RouterOutlet` est une directive de `@angular/router` : importez-la dans le composant qui l'héberge, en général le composant racine. Angular insère le composant routé juste après l'élément `<router-outlet>`, qui reste dans le DOM.

Les **routes enfants** permettent de ne changer qu'une partie de la page. Déclarez-les dans le tableau `children` de la route parente. Le composant parent doit contenir son propre `<router-outlet />`, où s'affichent les enfants.

Une page peut aussi avoir des outlets nommés (`<router-outlet name="…" />`), liés à la propriété `outlet` d'une route. Ce cas reste rare.

**Exemple**

```ts
// src/app/app.ts
import { Component } from '@angular/core';
import { RouterOutlet } from '@angular/router';

@Component({
  selector: 'app-root',
  imports: [RouterOutlet],
  template: `
    <header>Ma boutique</header>
    <router-outlet />
  `,
})
export class App {}
```

```ts
// src/app/app.routes.ts (extrait : routes enfants)
export const routes: Routes = [
  {
    path: 'settings',
    component: Settings, // son template contient <router-outlet />
    children: [
      { path: 'profile', component: Profile },
      { path: 'security', component: Security },
    ],
  },
];
```

**À retenir**

- Sans `<router-outlet />`, aucune route ne s'affiche.
- Importez `RouterOutlet` dans le composant qui contient l'outlet.
- `children` déclare des routes imbriquées ; le parent a besoin de son propre outlet.

**Piège fréquent** — Définir des `children` sans placer de `<router-outlet />` dans le composant parent : les enfants n'ont alors aucun emplacement d'affichage.

📖 Documentation officielle : [Show routes with outlets](https://angular.dev/guide/routing/show-routes-with-outlets) · [Define routes](https://angular.dev/guide/routing/define-routes)

## 10.3 Naviguer

**Définition** — On navigue de deux façons. Dans le template, la directive `routerLink` est déclarative. Dans le code, on appelle `navigate()` ou `navigateByUrl()` du service `Router`.

`routerLink` se pose sur des éléments `<a>`. Une chaîne (`routerLink="/about"`) ou un tableau (`[routerLink]="['/product', id]"`) définit le chemin ; préférez le tableau pour les valeurs dynamiques.

Un chemin sans `/` initial est relatif à la route du composant qui contient le lien ; avec `/`, il part de la racine. `[queryParams]` ajoute des paramètres de requête.

`routerLinkActive` ajoute une classe CSS tant que le lien correspond à l'URL active. Par défaut, la correspondance est partielle : `/user` reste actif sur `/user/bob`. Avec `[routerLinkActiveOptions]="{ exact: true }"`, seule l'URL exacte compte.

`router.navigate()` prend un tableau de segments et des options (`queryParams`, `relativeTo`). `router.navigateByUrl()` prend une URL complète sous forme de chaîne.

**Exemple**

```ts
// src/app/nav/nav.ts
import { Component, inject } from '@angular/core';
import { Router, RouterLink, RouterLinkActive } from '@angular/router';

@Component({
  selector: 'app-nav',
  imports: [RouterLink, RouterLinkActive],
  template: `
    <a routerLink="/" routerLinkActive="active" [routerLinkActiveOptions]="{ exact: true }">Accueil</a>
    <a [routerLink]="['/product', 42]" routerLinkActive="active">Produit 42</a>
    <button (click)="goToSearch()">Rechercher</button>
  `,
  styles: `.active { font-weight: bold; }`,
})
export class Nav {
  private readonly router = inject(Router);

  protected goToSearch(): void {
    this.router.navigate(['/search'], { queryParams: { q: 'angular' } });
    // Équivalent : this.router.navigateByUrl('/search?q=angular');
  }
}
```

**À retenir**

- `routerLink` pour les liens du template, `Router` pour la navigation depuis le code.
- N'utilisez pas `href` pour la navigation interne : la page serait rechargée.
- `routerLinkActive` applique une classe sur le lien actif ; `exact: true` impose une correspondance exacte.
- Avec `relativeTo`, ne commencez pas le premier segment par `/`.

**Piège fréquent** — Mettre `routerLinkActive` sur le lien `/` sans `exact: true` : il reste actif partout, car toute URL commence par `/`.

📖 Documentation officielle : [Navigate to routes](https://angular.dev/guide/routing/navigate-to-routes) · [API RouterLinkActive](https://angular.dev/api/router/RouterLinkActive)

## 10.4 Lire l'état de la route

**Définition** — L'état de la route regroupe ses paramètres (`:id`), ses paramètres de requête (`?sort=asc`) et ses données. On le lit avec `ActivatedRoute`, ou directement dans des `input()` grâce à `withComponentInputBinding()`.

**Avec `ActivatedRoute`.** Le service fournit `params`, `queryParams`, `data` et `url` sous forme d'Observables (chapitre 8), et `snapshot` pour une photo à un instant donné. Le snapshot ne se met pas à jour si le composant est réutilisé : préférez les Observables quand le paramètre peut changer.

**Avec les inputs.** `withComponentInputBinding()` lie quatre sources aux `input()` du même nom : paramètres de chemin, paramètres de requête, données statiques et données de resolvers.

Un input sans valeur correspondante reçoit `undefined`, même s'il a une valeur par défaut. Prévoyez donc un repli à la lecture (`sort() ?? 'asc'`) ou une `transform`.

Les deux approches coexistent : c'est un choix d'équipe, mais les inputs s'intègrent bien aux signaux.

**Exemple**

```ts
// src/app/app.config.ts (extrait)
import { provideRouter, withComponentInputBinding } from '@angular/router';

export const appConfig: ApplicationConfig = {
  providers: [provideRouter(routes, withComponentInputBinding())],
};
```

```ts
// src/app/product-detail/product-detail.ts
import { Component, inject, input, signal } from '@angular/core';
import { ActivatedRoute } from '@angular/router';

@Component({
  selector: 'app-product-detail',
  template: `<p>Produit {{ id() }}, tri : {{ sort() ?? 'aucun' }} ({{ idFromRoute() }})</p>`,
})
export class ProductDetail {
  // Lié au paramètre de chemin :id et au paramètre ?sort=
  readonly id = input.required<string>();
  readonly sort = input<string>();

  // Alternative avec ActivatedRoute
  private readonly route = inject(ActivatedRoute);
  protected readonly idFromRoute = signal('');

  constructor() {
    this.route.params.subscribe((params) => this.idFromRoute.set(params['id']));
  }
}
```

**À retenir**

- `ActivatedRoute` expose `params`, `queryParams`, `data` et `snapshot`.
- Les paramètres lus sont des chaînes de caractères.
- `withComponentInputBinding()` relie les paramètres aux `input()` du composant routé.
- Les données d'un resolver prennent le pas sur les autres sources de même nom.

**Piège fréquent** — Lire `snapshot.params` dans un composant réutilisé quand seul le paramètre change : la valeur reste celle de la première navigation.

📖 Documentation officielle : [Read route state](https://angular.dev/guide/routing/read-route-state) · [API withComponentInputBinding](https://angular.dev/api/router/withComponentInputBinding)

## 10.5 Redirections et page 404

**Définition** — Une redirection (`redirectTo`) envoie l'utilisateur d'un chemin vers un autre. Une route joker (`'**'`) capte toute URL qu'aucune autre route ne reconnaît ; elle sert de page 404.

`redirectTo` accepte une chaîne, et les paramètres sont conservés : `legacy-user/:id` peut rediriger vers `users/:id`.

`pathMatch` règle la correspondance. Avec `'prefix'` (la valeur par défaut des redirections), seul le début de l'URL doit correspondre ; avec `'full'`, toute l'URL doit correspondre. Pour rediriger la racine, `pathMatch: 'full'` est indispensable, sinon toutes les URL seraient redirigées.

La route `'**'` se place **en dernier**, puisque la première correspondance l'emporte. Associez-la à un composant qui affiche un message « page introuvable ».

**Exemple**

```ts
// src/app/app.routes.ts
import { Routes } from '@angular/router';
import { Blog } from './blog/blog';
import { Dashboard } from './dashboard/dashboard';
import { NotFound } from './not-found/not-found';

export const routes: Routes = [
  { path: '', redirectTo: '/dashboard', pathMatch: 'full' },
  { path: 'dashboard', component: Dashboard, title: 'Tableau de bord' },
  { path: 'blog', component: Blog },
  { path: 'articles', redirectTo: '/blog' },
  { path: '**', component: NotFound, title: 'Page introuvable' },
];
```

**À retenir**

- `redirectTo` redirige vers un autre chemin ; les paramètres sont repris.
- `pathMatch: 'full'` est obligatoire pour rediriger le chemin vide.
- `'**'` va toujours en dernier.
- `redirectTo` peut aussi être une fonction, qui renvoie une chaîne ou un `UrlTree` (une URL sous forme d'objet, obtenue avec `router.parseUrl()`).

**Piège fréquent** — Écrire `{ path: '', redirectTo: '/dashboard' }` sans `pathMatch: 'full'` : le chemin vide préfixe toutes les URL, donc tout est redirigé.

📖 Documentation officielle : [Redirecting routes](https://angular.dev/guide/routing/redirecting-routes) · [Define routes](https://angular.dev/guide/routing/define-routes)

## 10.6 Lazy loading

**Définition** — Le lazy loading (chargement différé) télécharge le code d'une route seulement quand l'utilisateur la visite, au lieu de l'inclure dans le paquet initial.

Deux propriétés de route le permettent : `loadComponent` charge un composant isolé, `loadChildren` charge tout un fichier de routes pendant la correspondance.

Chacune reçoit une fonction qui renvoie une promesse, en général un `import()` dynamique. Le bundler découpe alors le code en fichiers séparés.

Si le fichier chargé a un **export par défaut** (`export default class …` ou `export default [...]`), le `import()` suffit, sans `.then()`. Le routeur exécute ces fonctions dans le contexte d'injection (injection context) de la route : `inject()` y est utilisable.

Le **préchargement** télécharge ces fichiers en arrière-plan après le démarrage. On l'active avec `withPreloading(PreloadAllModules)` dans `provideRouter`.

**Exemple**

```ts
// src/app/app.routes.ts
import { Routes } from '@angular/router';

export const routes: Routes = [
  // login.ts doit contenir : export default class Login { … }
  { path: 'login', loadComponent: () => import('./login/login') },
  // Avec un export nommé : () => import('./login/login').then((m) => m.Login)
  { path: 'admin', loadChildren: () => import('./admin/admin.routes') },
];
```

```ts
// src/app/admin/admin.routes.ts
import { Routes } from '@angular/router';
import { AdminHome } from './admin-home';

export default [{ path: '', component: AdminHome }] satisfies Routes;
```

```ts
// src/app/app.config.ts (extrait : préchargement)
import { provideRouter, withPreloading, PreloadAllModules } from '@angular/router';

providers: [provideRouter(routes, withPreloading(PreloadAllModules))],
```

**À retenir**

- `loadComponent` charge un composant ; `loadChildren` charge un ensemble de routes.
- Avec un export par défaut, `() => import('./chemin')` suffit.
- Le code chargé à la demande réduit le paquet initial.
- Le préchargement se règle avec `withPreloading()`.

**Piège fréquent** — Importer statiquement (`import { Admin } from …`) un composant chargé en lazy : le bundler le garde dans le paquet initial.

📖 Documentation officielle : [Route loading strategies](https://angular.dev/guide/routing/loading-strategies) · [API withPreloading](https://angular.dev/api/router/withPreloading) · [API LoadChildrenCallback](https://angular.dev/api/router/LoadChildrenCallback)

## 10.7 Guards

**Définition** — Un guard est une fonction exécutée par le routeur. Elle autorise ou refuse une étape de navigation : entrer sur une route, la quitter ou la faire correspondre.

Les guards récupèrent leurs services avec `inject()`. Leur résultat est un `boolean`, un `UrlTree` ou un `RedirectCommand`, ou une `Promise` / un `Observable` de ces valeurs.

Un `UrlTree` est une URL sous forme d'objet, obtenue avec `router.parseUrl()`. Un `RedirectCommand` enveloppe un `UrlTree` et des options de navigation.

Pour rediriger, renvoyez l'un des deux, plutôt que `false` suivi d'un `navigate()`.

| Type | Rôle |
|---|---|
| `CanActivateFn` | Autorise l'accès à une route. |
| `CanActivateChildFn` | Protège les routes enfants ; s'exécute à chaque niveau enfant. |
| `CanDeactivateFn<T>` | Autorise la sortie de la route (modifications non enregistrées). Reçoit le composant. |
| `CanMatchFn` | Décide si la route correspond. Renvoyer `false` fait essayer les autres routes, sans bloquer. |

**Exemple**

```ts
// src/app/auth-guard.ts
import { inject } from '@angular/core';
import { CanActivateFn, Router } from '@angular/router';
import { Auth } from './auth';

export const authGuard: CanActivateFn = (route, state) => {
  const auth = inject(Auth);
  const router = inject(Router);
  return auth.getToken() ? true : router.parseUrl('/login');
};
```

```ts
// src/app/app.routes.ts (extrait)
{ path: 'account', component: Account, canActivate: [authGuard] },
```

**À retenir**

- Un guard est une fonction typée (`CanActivateFn`…) qui utilise `inject()`.
- Il renvoie un booléen, un `UrlTree` ou un `RedirectCommand`.
- `canMatch` essaie une autre route, `canActivate` bloque la navigation.
- Un guard côté client n'est pas une sécurité : contrôlez les droits aussi côté serveur.

**Piège fréquent** — Un `Observable` qui se termine sans émettre provoque une `EmptyError`. Ajoutez `defaultIfEmpty(false)` si ce cas est possible.

📖 Documentation officielle : [Control route access with guards](https://angular.dev/guide/routing/route-guards)

## 10.8 Resolvers

**Définition** — Un resolver est une fonction de type `ResolveFn` qui charge des données avant l'activation d'une route. Le composant s'affiche seulement quand les données sont prêtes.

On le déclare dans la clé `resolve` de la route : le nom choisi devient le nom de la donnée. Dans le composant, deux lectures sont possibles. Vous pouvez convertir `ActivatedRoute.data` en signal avec `toSignal` (voir le [chapitre 12](12-rxjs-interoperabilite.md)), ou, avec `withComponentInputBinding()` (section 10.4), recevoir la donnée dans un `input()`.

**Un resolver retarde la navigation.** Tant qu'il n'est pas terminé, l'ancienne page reste affichée. Affichez un indicateur de chargement à partir de `router.currentNavigation()`.

Pour les routes imbriquées, les resolvers s'exécutent du parent à l'enfant, ce qui peut créer une cascade de requêtes. Les erreurs se traitent avec `withNavigationErrorHandler`, ou en renvoyant un `RedirectCommand` depuis le resolver.

**Exemple**

```ts
// src/app/product-detail/product-resolver.ts
import { inject } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { ResolveFn } from '@angular/router';
import { Product } from '../products/product-api';

export const productResolver: ResolveFn<Product> = (route) =>
  inject(HttpClient).get<Product>(`/api/products/${route.paramMap.get('id')}`);
```

```ts
// src/app/app.routes.ts (extrait)
{ path: 'product/:id', component: ProductDetail, resolve: { product: productResolver } },
```

```ts
// src/app/product-detail/product-detail.ts (extrait)
// import { Product } from '../products/product-api';
readonly product = input.required<Product>();
```

**À retenir**

- `resolve: { product: productResolver }` charge une donnée avant l'activation.
- La donnée arrive dans `ActivatedRoute.data` ou dans un `input()` du même nom.
- La navigation attend la fin du resolver.
- Pour une application à base de signaux, la documentation propose les route resources (section 10.9).

**Piège fréquent** — Un resolver lent donne l'impression que l'application est figée : aucun écran de transition n'apparaît sans indicateur de chargement.

📖 Documentation officielle : [Route data resolvers](https://angular.dev/guide/routing/data-resolvers)

## 10.9 Data fetching avec les resources

**Définition** — Une resource (chapitre 9) liée à la route charge les données à partir de ses paramètres. Déclarée dans le composant, elle laisse la page s'afficher et gère l'attente dans le template.

**Approche simple, avec `httpResource`.** Avec `withComponentInputBinding()`, le paramètre de route arrive dans un `input()`. Une `httpResource` (chapitre 8) lit ce signal : à chaque changement de paramètre, elle envoie une nouvelle requête et annule la précédente.

**Route resources.** Une page dédiée, « Data fetching with resources », décrit une clé `resources` sur la route, activée par `withRouterResources()` (avec `withComponentInputBinding()`). Les resources de toute la hiérarchie de routes s'exécutent en parallèle, alors que les resolvers s'exécutent l'un après l'autre.

**Par défaut, une route resource bloque la navigation** : le routeur attend le chargement, puis lie la valeur à un `input()`. Avec `nonBlocking()`, la route s'active aussitôt et le composant reçoit la `Resource` complète (`isLoading()`, `error()`, `hasValue()`). La page signale que cette fonctionnalité est en **developer preview** : son API peut évoluer.

Après l'exemple, un premier extrait active les route resources ; un second déclare une resource bloquante, puis une resource non bloquante.

**Exemple**

```ts
// src/app/product-detail/product-detail.ts
import { Component, input } from '@angular/core';
import { httpResource } from '@angular/common/http';
import { Product } from '../products/product-api';

@Component({
  selector: 'app-product-detail',
  template: `
    @if (product.hasValue()) {
      <h1>{{ product.value().name }}</h1>
    } @else if (product.error()) {
      <p>Produit introuvable.</p>
    } @else if (product.isLoading()) {
      <p>Chargement…</p>
    }
  `,
})
export class ProductDetail {
  // Paramètre de chemin :id lié par withComponentInputBinding()
  readonly id = input.required<string>();

  protected readonly product = httpResource<Product>(() => `/api/products/${this.id()}`);
}
```

```ts
// src/app/app.config.ts (extrait : route resources, developer preview)
import { provideRouter, withComponentInputBinding, withRouterResources } from '@angular/router';

providers: [provideRouter(routes, withComponentInputBinding(), withRouterResources())],
```

```ts
// src/app/app.routes.ts (extrait)
import { resource } from '@angular/core';
import { Routes, nonBlocking } from '@angular/router';

{
  path: 'user/:id',
  component: UserProfile,
  resources: (ctx) => ({
    user: resource({
      params: () => ctx.params()['id'],
      loader: ({ params: id, abortSignal }) =>
        fetch(`/api/users/${id}`, { signal: abortSignal }).then((r) => r.json()),
    }), // bloquante : le composant reçoit la valeur
    stats: nonBlocking(
      resource({ loader: ({ abortSignal }) => fetch('/api/stats', { signal: abortSignal }).then((r) => r.json()) }),
    ),
  }),
},
```

**À retenir**

- Une resource nourrie par un `input()` de route recharge les données quand le paramètre change.
- Déclarée dans le composant, elle n'empêche pas l'affichage de la page ; une route resource bloque la navigation, sauf avec `nonBlocking()`.
- Les route resources (`withRouterResources()`) sont en developer preview.
- Dans un loader, lancez un `RedirectCommand` pour rediriger (par exemple vers `/login`).

**Piège fréquent** — Lire `product.value()` sans tester `hasValue()` : en cas d'erreur, la lecture de `value()` lève une exception.

📖 Documentation officielle : [Data fetching with resources](https://angular.dev/guide/routing/data-fetching-with-resources) · [Read route state](https://angular.dev/guide/routing/read-route-state) · [Reactive data fetching with httpResource](https://angular.dev/guide/http/http-resource)

## Récapitulatif

| Notion | En bref |
|---|---|
| `Routes` et `provideRouter()` | Tableau de routes, enregistré dans `app.config.ts`. |
| `<router-outlet />` | Emplacement d'affichage de la route active. |
| `children` | Routes imbriquées, avec un outlet dans le parent. |
| `routerLink` et `routerLinkActive` | Navigation déclarative et classe sur le lien actif. |
| `Router.navigate()` | Navigation par code ; `navigateByUrl()` prend une URL complète. |
| `ActivatedRoute` | Lit paramètres, query params et données. |
| `withComponentInputBinding()` | Lie les paramètres de route aux `input()`. |
| `redirectTo` et `'**'` | Redirige ; la route joker, en dernier, sert de page 404. |
| `loadComponent`, `loadChildren` | Chargement différé du code d'une route. |
| Guards | Fonctions `CanActivateFn`, `CanDeactivateFn`, `CanMatchFn`… |
| `ResolveFn` | Charge des données avant l'activation, et retarde la navigation. |
| Route resources | Resources déclarées dans la route ; bloquantes par défaut, `nonBlocking()` pour ne pas bloquer (developer preview). |

## Pour aller plus loin

- [Routing, vue d'ensemble](https://angular.dev/guide/routing) : toutes les pages du guide de routing.
- [Lifecycle and events](https://angular.dev/guide/routing/lifecycle-and-events) : événements du routeur au fil d'une navigation.
- [Testing routing and navigation](https://angular.dev/guide/routing/testing) : tester les routes (voir le chapitre 14).
- [Other routing tasks](https://angular.dev/guide/routing/common-router-tasks) : tâches courantes complémentaires.
