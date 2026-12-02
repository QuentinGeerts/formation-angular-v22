# 14. Testing

> **Objectifs** : à la fin de ce chapitre, vous savez configurer et lancer des tests avec Vitest, tester un composant, un service qui appelle HttpClient et une navigation du routeur.
>
> **Prérequis** : chapitres 5, 7, 8 et 10.

## Sommaire

- [14.1 Vitest et TestBed](#141-vitest-et-testbed)
- [14.2 Tester un composant](#142-tester-un-composant)
- [14.3 Tester un service et HttpClient](#143-tester-un-service-et-httpclient)
- [14.4 Tester le routing](#144-tester-le-routing)

## 14.1 Vitest et TestBed

**Définition** — Vitest est le lanceur de tests (test runner) des nouveaux projets Angular. `TestBed` est l'outil d'Angular qui construit un petit environnement isolé (composants, providers) pour chaque test.

Les tests unitaires s'écrivent dans des fichiers `.spec.ts`, placés à côté du code testé (`counter.ts` et `counter.spec.ts`). Par défaut, le builder (le programme de la CLI qui exécute une tâche) retient les fichiers `**/*.spec.ts` et `**/*.test.ts`. La commande `npm test` lance `ng test` : elle compile l'application en mode surveillance puis exécute Vitest.

Les nouveaux projets incluent `vitest` et `jsdom`. jsdom simule un navigateur dans Node.js : il offre un DOM sans ouvrir de vraie fenêtre. Vous pouvez le remplacer par happy-dom.

Dans `angular.json`, chaque cible (target : `build`, `serve`, `test`) désigne un builder, c'est-à-dire le programme de la CLI qui exécute la tâche. La cible `test` utilise le builder `@angular/build:unit-test`.

En intégration continue, désactivez la surveillance : `npx ng test --no-watch --no-progress`. L'option `--include` limite les fichiers exécutés. 

Les fonctions globales de Vitest (`describe`, `it`, `expect`, `vi`) sont disponibles sans import. C'est la configuration par défaut, et les exemples de ce chapitre en tirent parti.

### Projet créé sans tests (`--skip-tests`)

Un projet créé avec `--skip-tests` n'a ni cible `test` ni dépendances de test : `npm test` échoue. Installez `vitest` et `jsdom`, puis ajoutez la cible `test` sous `architect` dans `angular.json`. Le fichier `tsconfig.spec.json` existe déjà.

```bash
npm install --save-dev vitest jsdom
```

Les options `buildTarget` (par défaut `::development`) et `tsConfig` (par défaut `tsconfig.spec.json`) conviennent alors sans réglage. L'option `runnerConfig` désigne un fichier de configuration Vitest personnalisé.

**Exemple**

```json
{
  "projects": {
    "my-app": {
      "architect": {
        "test": {
          "builder": "@angular/build:unit-test"
        }
      }
    }
  }
}
```

```ts
// src/app/sum.spec.ts
describe('addition', () => {
  it('additionne deux nombres', () => {
    expect(1 + 2).toBe(3);
  });
});
```

`describe` regroupe des tests, `it` en décrit un, `expect` pose une vérification. `TestBed` intervient dès qu'Angular entre en jeu (sections suivantes).

**À retenir**

- Vitest est le lanceur par défaut ; `npm test` exécute `ng test`.
- Les tests vivent dans des `.spec.ts` à côté du code.
- jsdom (ou happy-dom) simule le DOM dans Node.js.
- Le builder de la cible `test` est `@angular/build:unit-test`.

**Piège fréquent** — Sur un serveur d'intégration continue qui ne définit pas `CI=true`, `ng test` peut rester en surveillance et ne jamais se terminer. Ajoutez toujours `--no-watch` en CI.

📖 Documentation officielle : [Testing](https://angular.dev/guide/testing) · [Migrating to Vitest](https://angular.dev/guide/testing/migrating-to-vitest) · [ng test](https://angular.dev/cli/test)

## 14.2 Tester un composant

**Définition** — Tester un composant consiste à le créer avec `TestBed.createComponent()`, à obtenir un `ComponentFixture` (le « banc d'essai » du composant), puis à vérifier son état et son DOM.

`createComponent` renvoie la fixture. `fixture.componentInstance` donne l'instance de la classe, `fixture.nativeElement` l'élément hôte. La création ne déclenche pas la détection de changements de façon synchrone : attendez le rendu avec `await fixture.whenStable()`.

L'application étant zoneless par défaut, la documentation conseille d'éviter `fixture.detectChanges()` et d'utiliser `whenStable()`. Pour fournir une valeur à un `input()`, utilisez `fixture.componentRef.setInput('nom', valeur)`, qui simule le composant parent.

Pour interroger le DOM, utilisez `querySelector()` sur l'élément natif. Vous pouvez aussi écrire `fixture.debugElement.query(By.css('p'))` ; `By` s'importe de `@angular/platform-browser`.

**Exemple**

```ts
// src/app/greeting/greeting.ts
import { Component, input } from '@angular/core';

@Component({
  selector: 'app-greeting',
  template: `<p>Bonjour {{ name() }}</p>`,
})
export class Greeting {
  readonly name = input.required<string>();
}
```

```ts
// src/app/greeting/greeting.spec.ts
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { Greeting } from './greeting';

describe('Greeting', () => {
  let fixture: ComponentFixture<Greeting>;

  beforeEach(() => {
    fixture = TestBed.createComponent(Greeting);
    fixture.componentRef.setInput('name', 'Alice');
  });

  it('affiche le nom reçu', async () => {
    await fixture.whenStable();
    const p: HTMLElement = fixture.nativeElement.querySelector('p');
    expect(p.textContent).toBe('Bonjour Alice');
  });
});
```

Ici, l'`input.required` reçoit sa valeur avant le premier rendu : sans cela, la lecture du signal échouerait. Pour simuler un clic, `element.click()` suffit, suivi d'un `await fixture.whenStable()`.

**À retenir**

- `TestBed.createComponent()` renvoie un `ComponentFixture`.
- Attendez le rendu avec `await fixture.whenStable()`.
- `fixture.componentRef.setInput()` fournit les `input()`.
- Interrogez le DOM avec `querySelector()` ou `By.css`.

**Piège fréquent** — Après `createComponent`, la configuration de `TestBed` est figée : appeler ensuite `configureTestingModule()` provoque une erreur. Configurez d'abord, créez ensuite.

📖 Documentation officielle : [Basics of testing components](https://angular.dev/guide/testing/components-basics) · [Component testing scenarios](https://angular.dev/guide/testing/components-scenarios) · [Zoneless](https://angular.dev/guide/zoneless)

## 14.3 Tester un service et HttpClient

**Définition** — Tester un service consiste à le récupérer avec `TestBed.inject()` et à vérifier ses méthodes, sans composant ni template. Pour `HttpClient`, un backend de test remplace le réseau.

`TestBed.inject(MyService)` fournit une instance neuve : appelez-le dans un `beforeEach` pour éviter tout effet de bord entre tests. Pour remplacer une dépendance, déclarez un provider dans `TestBed.configureTestingModule({ providers: [...] })`. Utilisez `useValue` avec un faux objet (stub) créé avec `vi.fn()`.

Pour un service HTTP, ajoutez `provideHttpClientTesting()` : il remplace le réseau par un backend de test. Si le test configure HttpClient (interceptors), placez `provideHttpClient(withInterceptors([...]))` avant lui.

`HttpTestingController` permet alors de vérifier les requêtes et de fournir les réponses. `expectOne(url)` retrouve une requête, `flush(données)` la résout, `verify()` échoue s'il reste des requêtes en attente.

**Exemple**

```ts
// src/app/products/product-api.ts
import { HttpClient } from '@angular/common/http';
import { inject, Service } from '@angular/core';

@Service()
export class ProductApi {
  private readonly http = inject(HttpClient);

  getAll() {
    return this.http.get<string[]>('/api/products');
  }
}
```

```ts
// src/app/products/product-api.spec.ts
import { HttpTestingController, provideHttpClientTesting } from '@angular/common/http/testing';
import { TestBed } from '@angular/core/testing';
import { ProductApi } from './product-api';

describe('ProductApi', () => {
  let api: ProductApi;
  let httpTesting: HttpTestingController;

  beforeEach(() => {
    TestBed.configureTestingModule({ providers: [provideHttpClientTesting()] });
    api = TestBed.inject(ProductApi);
    httpTesting = TestBed.inject(HttpTestingController);
  });

  afterEach(() => httpTesting.verify());

  it('récupère la liste des produits', () => {
    let result: string[] | undefined;
    api.getAll().subscribe((products) => (result = products));
    const req = httpTesting.expectOne('/api/products');
    expect(req.request.method).toBe('GET');
    req.flush(['Clavier', 'Souris']);
    expect(result).toEqual(['Clavier', 'Souris']);
  });
});
```

Pour simuler une erreur serveur, passez un statut à `flush` : `req.flush('Échec', { status: 500, statusText: 'Internal Server Error' })`. Pour une erreur réseau, utilisez `req.error(new ProgressEvent('network error'))`.

**À retenir**

- `TestBed.inject()` récupère le service ; appelez-le dans `beforeEach`.
- `provideHttpClientTesting()` installe le backend de test ; un éventuel `provideHttpClient(...)` se place avant.
- `expectOne()` et `flush()` vérifient la requête et fournissent la réponse.
- `verify()` dans `afterEach` détecte les requêtes oubliées.

**Piège fréquent** — Placer `provideHttpClient(...)` après `provideHttpClientTesting()` : la documentation prévient que cela peut casser les tests.

📖 Documentation officielle : [Testing services](https://angular.dev/guide/testing/services) · [Testing HTTP requests](https://angular.dev/guide/http/testing)

## 14.4 Tester le routing

**Définition** — `RouterTestingHarness` est un outil de test qui monte le routeur réel, navigue vers une URL et donne accès au composant routé affiché.

La documentation recommande de ne pas simuler le `Router`. Déclarez de vraies routes avec `provideRouter(routes)`, créez le harness avec `await RouterTestingHarness.create()`, puis naviguez avec `await harness.navigateByUrl(url, Composant)`. Le second argument est le type du composant attendu ; la méthode renvoie son instance.

Toute la navigation étant asynchrone, utilisez `async` et `await`. L'élément natif du composant routé est accessible par `harness.routeNativeElement`. Les guards et resolvers (chapitre 10) s'exécutent comme en production : vous pouvez donc les tester par la navigation.

**Exemple**

```ts
// src/app/user/user-profile.ts
import { Component, inject } from '@angular/core';
import { ActivatedRoute } from '@angular/router';

@Component({
  selector: 'app-user-profile',
  template: `<p>Profil : {{ id }}</p>`,
})
export class UserProfile {
  protected readonly id = inject(ActivatedRoute).snapshot.paramMap.get('id');
}
```

```ts
// src/app/user/user-profile.spec.ts
import { TestBed } from '@angular/core/testing';
import { provideRouter } from '@angular/router';
import { RouterTestingHarness } from '@angular/router/testing';
import { UserProfile } from './user-profile';

describe('route user/:id', () => {
  beforeEach(() => {
    TestBed.configureTestingModule({
      providers: [provideRouter([{ path: 'user/:id', component: UserProfile }])],
    });
  });

  it('affiche le profil demandé', async () => {
    const harness = await RouterTestingHarness.create();
    await harness.navigateByUrl('/user/123', UserProfile);

    expect(harness.routeNativeElement?.textContent).toContain('Profil : 123');
  });
});
```

**À retenir**

- Utilisez `provideRouter(routes)` avec de vraies routes, sans mock du `Router`.
- `RouterTestingHarness.create()` puis `navigateByUrl()` simulent la navigation.
- `navigateByUrl()` renvoie l'instance du composant routé.
- Les tests de routing sont asynchrones : `async` et `await`.

**Piège fréquent** — Oublier le `await` sur `navigateByUrl()` : l'assertion s'exécute avant la fin de la navigation et échoue.

📖 Documentation officielle : [Testing routing and navigation](https://angular.dev/guide/routing/testing)

## Récapitulatif

| Notion | En bref |
|---|---|
| Vitest | Lanceur de tests par défaut, lancé par `npm test` (`ng test`). |
| `@angular/build:unit-test` | Builder de la cible `test` d'`angular.json`. |
| jsdom / happy-dom | Simulent le DOM dans Node.js. |
| `TestBed` | Environnement de test isolé : composants et providers. |
| `fixture.whenStable()` | Attend le rendu ; préféré à `detectChanges()` en zoneless. |
| `setInput()` | Fournit un `input()` à un composant testé. |
| `HttpTestingController` | `expectOne`, `flush`, `verify` pour simuler le réseau. |
| `RouterTestingHarness` | Navigue avec de vraies routes et renvoie le composant routé. |

## Pour aller plus loin

- [Testing](https://angular.dev/guide/testing) : vue d'ensemble, options de la cible `test`, couverture.
- [Component testing scenarios](https://angular.dev/guide/testing/components-scenarios) : outputs, événements, saisie de texte.
- [Testing HTTP requests](https://angular.dev/guide/http/testing) : erreurs, `match`, `expectNone`.
- [Vitest](https://vitest.dev) : documentation du lanceur (matchers, mocks).
