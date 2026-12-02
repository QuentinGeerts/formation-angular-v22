# Formation Angular v22 — Table des matières

> Basée sur la documentation officielle https://angular.dev (v22)
 
## Partie 1 — Fondamentaux

À la fin de cette partie, les stagiaires savent créer des composants qui affichent un état géré par des signaux et communiquent entre eux.

### 1. Introduction
- Présentation d'Angular
- L'écosystème : Node.js, TypeScript, Angular CLI
- Installer son environnement : Node.js LTS avec fnm, VS Code, Angular Language Service
- Créer et lancer sa première application (`ng new`, `npm start`)
- Standalone (par défaut) et NgModules (legacy)
- Aperçu des concepts modernes : zoneless (défaut depuis v21), OnPush (défaut depuis v22), SSR
- Documentation : https://angular.dev/overview · https://angular.dev/installation

### 2. Composants, architecture et bases des templates
- Structure du projet et chemin de démarrage (`index.html` → `main.ts` → `app.config.ts` → `App`)
- Anatomie d'un composant (`@Component`, selector, template, styles)
- Bases des templates : interpolation, event binding, `@if`, `@for` (avec `track`)
- Composer des composants (`imports`)
- Sélecteurs et styles (encapsulation)
- Architecture de dossiers : recommandations officielles (Style Guide), organisation d'entreprise (core / shared / features + lazy loading), monorepo (aperçu)
- **Exercice 1**
- Documentation : https://angular.dev/guide/components · https://angular.dev/style-guide

