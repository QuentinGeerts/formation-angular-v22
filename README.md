# Formation Angular v22

Projet fil rouge de la formation Angular v22 : supports de cours théoriques, démonstrations et exercices.

Projet généré avec [Angular CLI](https://angular.dev/tools/cli) 22.3.0.

## Prérequis

- **Node.js LTS**.
- **VS Code** avec l'extension **Angular Language Service**.
- L'Angular CLI n'est **pas** installé globalement : on passe par les scripts npm ou par `npx ng`.

Sous Windows PowerShell 5.1, autorisez l'exécution des scripts (profil fnm, `npx`) :

```powershell
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
```

## Installation

```bash
npm install
```

## Commandes

| Action                                                     | Commande                          |
| ---------------------------------------------------------- | --------------------------------- |
| Lancer le serveur de développement (http://localhost:4200) | `npm start`                       |
| Construire l'application (dossier `dist/`)                 | `npm run build`                   |
| Construire en continu (mode développement)                 | `npm run watch`                   |
| Générer un composant                                       | `npx ng generate component <nom>` |
| Lister les générateurs disponibles                         | `npx ng generate --help`          |

> Les tests unitaires (Vitest) ne sont pas encore configurés : le projet a été créé avec `--skip-tests`. Ils seront mis en place au chapitre 14.

## Organisation

```
formation-angular-v22/
├── cours/                 # Supports théoriques : un fichier par chapitre + annexe
├── src/
│   ├── app/
│   │   ├── core/          # Éléments en un seul exemplaire (layout : header, footer, menu…)
│   │   ├── shared/        # Éléments réutilisables, sans logique métier
│   │   └── features/      # Démonstrations et exercices, un dossier par sujet
│   ├── index.html
│   ├── main.ts
│   └── styles.css
├── public/                # Fichiers statiques
└── angular.json
```

## Supports de cours

| Partie                    | Chapitres                                                                                                                                                                                                                                                                                                                                                                                          |
| ------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1 — Fondamentaux          | [1. Introduction](cours/01-introduction.md) · [2. Composants, architecture et bases des templates](cours/02-composants-architecture-templates.md) · [3. Signaux, les fondamentaux](cours/03-signaux-fondamentaux.md) · [4. Templates avancés](cours/04-templates-avances.md) · [5. Communication entre composants](cours/05-communication-composants.md) · [6. Directives](cours/06-directives.md) |
| 2 — Données et navigation | [7. Services et injection de dépendances](cours/07-services-injection-dependances.md) · [8. HTTP](cours/08-http.md) · [9. Signaux avancés](cours/09-signaux-avances.md) · [10. Routing](cours/10-routing.md) · [11. Formulaires](cours/11-formulaires.md)                                                                                                                                          |
| 3 — Aller plus loin       | [12. RxJS et interopérabilité](cours/12-rxjs-interoperabilite.md) · [13. SSR et hydratation](cours/13-ssr-hydratation.md) · [14. Testing](cours/14-testing.md) · [15. Déploiement](cours/15-deploiement.md) · [16. Outils et références](cours/16-outils-references.md)                                                                                                                            |
| Annexe                    | [Migration pour développeurs expérimentés](cours/annexe-migration.md)                                                                                                                                                                                                                                                                                                                              |

## Documentation officielle

- [angular.dev](https://angular.dev)
- [Angular CLI](https://angular.dev/tools/cli)
- [Style Guide](https://angular.dev/style-guide)
