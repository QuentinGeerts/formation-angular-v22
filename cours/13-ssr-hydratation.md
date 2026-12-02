# 13. SSR et hydratation

> **Objectifs** : à la fin de ce chapitre, vous savez distinguer rendu côté client, rendu côté serveur, prérendu et rendu hybride, activer l'hydratation (y compris incrémentale) et écrire du code qui ne plante pas lorsqu'il s'exécute sur le serveur.
>
> **Prérequis** : chapitres 4, 7 et 10.

## Sommaire

- [13.1 SSR, SSG et rendu hybride](#131-ssr-ssg-et-rendu-hybride)
- [13.2 L'hydratation](#132-lhydratation)
- [13.3 Le navigateur n'existe pas côté serveur](#133-le-navigateur-nexiste-pas-côté-serveur)

## 13.1 SSR, SSG et rendu hybride

**Définition** — Le rendu côté client (CSR) construit la page dans le navigateur. Le rendu côté serveur (SSR) génère le HTML complet à chaque requête. Le prérendu (SSG) génère ce HTML une seule fois, au moment du build.

Par défaut, Angular fait du rendu côté client : le navigateur télécharge le JavaScript, l'exécute, puis affiche le contenu. Avant cela, l'utilisateur voit une page vide. C'est aussi un handicap pour les moteurs de recherche et les aperçus de liens.

Avec le SSR, le serveur renvoie un document HTML déjà rempli. Avec le SSG, ce document est produit à l'avance : c'est adapté aux pages identiques pour tous les visiteurs. Imaginez un restaurant : le SSR prépare chaque plat à la commande, le SSG sert des plats préparés le matin.

Le **rendu hybride** combine les trois modes, route par route. Chaque route reçoit un `RenderMode` :

| Mode | Signification |
|---|---|
| `RenderMode.Client` | Rendu dans le navigateur (CSR) |
| `RenderMode.Server` | Rendu sur le serveur à chaque requête (SSR) |
| `RenderMode.Prerender` | Rendu au build (SSG) |

Pour ajouter le SSR, deux commandes existent. `ng new --ssr` crée un nouveau projet, `ng add @angular/ssr` modifie un projet existant. La configuration des routes serveur se place dans `app.routes.server.ts` et se branche dans `app.config.server.ts`.

**Exemple**

```ts
// src/app/app.routes.server.ts
import { RenderMode, ServerRoute } from '@angular/ssr';

export const serverRoutes: ServerRoute[] = [
  { path: '', renderMode: RenderMode.Client },
  { path: 'about', renderMode: RenderMode.Prerender },
  { path: 'profile', renderMode: RenderMode.Server },
  { path: '**', renderMode: RenderMode.Server },
];
```

```ts
// src/app/app.config.server.ts
import { ApplicationConfig } from '@angular/core';
import { provideServerRendering, withRoutes } from '@angular/ssr';
import { serverRoutes } from './app.routes.server';

export const serverConfig: ApplicationConfig = {
  providers: [provideServerRendering(withRoutes(serverRoutes))],
};
```

Pour une route paramétrée prérendue (`post/:id`), la fonction asynchrone `getPrerenderParams` retourne la liste des valeurs à générer. Le champ `fallback` décide du sort des autres valeurs. Il vaut `PrerenderFallback.Server` par défaut ; les autres choix sont `PrerenderFallback.Client` et `PrerenderFallback.None`.

Avec `outputMode: "static"` dans les options de `build` d'`angular.json`, le build produit un site entièrement statique, sans fichier serveur ni Node.js.

**À retenir**

- CSR : navigateur ; SSR : serveur à chaque requête ; SSG : serveur, une fois, au build.
- Le rendu hybride choisit le mode route par route avec `RenderMode.Client`, `Server` ou `Prerender`.
- `ng new --ssr` crée un projet SSR ; `ng add @angular/ssr` ajoute le SSR à un projet existant.
- `provideServerRendering(withRoutes(serverRoutes))` branche les routes serveur.

**Piège fréquent** — Prérendre une page qui dépend de l'utilisateur connecté : le HTML est figé au build, donc identique pour tout le monde. Réservez `Prerender` aux pages publiques et stables.

📖 Documentation officielle : [Server and hybrid rendering](https://angular.dev/guide/ssr)

## 13.2 L'hydratation

**Définition** — L'hydratation est l'étape où Angular, une fois chargé dans le navigateur, réutilise le HTML produit par le serveur et y attache ses écouteurs, au lieu de tout reconstruire.

Sans hydratation, le navigateur afficherait le HTML du serveur, puis Angular le détruirait pour le recréer : l'écran scintillerait. Avec elle, le DOM existant est conservé. Pensez à un meuble en kit déjà monté : il reste à brancher l'électricité.

Elle s'active avec `provideClientHydration()`, dans la configuration de l'application. Un projet créé avec `--ssr` ou `ng add @angular/ssr` contient déjà cet appel.

Pendant l'hydratation, les événements natifs (`click`, `mouseover`, `focusin`…) sont capturés puis rejoués. Ce **rejeu des événements** évite de perdre un clic précoce.

**Exemple**

```ts
// src/app/app.config.ts
import { ApplicationConfig } from '@angular/core';
import { provideClientHydration } from '@angular/platform-browser';
import { provideRouter } from '@angular/router';
import { routes } from './app.routes';

export const appConfig: ApplicationConfig = {
  providers: [provideRouter(routes), provideClientHydration()],
};
```

### L'hydratation incrémentale

La documentation indique que l'hydratation incrémentale est activée par défaut avec `provideClientHydration()`. `withNoIncrementalHydration()` la désactive, et coupe aussi le rejeu automatique : ajoutez alors `withEventReplay()`.

Sur un projet mis à jour avec `ng update`, la migration ajoute `withNoIncrementalHydration()` pour conserver le comportement d'avant la v22. Retirez-le pour adopter le défaut.

L'hydratation incrémentale s'appuie sur les blocs `@defer` (voir le chapitre 4). Au lieu d'hydrater toute la page d'un coup, Angular hydrate un bloc quand un déclencheur `hydrate` survient.

Les déclencheurs sont `hydrate on idle`, `viewport`, `interaction`, `hover`, `immediate`, `timer(500ms)`, ainsi que `hydrate when condition` et `hydrate never`. Vous pouvez en séparer plusieurs par un point-virgule : le premier qui se produit gagne.

```html
<!-- src/app/product-page/product-page.html -->
@defer (hydrate on interaction) {
  <app-reviews />
} @placeholder {
  <p>Chargement des avis…</p>
}

@defer (on viewport; hydrate never) {
  <app-footer-map />
} @placeholder {
  <p>Carte</p>
}
```

Le premier bloc n'est hydraté qu'au clic ou à la saisie clavier. Le second reste statique, tel que le serveur l'a rendu. Un `@placeholder` reste nécessaire pour les navigations côté client.

**À retenir**

- `provideClientHydration()` active l'hydratation ; le HTML du serveur est réutilisé.
- Le rejeu des événements restitue les actions de l'utilisateur faites avant la fin de l'hydratation.
- L'hydratation incrémentale est active par défaut ; `withNoIncrementalHydration()` la coupe.
- Les déclencheurs `hydrate on …` se placent dans `@defer`.

**Piège fréquent** — Modifier le DOM à la main (`document`, `innerHTML`, `appendChild`) ou écrire un HTML invalide (`<div>` dans un `<p>`) crée une différence entre serveur et client, donc une erreur d'hydratation. En dernier recours, `ngSkipHydration` exclut un composant.

📖 Documentation officielle : [Hydration](https://angular.dev/guide/hydration) · [Incremental hydration](https://angular.dev/guide/incremental-hydration)

## 13.3 Le navigateur n'existe pas côté serveur

**Définition** — Le code d'un composant s'exécute aussi sur le serveur (Node.js). Il n'y trouve ni `window`, ni `document`, ni `navigator`, ni `location`, ni `localStorage`, ni `sessionStorage`.

Utiliser l'un de ces objets dans un constructeur ou un champ provoque une erreur au rendu serveur. `localStorage` et `sessionStorage` sont des propriétés de `window` : la même règle s'applique. Trois solutions s'offrent à vous.

**1. Exécuter le code seulement dans le navigateur.** `afterNextRender` et `afterEveryRender` ne s'exécutent que dans le navigateur et sont ignorés sur le serveur.

**2. Injecter `DOCUMENT`.** Ce jeton, importé de `@angular/core`, fonctionne sur toutes les plateformes, contrairement à `document` global.

**3. Lire la requête.** Le jeton `REQUEST` donne la `Request` de l'API Web : en-têtes, cookies. Il vaut `null` au build, en CSR et en SSG, d'où le `?.`.

`document.cookie` n'existe pas non plus côté serveur : lisez l'en-tête `cookie` de la requête.

**Exemple**

```ts
// src/app/theme/theme.ts
import { Component, afterNextRender, inject, signal, REQUEST } from '@angular/core';

@Component({
  selector: 'app-theme',
  template: `<p>Thème : {{ theme() }}</p>`,
})
export class Theme {
  private readonly request = inject(REQUEST);
  protected readonly theme = signal('clair');

  constructor() {
    // Serveur : lecture de l'en-tête cookie de la requête.
    // Affichage pour la démonstration ; une vraie application
    // initialiserait `theme` à partir de ce cookie.
    const cookies = this.request?.headers.get('cookie');
    console.log('Cookies reçus :', cookies);

    // Navigateur uniquement : localStorage est disponible ici.
    afterNextRender(() => {
      const saved = localStorage.getItem('theme');
      if (saved) {
        this.theme.set(saved);
      }
    });
  }
}
```

Le chapitre 7 (section 7.5) montre comment persister un état côté navigateur. Appliquez-y cette précaution.

**À retenir**

- Sur le serveur, pas de `window`, `document`, `localStorage`, `sessionStorage` ni `document.cookie`.
- `afterNextRender` exécute du code uniquement dans le navigateur.
- Injectez `DOCUMENT` plutôt que d'utiliser `document` directement.
- Le jeton `REQUEST` donne accès aux cookies côté serveur ; il peut valoir `null`.

**Piège fréquent** — Utiliser `isPlatformBrowser` dans un `@if` du template : la documentation prévient que cela provoque des différences d'hydratation et des décalages de mise en page. Préférez `afterNextRender`.

📖 Documentation officielle : [Server and hybrid rendering](https://angular.dev/guide/ssr) · [Window.localStorage (MDN)](https://developer.mozilla.org/fr/docs/Web/API/Window/localStorage)

## Récapitulatif

| Notion | En bref |
|---|---|
| CSR | Rendu dans le navigateur, mode par défaut d'Angular. |
| SSR | HTML complet généré par le serveur à chaque requête. |
| SSG (prérendu) | HTML généré une fois au build, pour les pages identiques pour tous. |
| Rendu hybride | `RenderMode.Client`, `Server` ou `Prerender` choisi par route. |
| `ng new --ssr` / `ng add @angular/ssr` | Ajoutent le SSR à un nouveau projet ou à un projet existant. |
| `provideClientHydration()` | Réutilise le HTML du serveur et rejoue les événements. |
| Hydratation incrémentale | Active par défaut ; déclencheurs `hydrate on …` dans `@defer`. |
| `afterNextRender` | Exécute du code uniquement dans le navigateur. |
| `DOCUMENT`, `REQUEST` | Jetons d'injection indépendants de la plateforme ; cookies côté serveur. |

## Pour aller plus loin

- [Server and hybrid rendering](https://angular.dev/guide/ssr) : modes de rendu, prérendu, composants compatibles serveur.
- [Hydration](https://angular.dev/guide/hydration) : contraintes, `ngSkipHydration`, support i18n.
- [Incremental hydration](https://angular.dev/guide/incremental-hydration) : tous les déclencheurs `hydrate`.