### 3. Signaux, les fondamentaux
- La notion de signal
- `signal()`, `set()`, `update()`
- `computed()` : dérivation, évaluation paresseuse et mémoïsation
- Signaux en lecture seule (`asReadonly()`)
- Les signaux dans un composant (et pourquoi c'est indispensable avec OnPush)
- **Exercice 2**
- Documentation : https://angular.dev/essentials/signals · https://angular.dev/guide/signals

### 4. Templates avancés
- Property, attribute, class et style bindings
- `@switch` et `@for` en détail (`$index`, `@empty`)
- Variables de template : `@let`
- Pipes (natifs et personnalisés)
- `ng-template` et `ng-container`
- Chargement différé : `@defer`
- **Exercice 3**
- Documentation : https://angular.dev/guide/templates

### 5. Communication entre composants
- `input()` et `input.required()` (transforms, alias)
- `output()`
- Two-way binding `[( )]` et `model()`
- Projection de contenu (`ng-content`)
- Host elements (propriété `host`)
- Requêtes sur les enfants (`viewChild`, `contentChild`)
- Cycle de vie des composants
- **Exercice 4**
- Documentation : https://angular.dev/guide/components/inputs · https://angular.dev/guide/components/outputs · https://angular.dev/guide/components/lifecycle

### 6. Directives
- Directives d'attribut natives (et pourquoi préférer `[class]` / `[style]` à `NgClass` / `NgStyle`)
- Créer une directive d'attribut personnalisée
- Directives structurelles personnalisées (avancé)
- Directive composition API (`hostDirectives`) (avancé)
- **Exercice 5**
- Documentation : https://angular.dev/guide/directives

---

## Partie 2 — Données et navigation

À la fin de cette partie, l'application fil rouge charge des données depuis une API, navigue entre plusieurs pages et gère des formulaires validés.

### 7. Services et injection de dépendances
- La notion de service
- `@Service()` et `inject()` (`@Service` impose `inject()`, pas d'injection par constructeur)
- Choisir entre `@Service` et `@Injectable`
- Partager un état avec des signaux
- Persister un état côté navigateur : `localStorage`, `sessionStorage`, cookies
- Providers : niveau composant, `InjectionToken`, factories (avancé)
- Contexte d'injection et injecteurs hiérarchiques (avancé)
- Injection asynchrone avec `injectAsync()` (avancé)
- **Exercice 6** : un `StorageService` (localStorage + signal + `effect`)
- Documentation : https://angular.dev/guide/di · https://angular.dev/guide/di/creating-and-using-services

### 8. HTTP
- Configurer HttpClient : injectable par défaut depuis v21 ; Fetch utilisé par défaut en v22 (`withXhr()` pour revenir à XMLHttpRequest)
- Introduction aux Observables : `subscribe()`, désabonnement
- Faire des requêtes : GET, POST, PUT, PATCH, DELETE
- Lecture réactive avec `httpResource`
- Interceptors
- **Exercice 7**
- Documentation : https://angular.dev/guide/http

### 9. Signaux avancés
- État dépendant : `linkedSignal`
- Réactivité asynchrone : `resource`
- Signaux debounced avec `debounced()` (expérimental)
- Effets de bord : `effect`, `afterRenderEffect` (et quand les éviter)
- Lecture sans dépendance : `untracked`
- **Exercice 8**
- Documentation : https://angular.dev/guide/signals/linked-signal · https://angular.dev/guide/signals/resource · https://angular.dev/guide/signals/effect · https://angular.dev/guide/signals/debounced

### 10. Routing
- Définir les routes (`provideRouter`)
- Afficher les routes : `<router-outlet>`
- Naviguer : `routerLink` et `Router`
- Lire l'état de la route (paramètres, query params)
- Redirections et page 404
- Stratégies de chargement (lazy loading)
- Guards : `CanActivate`, `CanActivateChild`, `CanDeactivate`, `CanMatch`
- Resolvers
- Data fetching avec les resources (route resources en developer preview)
- **Exercice 9**
- Documentation : https://angular.dev/guide/routing

### 11. Formulaires
- **Signal Forms** (recommandé pour les nouvelles applications, stable depuis v22)
  - Modèle de formulaire avec `signal()` et `form()`
  - Liaison avec `[formField]`
  - État des champs (`valid`, `touched`, `dirty`, `errors`…)
  - Validation (native, personnalisée, asynchrone avec appel HTTP)
  - Debounce d'un champ avec `debounce()`
  - Messages d'erreur utilisateur
  - Soumission du formulaire
- **Reactive Forms** (projets existants) : formulaires typés, validation
- **Template-driven Forms** (aperçu)
- **Exercice 10**
- Documentation : https://angular.dev/essentials/signal-forms · https://angular.dev/guide/forms

---

## Partie 3 — Aller plus loin

À la fin de cette partie, l'application fil rouge est testée, rendue côté serveur et prête à être déployée.

### 12. RxJS et interopérabilité
- Observables : principe et historique dans Angular (approfondissement du chapitre 8)
- `Subject` et `BehaviorSubject`
- Opérateurs RxJS essentiels
- Passerelles : `toSignal()` et `toObservable()`
- **Exercice 11**
- Documentation : https://angular.dev/ecosystem/rxjs-interop

### 13. SSR et hydratation
- SSR, SSG et rendu hybride
- Hydratation, dont l'hydratation incrémentale (activée par défaut en v22) et son lien avec `@defer`
- Attention : `localStorage`, `sessionStorage` et les cookies du navigateur n'existent pas côté serveur
- Documentation : https://angular.dev/guide/ssr

### 14. Testing
- Vitest et TestBed
- Tester un composant
- Tester un service et HttpClient (`HttpTestingController`)
- Tester le routing (`RouterTestingHarness`)
- **Exercice 12**
- Documentation : https://angular.dev/guide/testing

### 15. Déploiement
- Build de production (`ng build`)
- Déployer son application
- Documentation : https://angular.dev/tools/cli/deployment

### 16. Outils et références
- Angular DevTools et Angular CLI
- Angular Material et CDK
- Angular Aria (stable en v22)
- Store : NgRx Signal Store
- Angular et IA : serveur MCP de la CLI
- Documentation : https://angular.dev/tools/devtools · https://material.angular.dev

---

## Annexe — Migration pour développeurs expérimentés

| Avant | Maintenant (v22) |
|---|---|
| `@Input()` / `@Output()` | `input()` / `output()` / `model()` |
| `*ngIf` / `*ngFor` / `*ngSwitch` | `@if` / `@for` / `@switch` |
| NgModules | Composants standalone |
| Injection par constructeur | `inject()` |
| `@Injectable({ providedIn: 'root' })` | `@Service()` |
| `ChangeDetectionStrategy.Default` | `ChangeDetectionStrategy.Eager` (OnPush est le défaut) |
| Zone.js | Zoneless |
| Reactive Forms | Signal Forms |
| Karma / Jasmine | Vitest |

Documentation : https://angular.dev/update-guide
