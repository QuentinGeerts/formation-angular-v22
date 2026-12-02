# 6. Directives

> **Objectifs** : à la fin de ce chapitre, vous connaissez les directives d'attribut fournies par Angular, savez en créer une, comprenez comment fonctionne une directive structurelle personnalisée et savez composer des comportements avec `hostDirectives`.
>
> **Prérequis** : chapitres 2 à 5.

## Sommaire

- [6.1 Directives d'attribut natives](#61-directives-dattribut-natives)
- [6.2 Créer une directive d'attribut](#62-créer-une-directive-dattribut)
- [6.3 Directives structurelles personnalisées (avancé)](#63-directives-structurelles-personnalisées-avancé)
- [6.4 Directive composition API (avancé)](#64-directive-composition-api-avancé)

## 6.1 Directives d'attribut natives

**Définition** — Une directive d'attribut change l'apparence ou le comportement d'un élément, d'un composant ou d'une autre directive. Elle se place sur un élément comme un attribut HTML.

Angular fournit plusieurs directives de ce type. `NgClass` et `NgStyle` (dans `@angular/common`) ajoutent des classes et des styles à partir d'un objet. `NgModel` (dans `@angular/forms`, via `FormsModule`) lie un champ de saisie à une valeur du modèle ; il relève des formulaires (chapitre 11).

Pour les classes et les styles, le Style Guide d'Angular recommande de préférer les bindings `[class]` et `[style]` aux directives `NgClass` et `NgStyle`. Il invoque un coût de performance supplémentaire et une meilleure lisibilité. Les pages API de ces deux directives suggèrent aussi les bindings natifs pour les cas simples, sans import supplémentaire.

**Exemple**

**Avant (ancienne syntaxe)**

```html
<!-- src/app/status-panel/status-panel.html : nécessite d'importer NgClass et NgStyle dans le composant -->
<div [ngClass]="{ highlight: isSelected(), disabled: isDisabled() }"
     [ngStyle]="{ 'max-width.px': width() }">
  Contenu
</div>
```

**Après**

```html
<!-- src/app/status-panel/status-panel.html : aucun import supplémentaire -->
<div [class.highlight]="isSelected()"
     [class.disabled]="isDisabled()"
     [style.max-width.px]="width()">
  Contenu
</div>
```

Les deux blocs montrent le même fichier, avant puis après la migration. La version « Après » utilise les bindings de la section 4.1 (voir le [chapitre 4](04-templates-avances.md)). Un objet passé à `[class]` ou à `[style]` fonctionne aussi.

**À retenir**

- `NgClass` et `NgStyle` viennent de `@angular/common` ; `NgModel` vient de `@angular/forms`.
- Préférez `[class]` et `[style]` : plus lisibles, sans import, moins coûteux.
- `NgClass` n'est pas déprécié ; la page API le présente comme stable.
- `NgModel` appartient à l'approche template-driven des formulaires.

**Piège fréquent** — `NgModel` est inactif tant que `FormsModule` n'est pas ajouté aux `imports` du composant.

📖 Documentation officielle : [Style Guide](https://angular.dev/style-guide) · [NgClass](https://angular.dev/api/common/NgClass) · [NgStyle](https://angular.dev/api/common/NgStyle) · [NgModel](https://angular.dev/api/forms/NgModel)

## 6.2 Créer une directive d'attribut

**Définition** — Une directive d'attribut personnalisée est une classe décorée par `@Directive`, dont le sélecteur est un attribut entre crochets, par exemple `[appHighlight]`. Elle regroupe un comportement DOM réutilisable.

Préfixez le sélecteur (ici `app`) pour éviter les collisions avec d'autres noms. Les événements de l'élément se déclarent dans la propriété `host`, comme pour un composant (voir la section 5.5). Une directive accepte des inputs avec `input()`.

Si l'input porte le même nom que le sélecteur (`appHighlight`), l'écriture `<p [appHighlight]="color">` à la fois applique la directive et fournit la valeur.

`inject()` demande à Angular un objet qu'il sait fournir (voir le chapitre 7). `ElementRef` donne accès à l'élément hôte de la directive. Injectez-le seulement si les bindings de `host` ne suffisent pas.

Quand c'est possible, liez un style ou une classe depuis `host` plutôt que de modifier `nativeElement` à la main. La commande `npx ng generate directive highlight` crée le fichier de la directive. Elle crée aussi un fichier de test, sauf si le projet désactive les tests dans ses réglages.

**Exemple**

```ts
// src/app/shared/highlight.ts
import { Directive, input, signal } from '@angular/core';

@Directive({
  selector: '[appHighlight]',
  host: {
    '(mouseenter)': 'isHovered.set(true)',
    '(mouseleave)': 'isHovered.set(false)',
    '[style.background-color]': 'isHovered() ? (appHighlight() || "yellow") : null',
  },
})
export class Highlight {
  readonly appHighlight = input('');
  protected readonly isHovered = signal(false);
}
```

```html
<!-- src/app/highlight-demo/highlight-demo.html (Highlight est ajouté aux imports de HighlightDemo) -->
<p appHighlight>Survolez-moi.</p>
<p [appHighlight]="'lightblue'">Couleur choisie.</p>
```

**À retenir**

- `@Directive` avec un sélecteur `[attribut]` crée une directive d'attribut.
- Préfixez le sélecteur et le nom de l'input avec `app`.
- La propriété `host` lie classes, styles et événements sans toucher au DOM à la main.
- `inject(ElementRef)` reste une solution de dernier recours.

**Piège fréquent** — Oublier d'ajouter la directive aux `imports` du composant qui l'utilise : l'attribut seul est ignoré sans message. Avec un binding (`[appHighlight]="…"`), la compilation échoue (NG8002).

📖 Documentation officielle : [Attribute directives](https://angular.dev/guide/directives/attribute-directives) · [Directives](https://angular.dev/guide/directives)

## 6.3 Directives structurelles personnalisées (avancé)

**Définition** — Une directive structurelle ajoute ou retire des parties du DOM. Elle s'applique à un fragment de template (`<ng-template>`) et décide de l'afficher ou non.

Elle injecte deux objets avec `inject()`. `TemplateRef` donne accès au contenu du fragment. `ViewContainerRef` désigne l'endroit du DOM où le fragment peut être affiché.

L'appel à `createEmbeddedView()` affiche le fragment ; son second argument est le contexte, dont la clé `$implicit` est lue par `let-valeur`.

Le préfixe `*` est un sucre syntaxique : Angular enveloppe l'élément dans un `<ng-template>`. La valeur principale de `*appRepeat="3"` va dans l'input `appRepeat`. Une clé nommée, par exemple `from`, irait dans l'input `appRepeatFrom`.

Une seule directive structurelle avec `*` est permise par élément. Imbriquez avec `<ng-container>` pour en combiner plusieurs (voir la section 4.5).

Le contrôle de type d'un contexte générique passe par la méthode statique `ngTemplateContextGuard`. Elle n'agit qu'à la compilation.

**Exemple**

```ts
// src/app/shared/repeat.ts
import { Directive, OnInit, TemplateRef, ViewContainerRef, inject, input } from '@angular/core';

@Directive({ selector: '[appRepeat]' })
export class Repeat implements OnInit {
  private readonly templateRef = inject(TemplateRef);
  private readonly viewContainer = inject(ViewContainerRef);

  readonly appRepeat = input.required<number>();

  ngOnInit(): void {
    for (let i = 0; i < this.appRepeat(); i++) {
      this.viewContainer.createEmbeddedView(this.templateRef, { $implicit: i + 1 });
    }
  }
}
```

```html
<!-- src/app/repeat-demo/repeat-demo.html : forme courte -->
<p *appRepeat="3; let n">Ligne {{ n }}</p>

<!-- Forme longue équivalente -->
<ng-template [appRepeat]="3" let-n>
  <p>Ligne {{ n }}</p>
</ng-template>
```

**À retenir**

- `TemplateRef` donne le contenu ; `ViewContainerRef` donne l'emplacement.
- `createEmbeddedView(template, contexte)` affiche le fragment.
- `*` est un raccourci pour envelopper l'élément dans un `<ng-template>`.
- Une seule directive structurelle `*` par élément.

**Piège fréquent** — Cet exemple affiche son contenu une seule fois, à l'initialisation. Il ne réagit pas aux changements ultérieurs de l'input ; pour cela, il faut gérer la réactivité (voir le [chapitre 9](09-signaux-avances.md)).

📖 Documentation officielle : [Structural directives](https://angular.dev/guide/directives/structural-directives)

## 6.4 Directive composition API (avancé)

**Définition** — La composition de directives permet à un composant ou à une directive d'appliquer d'autres directives sur son élément hôte, grâce à la propriété `hostDirectives`. On réutilise ainsi un comportement sans héritage de classes.

Angular crée une instance de chaque directive listée et applique ses bindings d'hôte. Les directives listées peuvent elles-mêmes en lister d'autres, ce qui permet de composer en couches.

Par défaut, les inputs et outputs des directives hôtes ne sont pas exposés. Pour les rendre accessibles, remplacez la classe, dans le tableau, par un objet avec `directive`, `inputs` et `outputs`. La notation `'nom: alias'` renomme l'input pour les consommateurs.

Contraintes : la composition est statique (déterminée à la compilation) ; la directive listée doit être standalone ; son sélecteur est ignoré. Les directives hôtes s'exécutent avant l'hôte : l'hôte peut donc écraser leurs bindings.

**Exemple**

```ts
// src/app/shared/info-card.ts
import { Component } from '@angular/core';
import { Highlight } from './highlight';

@Component({
  selector: 'app-info-card',
  hostDirectives: [
    {
      directive: Highlight,
      inputs: ['appHighlight: highlightColor'],
    },
  ],
  template: `<ng-content />`,
})
export class InfoCard {}
```

```html
<!-- src/app/info-card-demo/info-card-demo.html -->
<app-info-card highlightColor="lightgreen">Carte survolable.</app-info-card>
```

**À retenir**

- `hostDirectives` applique d'autres directives sur l'élément hôte.
- Inputs et outputs ne sont exposés que s'ils sont listés, avec alias possible.
- La composition est statique et ne concerne que des directives standalone.
- L'hôte s'exécute après ses directives hôtes et peut écraser leurs bindings.

**Piège fréquent** — Oublier d'exposer l'input : le consommateur ne peut alors pas configurer la directive composée.

📖 Documentation officielle : [Directive composition API](https://angular.dev/guide/directives/directive-composition-api)

## Récapitulatif

| Notion | En bref |
|---|---|
| Directive d'attribut | Modifie l'apparence ou le comportement d'un élément existant. |
| `NgClass` / `NgStyle` | Directives natives ; préférez `[class]` et `[style]`. |
| `@Directive` | Décorateur avec un sélecteur `[attribut]` préfixé. |
| `host` | Lie classes, styles et événements à l'élément hôte. |
| Directive structurelle | Utilise `TemplateRef` et `ViewContainerRef` pour ajouter ou retirer du DOM. |
| `*` | Sucre syntaxique qui enveloppe l'élément dans un `<ng-template>`. |
| `hostDirectives` | Compose des directives sur l'hôte, inputs et outputs exposés explicitement. |

## Pour aller plus loin

- [Directives](https://angular.dev/guide/directives) : les trois types de directives.
- [Attribute directives](https://angular.dev/guide/directives/attribute-directives) : création pas à pas d'une directive d'attribut.
- [Structural directives](https://angular.dev/guide/directives/structural-directives) : contexte, désucrage de `*` et gardes de type.
- [Directive composition API](https://angular.dev/guide/directives/directive-composition-api) : ordre d'exécution et contraintes.
