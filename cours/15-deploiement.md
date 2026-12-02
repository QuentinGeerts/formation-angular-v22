# 15. Déploiement

> **Objectifs** : à la fin de ce chapitre, vous savez produire le build de production d'une application Angular, en comprendre le contenu et la publier sur un hébergement statique ou un serveur Node.js.
>
> **Prérequis** : chapitre 1.

## Sommaire

- [15.1 Le build de production](#151-le-build-de-production)
- [15.2 Déployer son application](#152-déployer-son-application)

## 15.1 Le build de production

**Définition** — Le build de production transforme votre code TypeScript et vos templates en fichiers JavaScript, CSS et HTML optimisés, prêts à être servis par un serveur web.

La commande est `ng build`, que vous lancez dans un projet de la formation avec `npm run build`. Elle compile le TypeScript, puis regroupe (bundle) et minifie la sortie.

Dans `angular.json`, la cible `build` désigne un builder, c'est-à-dire le programme de la CLI qui exécute la tâche. Les applications créées par `ng new` utilisent le builder `@angular/build:application`.

`ng build` utilise par défaut la configuration `production` (`"defaultConfiguration": "production"` dans `angular.json`). L'option `optimization` y est activée.

Elle minifie les scripts et les styles, et applique le tree-shaking (suppression du code jamais utilisé). Elle élimine le code mort et inline le CSS critique et les polices.

La sortie est écrite dans `dist/<nom-du-projet>/`. Les fichiers à publier se trouvent dans le sous-dossier `browser` (`dist/my-app/browser/`). Une application SSR (chapitre 13) produit aussi un dossier `server`.

Le **hachage des noms de fichiers** (cache-busting) ajoute une empreinte au nom (`main-4F2A9C.js`). Le navigateur recharge alors un fichier dès que son contenu change.

Il se règle avec l'option `outputHashing` (`all`, `bundles`, `media` ou `none`). La configuration `production` générée par `ng new` la règle sur `all` ; sans elle, l'option vaut `none`.

**Exemple**

```bash
npm run build
```

```json
{
  "configurations": {
    "production": {
      "budgets": [
        {
          "type": "initial",
          "maximumWarning": "500kB",
          "maximumError": "1MB"
        }
      ],
      "outputHashing": "all"
    }
  }
}
```

Les **budgets** fixent des seuils de taille. Au-delà de `maximumWarning`, le build avertit ; au-delà de `maximumError`, il échoue.

Le type `initial` mesure le total chargé au démarrage. Un second budget, `anyComponentStyle` (`4kB` et `8kB` dans un projet généré), surveille la taille des styles de chaque composant. Les tailles s'expriment en `b`, `kb`, `mb` ou en pourcentage d'une base.

Pour varier des valeurs selon la cible (par exemple l'URL d'une API), la commande `npx ng generate environments` crée `src/environments/` et configure les `fileReplacements`. `environment.ts` sert par défaut pour la production, `environment.development.ts` pour le développement. Ces fichiers sont intégrés au code client : n'y mettez jamais de secret.

**À retenir**

- `npm run build` (`ng build`) utilise la configuration `production` par défaut.
- Le build minifie, applique le tree-shaking et inline le CSS critique.
- Publiez le contenu de `dist/<projet>/browser/`.
- Les budgets font échouer le build quand l'application devient trop lourde.

**Piège fréquent** — Mettre une clé d'API dans `environment.ts` : ce fichier est embarqué dans le JavaScript envoyé aux visiteurs, donc lisible par tous.

📖 Documentation officielle : [Building Angular apps](https://angular.dev/tools/cli/build) · [ng build](https://angular.dev/cli/build) · [Workspace configuration](https://angular.dev/reference/configs/workspace-config) · [Configuring application environments](https://angular.dev/tools/cli/environments)

## 15.2 Déployer son application

**Définition** — Déployer, c'est copier le résultat du build sur un serveur ou un service d'hébergement, et le configurer pour qu'il serve correctement l'application.

**Hébergement statique.** Copiez `dist/my-app/browser/` sur un serveur web ou un CDN. Si l'application utilise le routeur, configurez le serveur pour renvoyer `index.html` quand le fichier demandé n'existe pas. Sans cela, ouvrir directement `/users/42` donne une erreur 404, car seul le routeur Angular sait l'afficher. Avec un prérendu en `outputMode: "static"` (chapitre 13), le fallback devient `index.csr.html`.

**`ng deploy`.** Cette commande exécute le builder `deploy` du projet. Pour la plupart des plateformes, vous ajoutez d'abord un builder avec `ng add`, qui met à jour `angular.json`. Vercel passe par sa propre CLI.

| Plateforme | Commande |
|---|---|
| Firebase Hosting | `ng add @angular/fire` |
| Vercel | `vercel init angular` |
| Netlify | `ng add @netlify-builder/deploy` |
| GitHub Pages | `ng add angular-cli-ghpages` |
| Amazon S3 | `ng add @jefiozie/ngx-aws-deploy` |

**Serveur Node.js (SSR).** Copiez `dist/my-app/browser/` et `dist/my-app/server/` sur le serveur, puis lancez `node dist/my-app/server/server.mjs`.

**Chemin de base.** Si l'application n'est pas servie à la racine du domaine (par exemple `/mon-app/`), l'option `--base-href` de `ng build` écrit cette URL dans la balise `<base href>` d'`index.html`. La documentation de déploiement recommande `<base href>` plutôt que `--deploy-url`, réservé à des cas particuliers (CDN, Angular Elements).

**Exemple**

```bash
# Firebase : installation du builder, puis déploiement
npx ng add @angular/fire
npx ng deploy

# Application servie dans un sous-dossier
npx ng build --base-href /mon-app/

# Application SSR : lancement du serveur Node.js
node dist/my-app/server/server.mjs
```

**À retenir**

- Une application statique se publie en copiant `dist/<projet>/browser/`.
- Avec le routeur, redirigez toute URL inconnue vers `index.html`.
- `ng deploy` s'appuie sur un builder ajouté par `ng add`.
- Une application SSR se lance avec `node dist/<projet>/server/server.mjs`.

**Piège fréquent** — Publier l'application dans un sous-dossier sans `--base-href` : le navigateur cherche les scripts et les styles à la racine du domaine et ne les trouve pas.

📖 Documentation officielle : [Deployment](https://angular.dev/tools/cli/deployment) · [ng build](https://angular.dev/cli/build)

## Récapitulatif

| Notion | En bref |
|---|---|
| `npm run build` | Lance `ng build` avec la configuration `production` par défaut. |
| Optimisations | Minification, tree-shaking, élimination du code mort, CSS critique inline. |
| `dist/<projet>/browser` | Dossier à publier sur un hébergement statique. |
| Hachage des fichiers | Empreinte dans le nom (`outputHashing`) pour renouveler le cache. |
| Budgets | Seuils de taille : avertissement ou échec du build. |
| `ng generate environments` | Crée les fichiers d'environnement et les `fileReplacements`. |
| Fallback `index.html` | Nécessaire pour les routes d'une application statique. |
| `ng deploy` | Déploie via un builder installé avec `ng add`. |
| `--base-href` | Écrit la balise `<base href>` si l'application n'est pas à la racine. |

## Pour aller plus loin

- [Deployment](https://angular.dev/tools/cli/deployment) : hébergement statique, `ng deploy`, serveur Node.js.
- [Building Angular apps](https://angular.dev/tools/cli/build) : builder, budgets, optimisations.
- [Configuring application environments](https://angular.dev/tools/cli/environments) : fichiers d'environnement et `fileReplacements`.
