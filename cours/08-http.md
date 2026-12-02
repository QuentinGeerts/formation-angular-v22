# 8. HTTP

> **Objectifs** : à la fin de ce chapitre, vous savez configurer HttpClient et comprendre les Observables de base. Vous savez aussi envoyer des requêtes typées, lire des données avec `httpResource` et écrire un interceptor.
>
> **Prérequis** : chapitre 7.

## Sommaire

- [8.1 Configurer HttpClient](#81-configurer-httpclient)
- [8.2 Introduction aux Observables](#82-introduction-aux-observables)
- [8.3 Les requêtes HTTP](#83-les-requêtes-http)
- [8.4 Lecture réactive avec `httpResource`](#84-lecture-réactive-avec-httpresource)
- [8.5 Interceptors](#85-interceptors)

## 8.1 Configurer HttpClient

**Définition** — `HttpClient` est le service d'Angular qui envoie des requêtes HTTP vers un serveur. Depuis la v21, il s'injecte partout sans configuration ; `provideHttpClient()` sert à configurer ses fonctionnalités optionnelles.

Le fichier `app.config.ts` regroupe les providers globaux (chapitre 2). C'est là que vous appelez `provideHttpClient()` quand vous avez besoin d'une fonctionnalité optionnelle. Elle se passe en argument : `withInterceptors(...)` pour les interceptors (voir 8.5), `withXhr()` pour le moteur XMLHttpRequest.

Le client s'appuie sur l'API `fetch` du navigateur par défaut. Une limite : `fetch` ne fournit pas d'événements de progression d'envoi (upload).

Pour revenir à `XMLHttpRequest`, ajoutez `withXhr()`. L'usage de XHR côté serveur (SSR) est déprécié et prévu pour être retiré en Angular 23. Dans du code des versions 17 à 20, vous croiserez `withFetch()` : il est déprécié, car Fetch est déjà le moteur par défaut.

**Exemple**

```ts
// src/app/products/product-reader.ts
import { Service, inject } from '@angular/core';
import { HttpClient } from '@angular/common/http';

// Aucun provideHttpClient() n'est nécessaire pour injecter HttpClient.
@Service()
export class ProductReader {
  private readonly http = inject(HttpClient);
}
```

```ts
// src/app/app.config.ts (configuration facultative : XMLHttpRequest)
import { ApplicationConfig } from '@angular/core';
import { provideHttpClient, withXhr } from '@angular/common/http';

export const appConfig: ApplicationConfig = {
  providers: [provideHttpClient(withXhr())],
};
```

Ensuite, n'importe quelle classe injecte `HttpClient` avec `inject(HttpClient)`.

**Avant (ancienne syntaxe)** — le module `HttpClientModule`. La documentation indique que son équivalent est `provideHttpClient(withInterceptorsFromDi(), withXhr())`.

**À retenir**

- `HttpClient` s'injecte sans configuration depuis la v21.
- `provideHttpClient(...)` n'est utile que pour configurer HttpClient (dans `app.config.ts`).
- Fetch est le moteur par défaut en v22 ; `withXhr()` rétablit XMLHttpRequest.
- `withFetch()` est déprécié : Fetch est déjà le moteur par défaut.
- Les interceptors se déclarent comme fonctionnalité de `provideHttpClient()`.

**Piège fréquent** — Écrire un interceptor sans l'enregistrer avec `withInterceptors([...])` : il n'est jamais appelé.

📖 Documentation officielle : [Setting up HttpClient](https://angular.dev/guide/http/setup) · [Angular HTTP](https://angular.dev/guide/http)

## 8.2 Introduction aux Observables

**Définition** — Un Observable est un objet qui représente un flux de valeurs arrivant au fil du temps. On s'y abonne avec `subscribe()` pour recevoir ces valeurs.

Pensez à une commande au restaurant : rien n'est cuisiné avant la commande, et chaque commande lance une nouvelle préparation. Un Observable peut émettre une valeur, plusieurs, ou aucune, puis se terminer ou échouer.

Les Observables de `HttpClient` sont dits « froids » : aucune requête n'est envoyée avant l'abonnement, et chaque abonnement envoie une nouvelle requête. Pour une requête de modification (`post`, `put`…), oubliez `subscribe()` et rien ne part.

Se désabonner annule la requête en cours. Une requête HTTP émet une réponse puis se termine d'elle-même : le désabonnement est surtout utile si le composant disparaît avant la réponse.

La documentation recommande de nettoyer l'abonnement à la destruction du composant. `takeUntilDestroyed()` (de `@angular/core/rxjs-interop`) le fait en une ligne ; le pipe `async` et `toSignal()` aussi (chapitre 12). Appelé dans un contexte d'injection (injection context), il ne demande aucun argument.

`pipe()` enchaîne des opérateurs, des fonctions qui transforment le flux (chapitre 12).

**Exemple**

```ts
// src/app/config-loader/config-loader.ts
import { Component, inject } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';

@Component({
  selector: 'app-config-loader',
  template: `<p>Chargement de la configuration…</p>`,
})
export class ConfigLoader {
  private readonly http = inject(HttpClient);

  constructor() {
    // Rien n'est envoyé avant subscribe().
    this.http
      .get('/api/config')
      .pipe(takeUntilDestroyed())
      .subscribe((config) => console.log('Reçu :', config));
  }
}
```

Le constructeur est un contexte d'injection : `takeUntilDestroyed()` s'y appelle sans argument.

**À retenir**

- Un Observable est un flux de valeurs ; `subscribe()` démarre l'exécution.
- Sans abonnement, une requête `HttpClient` n'est jamais envoyée.
- Chaque abonnement relance une requête.
- `takeUntilDestroyed()` évite les abonnements qui survivent au composant.

**Piège fréquent** — Appeler `http.post(...)` sans `.subscribe()` : le code s'exécute sans erreur, mais aucune requête n'est émise.

📖 Documentation officielle : [Making requests](https://angular.dev/guide/http/making-requests) · [takeUntilDestroyed](https://angular.dev/ecosystem/rxjs-interop/take-until-destroyed) · [Observable (RxJS)](https://rxjs.dev/guide/observable)

## 8.3 Les requêtes HTTP

**Définition** — `HttpClient` propose une méthode par verbe HTTP ; les cinq plus courantes sont `get()`, `post()`, `put()`, `patch()` et `delete()`. Chacune renvoie un Observable de la réponse.

Les méthodes `get` et `delete` prennent une URL et des options. Les méthodes `post`, `put` et `patch` prennent en plus un corps (`body`) avant les options. Pour `delete`, un éventuel corps se place dans `options.body`.

La syntaxe `get<Product[]>(url)` type la réponse, mais ce n'est qu'une assertion : Angular ne vérifie pas que les données reçues respectent ce type. Sans type, la réponse est un `Object`.

Les paramètres de requête (query string) se passent via `params`, les en-têtes via `headers`. Chacun accepte un objet simple, ou une instance immuable de `HttpParams` ou `HttpHeaders`.

En cas d'échec, l'Observable émet une erreur de type `HttpErrorResponse`. Un problème réseau ou un délai dépassé (option `timeout`) donne `status` égal à `0` ; une erreur du serveur porte son code de statut.

On traite l'erreur avec l'opérateur `catchError`, qui renvoie une valeur de repli créée avec `of` (voir le [chapitre 12](12-rxjs-interoperabilite.md)).

**Exemple**

```ts
// src/app/products/product-api.ts
import { Service, inject } from '@angular/core';
import { HttpClient, HttpErrorResponse } from '@angular/common/http';
import { Observable, catchError, of } from 'rxjs';

export interface Product {
  id: number;
  name: string;
  price: number;
}

@Service()
export class ProductApi {
  private readonly http = inject(HttpClient);

  list(category: string): Observable<Product[]> {
    return this.http.get<Product[]>('/api/products', { params: { category } });
  }

  create(product: Omit<Product, 'id'>): Observable<Product> {
    return this.http.post<Product>('/api/products', product);
  }

  update(id: number, changes: Partial<Product>): Observable<Product> {
    return this.http.patch<Product>(`/api/products/${id}`, changes);
  }

  remove(id: number): Observable<unknown> {
    return this.http.delete(`/api/products/${id}`);
  }

  listSafe(): Observable<Product[]> {
    return this.http.get<Product[]>('/api/products').pipe(
      catchError((error: HttpErrorResponse) => {
        console.error(`Erreur ${error.status}`);
        return of([]); // valeur de repli pour l'interface
      }),
    );
  }
}
```

Ce service ne contient aucune logique d'affichage : un composant l'injecte et s'abonne (ou utilise un signal, voir le [chapitre 12](12-rxjs-interoperabilite.md)).

**À retenir**

- Les cinq méthodes les plus courantes : `get`, `post`, `put`, `patch`, `delete` (il existe aussi `head()`, `options()`, `request()`…).
- Le type générique documente la réponse sans la vérifier.
- `params` et `headers` acceptent un objet ou `HttpParams` / `HttpHeaders` (immuables).
- Les échecs arrivent en `HttpErrorResponse` ; `status` vaut `0` pour un problème réseau ou un délai dépassé.

**Piège fréquent** — Croire que `get<Product[]>()` valide le contenu : si le serveur renvoie autre chose, TypeScript ne le détecte pas.

📖 Documentation officielle : [Making requests](https://angular.dev/guide/http/making-requests) · [API HttpClient](https://angular.dev/api/common/http/HttpClient)

## 8.4 Lecture réactive avec `httpResource`

**Définition** — `httpResource()` crée une resource : une requête GET dont le résultat est exposé sous forme de signaux. Quand un signal lu par l'URL change, la requête est relancée.

Elle s'importe depuis `@angular/common/http` et, d'après la référence d'API, elle est stable depuis la v22.0. Contrairement à `HttpClient`, la requête part immédiatement, sans abonnement. La page recommande de ne pas l'utiliser pour des mutations (POST, PUT).

Vous passez une fonction qui renvoie l'URL, ou un objet de requête (`url`, `method`, `headers`, `params`). Les signaux lus dans cette fonction sont suivis : un changement annule la requête en cours et en émet une nouvelle.

La resource expose des signaux d'état :

- `value()` : la donnée reçue ; sa lecture lève une erreur si la resource est en erreur ;
- `hasValue()` : indique si une valeur est disponible ;
- `isLoading()` : vrai pendant un chargement ou un rechargement ;
- `error()` : la dernière erreur ;
- `status()`, `headers()`, `statusCode()` : état, en-têtes et code de la réponse.

La resource offre aussi une méthode `reload()`, qui relance la requête et renvoie `true` si un rechargement a démarré.

Le résultat est parsé en JSON par défaut ; `httpResource.text()`, `.blob()` et `.arrayBuffer()` couvrent d'autres formats. Les resources générales (`resource`) sont abordées au chapitre 9.

**Exemple**

```ts
// src/app/products/product-list.ts
import { Component, signal } from '@angular/core';
import { httpResource } from '@angular/common/http';
import { Product } from './product-api';

@Component({
  selector: 'app-product-list',
  template: `
    <button (click)="category.set('books')">Livres</button>
    <button (click)="category.set('games')">Jeux</button>
    <button (click)="products.reload()">Recharger</button>

    @if (products.hasValue()) {
      <ul>
        @for (product of products.value(); track product.id) {
          <li>{{ product.name }} : {{ product.price }} €</li>
        }
      </ul>
    } @else if (products.error()) {
      <p>Impossible de charger les produits.</p>
    } @else if (products.isLoading()) {
      <p>Chargement…</p>
    }
  `,
})
export class ProductList {
  protected readonly category = signal('books');

  protected readonly products = httpResource<Product[]>(() => ({
    url: '/api/products',
    params: { category: this.category() },
  }));
}
```

Cliquer sur un bouton de catégorie modifie le signal : la requête est relancée sans code supplémentaire.

**À retenir**

- `httpResource()` lit des données et les expose en signaux.
- La requête est réactive : elle suit les signaux lus dans la fonction.
- Testez `hasValue()` avant de lire `value()`.
- Pour écrire (POST, PUT…), restez sur `HttpClient`.

**Piège fréquent** — Lire `value()` alors que la resource est en erreur : la lecture lève l'erreur. Protégez-la avec `hasValue()`.

📖 Documentation officielle : [Reactive data fetching with httpResource](https://angular.dev/guide/http/http-resource) · [API httpResource](https://angular.dev/api/common/http/httpResource) · [API HttpResourceRef](https://angular.dev/api/common/http/HttpResourceRef)

## 8.5 Interceptors

**Définition** — Un interceptor est une fonction qui intercepte chaque requête sortante (et chaque réponse) pour la modifier ou l'observer. Sa forme fonctionnelle est le type `HttpInterceptorFn`.

L'interceptor reçoit la requête `req` et une fonction `next`. Appeler `next(req)` transmet la requête à l'interceptor suivant, puis au serveur. Il renvoie un Observable d'événements HTTP.

Une requête est immuable : on ne la modifie pas, on en crée une copie avec `req.clone()`. L'interceptor peut utiliser `inject()` pour obtenir un service.

On enregistre les interceptors avec `withInterceptors([...])`, dans `provideHttpClient()`. Ils s'exécutent dans l'ordre de la liste ; les réponses suivent le chemin inverse. Un interceptor peut aussi répondre lui-même sans appeler `next` (cache, par exemple).

**Exemple**

```ts
// src/app/auth.ts
import { Service } from '@angular/core';

@Service()
export class Auth {
  getToken(): string {
    return 'jeton-de-demonstration';
  }
}
```

```ts
// src/app/interceptors.ts
import { inject } from '@angular/core';
import { HttpEventType, HttpInterceptorFn } from '@angular/common/http';
import { tap } from 'rxjs';
import { Auth } from './auth';

export const authInterceptor: HttpInterceptorFn = (req, next) => {
  const token = inject(Auth).getToken();
  const authedReq = req.clone({ setHeaders: { Authorization: `Bearer ${token}` } });
  return next(authedReq);
};

export const loggingInterceptor: HttpInterceptorFn = (req, next) => {
  const started = Date.now();
  return next(req).pipe(
    tap((event) => {
      if (event.type === HttpEventType.Response) {
        console.log(`${req.method} ${req.url} : ${event.status} (${Date.now() - started} ms)`);
      }
    }),
  );
};
```

```ts
// src/app/app.config.ts
import { ApplicationConfig } from '@angular/core';
import { provideHttpClient, withInterceptors } from '@angular/common/http';
import { authInterceptor, loggingInterceptor } from './interceptors';

export const appConfig: ApplicationConfig = {
  providers: [provideHttpClient(withInterceptors([authInterceptor, loggingInterceptor]))],
};
```

Ici, `authInterceptor` s'exécute en premier, puis `loggingInterceptor`.

**À retenir**

- Un interceptor est une fonction `HttpInterceptorFn(req, next)`.
- On modifie une requête avec `req.clone()`, jamais en place.
- `inject()` y est autorisé pour récupérer un service.
- L'ordre de `withInterceptors([...])` est l'ordre d'exécution.

**Piège fréquent** — Oublier d'appeler `next(req)` : la requête ne part jamais et la réponse n'arrive pas.

📖 Documentation officielle : [Interceptors](https://angular.dev/guide/http/interceptors)

## Récapitulatif

| Notion | En bref |
|---|---|
| `provideHttpClient()` | Configure les fonctionnalités de `HttpClient` (facultatif depuis la v21). |
| Fetch par défaut | Moteur par défaut en v22 ; `withXhr()` rétablit XMLHttpRequest. |
| Observable | Flux de valeurs ; rien ne démarre avant `subscribe()`. |
| `takeUntilDestroyed()` | Se désabonne à la destruction du composant. |
| `get`, `post`, `put`, `patch`, `delete` | Les méthodes les plus courantes, une par verbe HTTP. |
| `HttpErrorResponse` | Erreur HTTP ; `status` vaut `0` pour un échec réseau. |
| `httpResource()` | Requête GET réactive exposée en signaux. |
| `hasValue()`, `isLoading()`, `error()`, `reload()` | État et rechargement d'une resource. |
| `HttpInterceptorFn` | Fonction qui modifie ou observe les requêtes. |
| `withInterceptors([...])` | Enregistre les interceptors, dans l'ordre. |

## Pour aller plus loin

- [Angular HTTP](https://angular.dev/guide/http) : la vue d'ensemble de la couche HTTP.
- [Setting up HttpClient](https://angular.dev/guide/http/setup) : configuration, Fetch et XHR.
- [Making requests](https://angular.dev/guide/http/making-requests) : requêtes, erreurs et abonnements en détail.
- [Reactive data fetching with httpResource](https://angular.dev/guide/http/http-resource) : réponses typées, progression, validation avec `parse`.
- [Interceptors](https://angular.dev/guide/http/interceptors) : chaîne d'interceptors et exemples.
