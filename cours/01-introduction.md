# 1. Introduction

> **Objectifs** : à la fin de ce chapitre, vous savez situer Angular dans l'écosystème web, installer un environnement de travail sous Windows, créer et lancer une application, et reconnaître les grands concepts de la version 22.
>
> **Prérequis** : aucun.

## Sommaire

- [1.1 Présentation d'Angular](#11-présentation-dangular)
- [1.2 L'écosystème : Node.js, TypeScript, Angular CLI](#12-lécosystème--nodejs-typescript-angular-cli)
- [1.3 Installer son environnement](#13-installer-son-environnement)
- [1.4 Créer et lancer sa première application](#14-créer-et-lancer-sa-première-application)
- [1.5 Standalone et NgModules](#15-standalone-et-ngmodules)
- [1.6 Aperçu des concepts modernes : zoneless, OnPush, SSR](#16-aperçu-des-concepts-modernes--zoneless-onpush-ssr)

## 1.1 Présentation d'Angular

**Définition** — Angular est un framework web, maintenu par une équipe dédiée chez Google. Il sert à construire des applications riches exécutées dans le navigateur. Un framework impose une structure et fournit les outils de base : vous n'avez pas à assembler chaque brique vous-même.

Angular repose sur des **composants** : des morceaux autonomes d'interface, chacun avec son code, son HTML et ses styles. Une application est un arbre de composants, comme une maison est faite de pièces.

La documentation officielle présente les atouts suivants :

- les **signaux** (signals), pour une réactivité fine : l'écran n'est mis à jour qu'aux endroits concernés ;
- le **rendu côté serveur** (SSR), la génération statique et l'**hydratation**, qui rend la page interactive (section 1.6) ;
- l'**injection de dépendances**, pour partager du code dans l'application ;
- le **routing**, avec guards (des contrôles d'accès aux pages), résolution de données et lazy loading, le chargement à la demande (chapitre 10) ;
- les **formulaires**, avec une gestion standardisée de la validation ;
- un outillage complet : Angular CLI, Angular DevTools, mises à jour automatisées avec `ng update`, service de langage pour l'éditeur.

Angular est pensé pour les applications qui grandissent avec leur équipe. Les versions majeures sortent régulièrement, et des outils de migration accompagnent chaque passage. Cette formation porte sur la version 22.

**Exemple**

Voici un composant complet, le plus petit possible. Sa classe est vide, son template affiche un titre.

```ts
// src/app/hello/hello.ts
import { Component } from '@angular/core';

@Component({
  selector: 'app-hello',
  template: `<h1>Bonjour Angular</h1>`,
})
export class Hello {}
```

Un décorateur est une annotation, placée au-dessus de la classe, qui la configure. Ici, `@Component` donne à Angular le `selector` et le `template` (chapitre 2).

Le `selector` est le nom de la balise HTML qui permet d'utiliser le composant ailleurs. Le `template` est son HTML.

**À retenir**

- Angular est un framework : il fournit composants, routing, formulaires, injection de dépendances et outillage.
- Une application Angular est un arbre de composants.
- Les signaux, le SSR et l'hydratation font partie des fonctions centrales de la version 22.

**Piège fréquent** — Confondre Angular (version 2 et suivantes, écrit en TypeScript) avec AngularJS, son prédécesseur abandonné. Les ressources en ligne qui parlent d'AngularJS ne s'appliquent pas à cette formation.

📖 Documentation officielle : [Overview](https://angular.dev/overview) · [Components](https://angular.dev/essentials/components)

## 1.2 L'écosystème : Node.js, TypeScript, Angular CLI

**Définition** — Un projet Angular s'appuie sur trois outils. **Node.js** exécute les outils de développement. **TypeScript** est le langage du code. **Angular CLI** (Command Line Interface, interface en ligne de commande) pilote le projet.

**Node.js** est un environnement qui exécute du JavaScript hors du navigateur. Angular ne l'utilise pas pour faire tourner votre application, mais pour la compiler, la servir en local et la tester. Il fournit aussi **npm**, le gestionnaire de paquets qui télécharge les bibliothèques.

**TypeScript** est du JavaScript auquel on ajoute des types. L'éditeur et le compilateur détectent alors de nombreuses erreurs avant l'exécution. Le navigateur ne comprend pas TypeScript : l'outil de build le transforme en JavaScript.

**Angular CLI** est la commande `ng`. Elle crée un projet, lance le serveur de développement, produit le build de production et génère des fichiers (composants, services…).

Chaque version d'Angular exige des versions précises de Node.js et de TypeScript. Pour Angular v22, la page des versions indique Node.js `^22.22.3 || ^24.15.0 || ^26.0.0` et TypeScript `>=6.0.0 <6.1.0`. Node.js 20 n'est donc plus supporté.

**Exemple**

Le fichier `package.json` d'un projet généré relie ces outils : les scripts `npm` appellent la commande `ng`.

```json
{
  "scripts": {
    "ng": "ng",
    "start": "ng serve",
    "build": "ng build",
    "test": "ng test"
  },
  "devDependencies": {
    "@angular/cli": "^22.3.0",
    "typescript": "~6.0.2"
  }
}
```

Ainsi, `npm start` lance `ng serve`. La CLI est installée dans le projet, pas sur la machine.

**À retenir**

- Node.js et npm exécutent les outils ; TypeScript est le langage ; la CLI (`ng`) pilote le projet.
- Angular v22 demande Node.js 22 (à partir de 22.22.3), 24 (à partir de 24.15.0) ou 26 ; Node.js 20 n'est plus supporté.
- Angular v22 demande TypeScript 6.0.
- Les scripts de `package.json` (`npm start`, `npm run build`) sont le point d'entrée quotidien.

**Piège fréquent** — Travailler avec une version de Node.js non supportée : la CLI refuse de démarrer ou signale la version. Lisez le message, puis vérifiez `node --version`.

📖 Documentation officielle : [Versions](https://angular.dev/reference/versions) · [Angular CLI](https://angular.dev/tools/cli) · [Installation](https://angular.dev/installation)

## 1.3 Installer son environnement

**Définition** — Installer son environnement consiste à préparer Node.js, un éditeur et, dans cette formation, un gestionnaire de versions de Node.js. Un gestionnaire de versions permet d'avoir plusieurs versions de Node.js et d'en changer facilement, comme on change de clé selon la porte.

Cette formation utilise **fnm** (Fast Node Manager) sous Windows avec PowerShell. Il passe d'une version de Node.js à une autre, y compris automatiquement selon le dossier du projet.

Sous Windows PowerShell, la stratégie d'exécution par défaut interdit les scripts, profil compris. Sans réglage, le profil fnm n'est pas chargé et les commandes `npm` et `npx` sont bloquées. Autorisez d'abord les scripts locaux pour votre compte, une seule fois.

**Exemple**

Autorisation des scripts locaux pour l'utilisateur courant :

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

Installation de fnm avec `winget`, le gestionnaire de paquets de Windows :

```powershell
winget install Schniz.fnm
```

Le profil PowerShell est un script exécuté à chaque ouverture du terminal. Créez-le s'il n'existe pas, puis ouvrez-le :

```powershell
if (-not (Test-Path $profile)) { New-Item $profile -Force }
Invoke-Item $profile
```

Ajoutez cette ligne à la fin du profil. Elle active fnm à chaque ouverture de PowerShell, avec le changement automatique de version (`--use-on-cd`) :

```powershell
fnm env --use-on-cd --shell powershell | Out-String | Invoke-Expression
```

Après réouverture du terminal, installez la dernière version LTS (Long Term Support, version à support long) de Node.js, puis vérifiez :

```powershell
fnm install --lts
node --version
```

Pour épingler la version d'un projet, créez un fichier `.nvmrc` à sa racine. Avec `--use-on-cd`, fnm lit ce fichier (ou `.node-version`) en entrant dans le dossier. Cette commande produit le même fichier sous Windows PowerShell 5.1 et sous PowerShell 7 :

```powershell
node --version | Out-File -Encoding ascii .nvmrc
```

Windows PowerShell 5.1 et PowerShell 7 ont chacun leur profil. Configurez celui du shell que le terminal de VS Code utilise. Sous macOS et Linux, suivez le [README de fnm](https://github.com/Schniz/fnm), qui détaille l'installation et la ligne à ajouter au profil de votre shell.

Côté éditeur, utilisez **Visual Studio Code** avec l'extension **Angular Language Service**, maintenue par l'équipe Angular. Elle apporte l'autocomplétion, la détection d'erreurs et la navigation dans les templates.

**À retenir**

- Sous Windows : autoriser les scripts avec `Set-ExecutionPolicy`, puis `winget install Schniz.fnm`, puis la ligne `fnm env` dans le profil PowerShell.
- `fnm install --lts` installe la dernière version LTS de Node.js.
- Un fichier `.nvmrc` fixe la version de Node.js d'un projet ; fnm le lit avec `--use-on-cd`.
- Installez l'extension Angular Language Service dans VS Code.

**Piège fréquent** — Le message « l'exécution de scripts est désactivée sur ce système » signale que la stratégie d'exécution n'a pas été modifiée. Pensez aussi à rouvrir le terminal après la modification du profil.

📖 Documentation officielle : [fnm (README)](https://github.com/Schniz/fnm) · [Installation](https://angular.dev/installation) · [Local set-up](https://angular.dev/tools/cli/setup-local) · [Angular Language Service](https://angular.dev/tools/language-service)

## 1.4 Créer et lancer sa première application

**Définition** — La commande `ng new` crée un **workspace** : un dossier contenant l'application, sa configuration et ses dépendances. Dans cette formation, on la lance avec `npx`, sans installer la CLI globalement.

**npx** est un outil livré avec npm. Il télécharge le paquet demandé dans un cache, puis exécute son programme, sans rien installer de façon globale. Au premier lancement, npx demande confirmation avant de télécharger la CLI : répondez `y`.

Avec `@latest`, vous obtenez toujours la version la plus récente de la CLI. La documentation officielle présente aussi l'installation globale (`npm install -g @angular/cli`). Elle fige une version de la CLI sur la machine : l'approche `npx` évite ce décalage.

`ng new` pose trois questions, plus le nom du projet s'il n'est pas fourni :

- le système de styles (CSS par défaut ; aussi Tailwind CSS, Sass et Less) ;
- l'activation du rendu côté serveur et de la génération statique (non par défaut) ;
- les outils d'IA à configurer (aucun par défaut ; voir le chapitre 16).

Les réponses par défaut conviennent pour débuter. Le reste est réglé d'office : application zoneless, routing configuré, tests avec Vitest.

**Exemple**

```bash
npx @angular/cli@latest new my-app
cd my-app
npm start
```

Le serveur de développement compile l'application, surveille les fichiers et recharge la page à chaque modification. Ouvrez ensuite `http://localhost:4200/` dans le navigateur.

**À retenir**

- `npx @angular/cli@latest new my-app` crée le projet sans installation globale.
- `npm start` lance `ng serve` ; l'application répond sur `http://localhost:4200/`.
- Les options `--style`, `--ssr` et `--ai-config` répondent d'avance aux questions ; `--defaults` accepte toutes les valeurs par défaut.
- `ng new` génère par défaut des composants standalone et des fichiers sans suffixe `.component`.

**Piège fréquent** — Lancer `ng new` dans un dossier qui est déjà un workspace Angular. Créez le projet dans un dossier parent ordinaire.

📖 Documentation officielle : [Local set-up](https://angular.dev/tools/cli/setup-local) · [ng new](https://angular.dev/cli/new) · [npx](https://docs.npmjs.com/cli/v11/commands/npx)

## 1.5 Standalone et NgModules

**Définition** — Un composant **standalone** déclare lui-même ce dont il a besoin, via sa propriété `imports`. Un **NgModule** est l'ancienne organisation : une classe `@NgModule` qui regroupe des composants et configure leurs dépendances.

Avant la version 19, il fallait écrire `standalone: true` pour obtenir un composant standalone. Depuis la version 19, c'est la valeur par défaut. L'équipe Angular recommande les composants standalone pour tout nouveau code.

Vous croiserez encore des NgModules dans les projets existants. Savoir les lire suffit : ils ne servent plus à écrire du nouveau code. La [migration est détaillée en annexe](annexe-migration.md).

Depuis la version 19, un composant déclaré dans un NgModule porte `standalone: false` dans son décorateur. C'est ainsi qu'on le reconnaît.

**Exemple**

Avant (ancienne syntaxe) : le composant est déclaré dans un module, qui démarre l'application.

```ts
// src/app/app-module.ts
import { NgModule } from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';
import { App } from './app';

@NgModule({
  declarations: [App],
  imports: [BrowserModule],
  bootstrap: [App],
})
export class AppModule {}
```

Dans ce module, le décorateur du composant `App` contient `standalone: false`. Aujourd'hui, le composant est autonome et se déclare seul dans `imports` :

```ts
// src/app/profile/profile.ts
import { Component } from '@angular/core';
import { Avatar } from '../avatar/avatar';

@Component({
  selector: 'app-profile',
  imports: [Avatar],
  template: `<app-avatar />`,
})
export class Profile {}
```

**À retenir**

- Un composant est standalone par défaut depuis la version 19, sans écrire `standalone: true`.
- Un composant standalone liste ses dépendances dans `imports`.
- `standalone: false` signale un composant déclaré dans un NgModule.
- Les NgModules restent à savoir reconnaître dans les projets existants ; le nouveau code n'en utilise pas.

**Piège fréquent** — Copier un exemple trouvé en ligne qui contient `standalone: true` ou un `@NgModule` : il vient d'une version antérieure. Adaptez-le à la syntaxe actuelle.

📖 Documentation officielle : [NgModules](https://angular.dev/guide/ngmodules/overview) · [Anatomie d'un composant](https://angular.dev/guide/components)

## 1.6 Aperçu des concepts modernes : zoneless, OnPush, SSR

**Définition** — Trois notions structurent l'Angular moderne. Le mode **zoneless** (sans zone.js) change la façon dont Angular déclenche la mise à jour de l'écran : sans zone.js, ce sont les signaux et les événements du template qui préviennent Angular. La stratégie de détection de changements **OnPush** limite les vérifications. Le **rendu côté serveur** (SSR) génère le HTML sur le serveur.

Cette section est un aperçu ; chacune de ces notions est détaillée plus tard.

**Zoneless.** Historiquement, la bibliothèque zone.js surveillait tous les événements et toutes les tâches asynchrones. Elle déclenchait une vérification de l'écran à chaque fois, même inutilement. Depuis la version 21, le mode zoneless est le comportement par défaut.

Angular met l'écran à jour quand il reçoit une notification précise, par exemple quand un signal lu dans un template change (voir le chapitre 3).

**OnPush.** Depuis la version 22, OnPush est la stratégie par défaut : un composant n'est revérifié que dans certains cas, comme le changement d'un signal qu'il lit. L'ancienne stratégie, appelée `Default`, est dépréciée et s'appelle désormais `Eager`. Vous n'avez donc plus à écrire `changeDetection` dans vos composants.

**SSR.** Le serveur génère le HTML complet de la page. L'utilisateur voit le contenu sans attendre le JavaScript. L'**hydratation** rend ensuite cette page interactive dans le navigateur.

L'hydratation incrémentale est activée par défaut avec `provideClientHydration()` (voir le chapitre 13).

**Exemple**

Pour créer un projet avec le rendu côté serveur dès le départ :

```bash
npx @angular/cli@latest new my-app --ssr
```

Pour un projet existant, la commande `npx ng add @angular/ssr` ajoute le SSR.

**À retenir**

- Zoneless est le mode par défaut depuis la version 21.
- OnPush est la stratégie par défaut depuis la version 22 ; `Default` est déprécié au profit de `Eager`.
- Les signaux préviennent Angular qu'un template doit être rafraîchi (chapitre 3).
- Le SSR génère le HTML sur le serveur ; l'hydratation le rend interactif (chapitre 13).

**Piège fréquent** — Muter un objet en gardant la même référence, sans signal : avec OnPush, l'écran peut ne pas être rafraîchi. Passez par des signaux (chapitre 3).

📖 Documentation officielle : [Zoneless](https://angular.dev/guide/zoneless) · [OnPush](https://angular.dev/best-practices/skipping-subtrees) · [SSR](https://angular.dev/guide/ssr) · [Hydratation](https://angular.dev/guide/hydration) · [Hydratation incrémentale](https://angular.dev/guide/incremental-hydration)

## Récapitulatif

| Notion | En bref |
|---|---|
| Angular | Framework web à base de composants, avec routing, formulaires et injection de dépendances. |
| Node.js et npm | Exécutent les outils de développement ; Angular v22 exige Node.js 22 (à partir de 22.22.3), 24 (à partir de 24.15.0) ou 26. |
| TypeScript | Langage du projet ; Angular v22 demande TypeScript 6.0. |
| Angular CLI | La commande `ng` : crée, lance, construit, génère. |
| fnm | Gestionnaire de versions de Node.js ; `.nvmrc` fixe la version d'un projet. |
| Stratégie d'exécution | Sous Windows PowerShell, `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser`, une seule fois, sans droits administrateur. |
| `npx @angular/cli@latest new` | Crée un projet sans installer la CLI globalement. |
| `npm start` | Lance le serveur de développement sur `http://localhost:4200/`. |
| Standalone | Mode par défaut depuis la v19 ; le composant liste ses `imports`. |
| NgModule | Ancienne organisation, à savoir reconnaître ; ses composants portent `standalone: false`. |
| Zoneless et OnPush | Par défaut depuis les v21 et v22 ; les signaux et les événements du template préviennent Angular. |
| SSR et hydratation | HTML généré sur le serveur, puis rendu interactif dans le navigateur. |

## Pour aller plus loin

- [Installation](https://angular.dev/installation) : prérequis et première application.
- [Angular CLI](https://angular.dev/tools/cli) : présentation de la CLI et syntaxe des options.
- [Référence de la CLI](https://angular.dev/cli) : toutes les commandes `ng` et leurs options.
- [Versions compatibles](https://angular.dev/reference/versions) : versions de Node.js et de TypeScript par version d'Angular.
- [Documentation de fnm](https://github.com/Schniz/fnm) : installation et configuration sur chaque système.
