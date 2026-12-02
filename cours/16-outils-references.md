# 16. Outils et références

> **Objectifs** : à la fin de ce chapitre, vous savez utiliser DevTools et la CLI, situer Material, Aria et NgRx, et brancher le serveur MCP.
>
> **Prérequis** : partie 1 (chapitres 1 à 6) et chapitre 7.

## Sommaire

- [16.1 Angular DevTools et Angular CLI](#161-angular-devtools-et-angular-cli)
- [16.2 Angular Material et CDK](#162-angular-material-et-cdk)
- [16.3 Angular Aria](#163-angular-aria)
- [16.4 NgRx Signal Store](#164-ngrx-signal-store)
- [16.5 Angular et IA : le serveur MCP de la CLI](#165-angular-et-ia--le-serveur-mcp-de-la-cli)

## 16.1 Angular DevTools et Angular CLI

**Définition** — Angular DevTools est une extension de navigateur qui sert à déboguer et à profiler une application Angular. L'Angular CLI est l'outil en ligne de commande (binaire `ng`, paquet npm `@angular/cli`) qui crée, compile, teste et met à jour vos projets.

### Angular DevTools

L'extension s'installe depuis le Chrome Web Store ou depuis Firefox Add-ons. Elle ajoute un onglet « Angular » aux outils de développement du navigateur (touche F12). Cet onglet n'apparaît pas sur la page « Nouvel onglet » de Chrome, qui n'exécute pas les extensions.

| Onglet | Rôle |
|---|---|
| Components | Explorer les composants et les directives, consulter ou modifier leur état. |
| Profiler | Repérer les goulets d'étranglement pendant la détection de changements. |
| Injector Tree | Visualiser la hiérarchie des injecteurs. |
| Router Tree | Visualiser l'arbre des routes. |
| Transfer State | Disponible seulement si l'application utilise l'hydratation. |

DevTools ne fonctionne qu'avec une build de développement : `npm start` convient, pas un bundle de production optimisé.

### Angular CLI

Dans cette formation, la CLI n'est pas installée globalement. Vous la lancez avec `npx`, qui exécute la version présente dans le projet. Les commandes sont décrites dans la référence officielle.

| Commande | Rôle |
|---|---|
| `ng new` | Crée un espace de travail Angular. |
| `ng serve` | Compile, lance l'application en local et recompile à chaque modification. |
| `ng build` | Compile l'application dans le dossier `dist/`. |
| `ng test` | Exécute les tests unitaires (le lanceur par défaut est Vitest). |
| `ng generate` (alias `g`) | Génère des fichiers à partir d'un schematic (composant, service, guard…). |
| `ng add` | Installe une bibliothèque et la configure. |
| `ng update` | Met à jour le projet et ses dépendances. |

Un schematic est un modèle fourni par un paquet : il crée ou modifie des fichiers du projet.

**Exemple**

```bash
# Créer un projet sans installer la CLI globalement
npx @angular/cli@latest new my-app --style scss --routing --ssr

# Dans le dossier du projet
npx ng generate component product-list
npx ng add @angular/material

# Monter de version : framework et CLI ensemble
npx ng update @angular/cli @angular/core
```

La commande `ng update` applique aussi les migrations automatiques fournies par les paquets. La documentation recommande de viser la dernière version de patch de la version majeure cible. L'outil en ligne « Update Guide » liste les étapes propres à chaque saut de version.

**À retenir**

- Angular DevTools est une extension (Chrome, Firefox) qui explore composants, injecteurs et routes, et profile la détection de changements.
- Elle exige une build de développement.
- Sans installation globale, préfixez les commandes par `npx` : `npx ng serve`, `npx ng generate …`.
- `ng add` installe et configure une bibliothèque ; `ng update` monte de version.

**Piège fréquent** — Ouvrir DevTools sur un site déployé en production : l'extension signale une build de production et reste inactive.

📖 Documentation officielle : [Angular DevTools](https://angular.dev/tools/devtools) · [Angular CLI](https://angular.dev/tools/cli) · [Référence des commandes](https://angular.dev/cli) · [ng update](https://angular.dev/cli/update) · [ng add](https://angular.dev/cli/add) · [ng generate](https://angular.dev/cli/generate) · [ng new](https://angular.dev/cli/new) · [ng test](https://angular.dev/cli/test)

## 16.2 Angular Material et CDK

**Définition** — Angular Material est la bibliothèque de composants d'interface de l'équipe Angular, fondée sur Material Design. Le CDK (Component Dev Kit) est un ensemble de comportements sans style, sur lequel Material est construit.

Angular Material fournit des composants prêts à l'emploi : boutons, champs, tableaux, dialogues. Le CDK propose les briques sous-jacentes, que vous pouvez utiliser seul.

Voici quelques paquets du CDK :

- `a11y` : outils d'accessibilité, comme `ListKeyManager` pour gérer l'élément actif d'une liste au clavier ;
- `overlay` : ouverture de panneaux flottants à l'écran ;
- `scrolling` : aides pour réagir aux événements de défilement ;
- `drag-drop` : glisser-déposer, importé depuis `@angular/cdk/drag-drop`.

La commande `ng add @angular/material` installe Material et le CDK. Elle pose deux questions : le thème (prédéfini ou personnalisé) et l'application de la typographie globale. Elle ajoute aussi les polices Roboto et Material Symbols à `index.html`, ainsi que quelques styles globaux.

Un thème personnalisé s'écrit en Sass, avec le mixin `mat.theme` : il produit des variables CSS pour la couleur, la typographie et la densité. Il demande donc un fichier `.scss`. Un projet en CSS peut choisir un thème prédéfini lors de `ng add`.

**Exemple**

```bash
npx ng add @angular/material
```

```scss
// src/styles.scss
@use '@angular/material' as mat;

html {
  color-scheme: light dark;
  @include mat.theme((
    color: mat.$violet-palette,
    typography: Roboto,
    density: 0
  ));
}
```

```ts
// src/app/settings/settings.ts
import { Component } from '@angular/core';
import { MatSlideToggle } from '@angular/material/slide-toggle';

@Component({
  selector: 'app-settings',
  imports: [MatSlideToggle],
  template: `<mat-slide-toggle>Notifications</mat-slide-toggle>`,
})
export class Settings {}
```

Chaque composant Material se déclare dans le tableau `imports` du composant qui l'utilise, comme n'importe quel composant standalone.

**À retenir**

- Material = composants prêts à l'emploi ; CDK = comportements sans style, réutilisables seul.
- `ng add @angular/material` installe les deux et configure thème et typographie.
- Le thème repose sur le mixin Sass `mat.theme` et des variables CSS.
- Importez chaque composant Material dans `imports`.

**Piège fréquent** — Utiliser un guide de thème antérieur à Angular Material v19 : l'API Sass a changé, et `mat.define-light-theme` relève de l'ancien système.

📖 Documentation officielle : [Angular Material, démarrage](https://material.angular.dev/guide/getting-started) · [Thèmes](https://material.angular.dev/guide/theming) · [Catégories du CDK](https://material.angular.dev/cdk/categories) · [Drag and drop](https://angular.dev/guide/drag-drop)

## 16.3 Angular Aria

**Définition** — Angular Aria est une collection de directives « headless » (sans aspect visuel) et accessibles. Elles gèrent les interactions clavier, les attributs ARIA, le focus et la prise en charge des lecteurs d'écran. Vous apportez le HTML, le CSS et la logique métier.

ARIA est la norme du W3C qui décrit au lecteur d'écran le rôle d'un élément (menu, onglet, liste…). Écrire ces comportements à la main est long et source d'erreurs. Angular Aria les fournit, et vous gardez la maîtrise du rendu.

Une analogie : vous recevez le moteur d'une voiture, vous dessinez la carrosserie.

Le paquet npm est `@angular/aria`. Chaque famille de directives s'importe depuis un sous-chemin, par exemple `@angular/aria/menu`.

Angular Aria est stable depuis la v22. La page officielle de la v22 l'annonce avec les Signal Forms et les signaux asynchrones.

Les familles proposées sont les suivantes :

- recherche et sélection : Autocomplete, Listbox, Select, Multiselect, Combobox ;
- navigation et actions : Menu, Menubar, Toolbar ;
- organisation du contenu : Accordion, Tabs, Tree, Grid.

**Exemple**

```bash
npm install @angular/aria
```

```ts
// src/app/file-menu/file-menu.ts
import { Component } from '@angular/core';
import { Menu, MenuContent, MenuItem } from '@angular/aria/menu';

@Component({
  selector: 'app-file-menu',
  imports: [Menu, MenuContent, MenuItem],
  template: `
    <div ngMenu>
      <ng-template ngMenuContent>
        <div ngMenuItem value="Edit">Modifier</div>
        <div ngMenuItem value="Copy">Copier</div>
      </ng-template>
    </div>
  `,
})
export class FileMenu {}
```

**À retenir**

- Angular Aria fournit des comportements accessibles, sans style.
- Paquet : `@angular/aria`, avec un sous-chemin par famille (`@angular/aria/menu`).
- Vous écrivez le HTML et le CSS ; les directives ajoutent clavier, focus et attributs ARIA.
- Le paquet est stable depuis la v22.

**Piège fréquent** — Chercher des composants stylés : Angular Aria n'en fournit pas. Pour des composants prêts à l'emploi, voyez Angular Material (section 16.2).

📖 Documentation officielle : [Angular Aria, aperçu](https://angular.dev/guide/aria/overview) · [Angular v22](https://angular.dev/events/v22) · [Menu](https://angular.dev/guide/aria/menu) · [API Listbox](https://angular.dev/api/aria/listbox/Listbox)

## 16.4 NgRx Signal Store

**Définition** — NgRx SignalStore est une solution de gestion d'état fondée sur les signaux. Elle appartient à NgRx, une bibliothèque tierce : ce n'est pas un outil officiel d'Angular.

Un store est un objet qui regroupe un état, des valeurs dérivées et les méthodes qui le modifient. Vous le créez avec la fonction `signalStore()`, qui assemble des « fonctionnalités » (features) importées de `@ngrx/signals`. Le résultat est un service injectable.

| Fonctionnalité | Rôle |
|---|---|
| `withState()` | Déclare l'état initial. Chaque propriété devient un signal. |
| `withComputed()` | Ajoute des signaux dérivés. |
| `withMethods()` | Ajoute des méthodes. |

La fonction `patchState()` n'est pas une fonctionnalité du store : elle met à jour l'état, depuis une méthode.

Par défaut, un store n'est enregistré dans aucun injecteur. Vous le fournissez dans `providers` d'un composant, d'une route ou à la racine, avec `{ providedIn: 'root' }` en premier argument. Par défaut, l'état est protégé : on ne le modifie que par les méthodes du store.

L'installation passe par `ng add`, qui ajoute `@ngrx/signals` aux dépendances et l'installe.

**Exemple**

```bash
npx ng add @ngrx/signals@latest
```

```ts
// src/app/cart/cart-store.ts
import { computed } from '@angular/core';
import { patchState, signalStore, withComputed, withMethods, withState } from '@ngrx/signals';

type CartState = { items: string[]; isLoading: boolean };

const initialState: CartState = { items: [], isLoading: false };

export const CartStore = signalStore(
  { providedIn: 'root' },
  withState(initialState),
  withComputed(({ items }) => ({
    itemsCount: computed(() => items().length),
  })),
  withMethods((store) => ({
    addItem(item: string): void {
      patchState(store, (state) => ({ items: [...state.items, item] }));
    },
  })),
);
```

```ts
// src/app/cart/cart.ts
import { Component, inject } from '@angular/core';
import { CartStore } from './cart-store';

@Component({
  selector: 'app-cart',
  template: `
    <p>Articles : {{ store.itemsCount() }}</p>
    <button (click)="store.addItem('Livre')">Ajouter</button>
  `,
})
export class Cart {
  protected readonly store = inject(CartStore);
}
```

Pour un état local à un composant, fournissez plutôt le store dans `providers` du composant : il suit alors son cycle de vie.

**À retenir**

- NgRx est une bibliothèque tierce ; SignalStore s'appuie sur les signaux d'Angular.
- `signalStore()` assemble `withState`, `withComputed` et `withMethods`.
- `patchState()` modifie l'état ; chaque propriété d'état est exposée comme un signal.
- Un store se fournit à la racine (`providedIn: 'root'`) ou localement, puis s'injecte avec `inject()`.

**Piège fréquent** — Oublier de fournir le store : sans `providedIn: 'root'` ni `providers`, `inject()` échoue.

📖 Documentation officielle : [NgRx SignalStore](https://ngrx.io/guide/signals/signal-store) · [Installation de NgRx Signals](https://ngrx.io/guide/signals/install)

## 16.5 Angular et IA : le serveur MCP de la CLI

**Définition** — MCP (Model Context Protocol) est un protocole qui permet à un assistant IA d'appeler des outils externes. L'Angular CLI fournit un serveur MCP qui donne à l'assistant un accès à votre projet et à la documentation d'Angular.

L'éditeur ou l'assistant (client MCP) démarre lui-même le serveur. La commande est `npx @angular/cli mcp`. Vous la placez donc dans la configuration du client.

**Exemple**

```json
// .vscode/mcp.json (VS Code)
{
  "servers": {
    "angular-cli": {
      "command": "npx",
      "args": ["-y", "@angular/cli", "mcp"]
    }
  }
}
```

Pour Cursor, le fichier est `.cursor/mcp.json` et la clé racine est `mcpServers` au lieu de `servers`. La documentation cite aussi JetBrains AI comme client compatible.

Voici les outils exposés par défaut :

| Outil | Rôle |
|---|---|
| `search_documentation` | Interroger la documentation d'angular.dev. |
| `get_best_practices` | Récupérer le guide des bonnes pratiques. |
| `list_projects` | Lister les applications et bibliothèques du workspace. |
| `devserver_start`, `devserver_stop`, `devserver_wait_for_build` | Piloter le serveur de développement et lire les logs de build. |
| `run_target` | Exécuter build, test, lint, e2e ou deploy. |
| `onpush_zoneless_migration` | Proposer un plan de migration vers OnPush et zoneless. |
| `ai_tutor` | Lancer un tuteur Angular interactif. |

Deux options se placent dans `args`, après `mcp`. `--read-only` n'enregistre que les outils qui ne modifient pas le projet. `--local-only` écarte ceux qui exigent une connexion Internet.

**À retenir**

- Le serveur se lance avec `npx @angular/cli mcp`, démarré par le client MCP.
- La clé de configuration dépend de l'éditeur : `servers` pour VS Code, `mcpServers` pour Cursor.
- `--read-only` limite l'assistant aux outils sans effet sur le projet.
- La page de documentation ne mentionne pas de stade expérimental.

**Piège fréquent** — Donner à l'assistant tous les outils sans réfléchir : `run_target` et `devserver_start` exécutent des commandes dans votre projet. Utilisez `--read-only` si vous voulez limiter ces effets.

📖 Documentation officielle : [Serveur MCP de la CLI Angular](https://angular.dev/ai/mcp)

## Récapitulatif

| Notion | En bref |
|---|---|
| Angular DevTools | Extension Chrome et Firefox : composants, profiler, injecteurs, routes. Build de développement seulement. |
| `npx ng …` | Lance la CLI du projet sans installation globale. |
| `ng add` / `ng update` | Installe une bibliothèque / met à jour le projet et ses dépendances. |
| Angular Material | Composants Material Design, installés avec `ng add @angular/material`. |
| CDK | Comportements sans style : accessibilité, overlay, défilement, glisser-déposer. |
| Angular Aria | Directives accessibles sans style, paquet `@angular/aria`. |
| NgRx SignalStore | Bibliothèque tierce d'état : `signalStore`, `withState`, `withComputed`, `withMethods`, `patchState`. |
| Serveur MCP | `npx @angular/cli mcp` ; connecte un assistant IA au projet et à la documentation. |

## Pour aller plus loin

- [Angular CLI](https://angular.dev/tools/cli) : la syntaxe des commandes et des options.
- [Angular Update Guide](https://angular.dev/update-guide) : les étapes d'une mise à jour entre deux versions.
- [Thèmes Angular Material](https://material.angular.dev/guide/theming) : la configuration du thème en Sass.
- [Angular Aria, aperçu](https://angular.dev/guide/aria/overview) : les familles de directives et leur installation.
- [Serveur MCP de la CLI](https://angular.dev/ai/mcp) : la liste des outils et des options.
