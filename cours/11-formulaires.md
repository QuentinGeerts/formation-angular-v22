# 11. Formulaires

> **Objectifs** : à la fin de ce chapitre, vous savez construire un formulaire avec les Signal Forms (modèle, liaison, état, validation, debounce, erreurs, soumission) et vous reconnaissez les Reactive Forms et les Template-driven Forms dans un projet existant.
>
> **Prérequis** : chapitres 3, 8 et 9.

## Sommaire

- [11.1 Signal Forms : le modèle avec `signal()` et `form()`](#111-signal-forms--le-modèle-avec-signal-et-form)
- [11.2 Lier les champs avec `[formField]`](#112-lier-les-champs-avec-formfield)
- [11.3 L'état des champs](#113-létat-des-champs)
- [11.4 La validation](#114-la-validation)
- [11.5 Debounce d'un champ avec `debounce()`](#115-debounce-dun-champ-avec-debounce)
- [11.6 Les messages d'erreur](#116-les-messages-derreur)
- [11.7 La soumission](#117-la-soumission)
- [11.8 Reactive Forms](#118-reactive-forms)
- [11.9 Template-driven Forms (aperçu)](#119-template-driven-forms-aperçu)

## 11.1 Signal Forms : le modèle avec `signal()` et `form()`

**Définition** — Les Signal Forms sont le système de formulaires d'Angular fondé sur les signaux : un signal contient les données (le modèle). La fonction `form()` en dérive une arborescence de champs.

Angular propose trois systèmes de formulaires : Signal Forms, Reactive Forms et Template-driven Forms. La documentation indique que les Signal Forms conviennent aux nouvelles applications fondées sur les signaux, et qu'ils sont stables depuis la v22. Les Reactive Forms restent un choix solide pour l'existant.

Le modèle est un simple signal contenant un objet. La fonction `form()`, importée de `@angular/forms/signals`, prend ce signal et renvoie un `FieldTree` : un objet dont chaque propriété correspond à un champ du modèle. Le type de chaque champ est déduit du modèle.

Le modèle reste la source de vérité. Lire `loginModel()` donne toutes les données ; écrire dans un champ avec `value.set()` met à jour le modèle, et inversement.

**Exemple**

```ts
// src/app/login/login.ts
import { Component, signal } from '@angular/core';
import { form } from '@angular/forms/signals';

interface LoginData {
  email: string;
  password: string;
}

@Component({
  selector: 'app-login',
  template: `<p>Courriel saisi : {{ loginModel().email }}</p>`,
})
export class Login {
  protected readonly loginModel = signal<LoginData>({ email: '', password: '' });
  protected readonly loginForm = form(this.loginModel);
}
```

Un champ s'atteint avec la notation pointée : `loginForm.email`. Appelé comme une fonction, il donne son état : `loginForm.email().value()`.

**À retenir**

- Le modèle est un `signal()` qui contient un objet.
- `form(modèle)` crée l'arborescence de champs (`FieldTree`), importée de `@angular/forms/signals`.
- Accéder à un champ inexistant est une erreur de compilation.
- Les Signal Forms sont recommandés pour les nouvelles applications ; les Reactive Forms restent valables pour l'existant.

**Piège fréquent** — Initialiser un champ texte avec `undefined` ou `null` : donnez une valeur de départ adaptée au type (`''` pour une chaîne, `0` pour un nombre).

📖 Documentation officielle : [Signal Forms](https://angular.dev/essentials/signal-forms) · [Form models](https://angular.dev/guide/forms/signals/models) · [Vue d'ensemble](https://angular.dev/guide/forms/signals/overview)

## 11.2 Lier les champs avec `[formField]`

**Définition** — La directive `FormField` lie un champ du formulaire à un contrôle HTML (`<input>`, `<select>`, `<textarea>`) grâce à la syntaxe `[formField]`.

Pour l'utiliser, importez `FormField` depuis `@angular/forms/signals` et ajoutez-la au tableau `imports` du composant. Le binding garde le contrôle et le modèle synchronisés dans les deux sens. Saisir du texte modifie le modèle, et modifier le modèle met à jour l'affichage.

La directive recopie aussi certains états sur l'élément natif, comme `required`, `disabled` et `readonly`, lorsque c'est pertinent.

**Exemple**

```ts
// src/app/login/login.ts
import { Component, signal } from '@angular/core';
import { form, FormField } from '@angular/forms/signals';

@Component({
  selector: 'app-login',
  imports: [FormField],
  template: `
    <label>Courriel <input type="email" [formField]="loginForm.email" /></label>
    <label>Mot de passe <input type="password" [formField]="loginForm.password" /></label>
    <p>Vous avez saisi : {{ loginModel().email }}</p>
  `,
})
export class Login {
  protected readonly loginModel = signal({ email: '', password: '' });
  protected readonly loginForm = form(this.loginModel);
}
```

Le paragraphe se met à jour à chaque frappe, sans gestionnaire d'événement.

**À retenir**

- Importez `FormField` dans le composant qui contient les contrôles.
- `[formField]="loginForm.email"` remplace `[(ngModel)]` et `formControlName`.
- Pas besoin de `name` ni de module : tout passe par le modèle.
- Le type du contrôle HTML doit correspondre au type du champ (par exemple `type="number"` pour un nombre).

**Piège fréquent** — Oublier d'ajouter `FormField` aux `imports` : le template ne compile pas avec `[formField]`.

📖 Documentation officielle : [Signal Forms](https://angular.dev/essentials/signal-forms) · [Vue d'ensemble](https://angular.dev/guide/forms/signals/overview)

## 11.3 L'état des champs

**Définition** — Chaque champ, et le formulaire lui-même, expose son état sous forme de signaux : valeur, validité, interaction de l'utilisateur et disponibilité.

On lit l'état en appelant le champ comme une fonction : `loginForm.email()` renvoie un objet dont les propriétés sont des signaux. Il suffit ensuite de les appeler : `loginForm.email().touched()`.

| Signal | Signification |
|---|---|
| `value()` | Valeur courante (signal modifiable). |
| `valid()` | Toutes les règles passent et aucune validation asynchrone n'est en cours. |
| `invalid()` | Au moins une erreur existe. |
| `pending()` | Une validation asynchrone est en cours. |
| `touched()` | L'utilisateur est entré dans le champ puis en est sorti. |
| `dirty()` | L'utilisateur a modifié la valeur. |
| `errors()` | Liste des erreurs, avec `kind` et `message`. |
| `disabled()`, `readonly()`, `hidden()` | Disponibilité du champ. |

Appelé sur la racine (`loginForm()`), l'état résume tout le formulaire : `loginForm().invalid()` vaut `true` si un champ est invalide. Les méthodes `markAsTouched()` et `reset()` complètent l'ensemble : `reset()` efface les indicateurs `touched` et `dirty`, et peut recevoir de nouvelles données.

**Exemple**

```ts
// src/app/login/login.ts
import { Component, signal } from '@angular/core';
import { form, FormField, required } from '@angular/forms/signals';

@Component({
  selector: 'app-login',
  imports: [FormField],
  template: `
    <input [formField]="loginForm.email" />
    <p>Touché : {{ loginForm.email().touched() }} · Modifié : {{ loginForm.email().dirty() }}</p>
    <button [disabled]="loginForm().invalid()">Valider</button>
  `,
})
export class Login {
  protected readonly loginForm = form(signal({ email: '' }), (path) => {
    required(path.email);
  });
}
```

**À retenir**

- L'état d'un champ se lit en appelant le champ : `loginForm.email().valid()`.
- `loginForm` est le `FieldTree` ; `loginForm()` donne l'état de la racine.
- Préférez `invalid()` à `!valid()` : pendant une validation asynchrone, `valid()` vaut `false` sans qu'il y ait d'erreur.
- Les champs `disabled`, `readonly` et `hidden` n'influencent pas la validité du parent.

**Piège fréquent** — Oublier les parenthèses : `loginForm.email.touched` n'existe pas ; il faut écrire `loginForm.email().touched()`.

📖 Documentation officielle : [Field state management](https://angular.dev/guide/forms/signals/field-state-management) · [Signal Forms](https://angular.dev/essentials/signal-forms)

## 11.4 La validation

**Définition** — Les règles de validation se déclarent dans une fonction de schéma, passée en second argument de `form()`, avec des fonctions comme `required()` ou `email()`.

La fonction de schéma reçoit un objet de chemins (nommé ici `path`) qui reflète la forme du modèle. Chaque règle prend un chemin, parfois un paramètre, et des options dont un `message`. Toutes les règles s'exécutent à chaque changement : un champ peut donc cumuler plusieurs erreurs.

Règles intégrées : `required`, `email`, `min`, `max`, `minLength`, `maxLength`, `pattern`, `minDate` et `maxDate`. Pour une règle propre à l'application, `validate()` renvoie un objet d'erreur (`kind` et `message`) ou `null` quand le champ est valide. Une règle croisée lit un autre champ avec `valueOf()`.

La validation asynchrone avec appel HTTP passe par `validateHttp()` : `request` donne l'URL, `onSuccess` transforme la réponse en erreur ou en `null`, `onError` traite l'échec. Elle ne s'exécute qu'après les règles synchrones, et `pending()` vaut `true` pendant la requête.

**Exemple**

```ts
// src/app/signup/signup.ts
import { Component, signal } from '@angular/core';
import {
  form, FormField, required, email, minLength, validate, validateHttp,
} from '@angular/forms/signals';

@Component({
  selector: 'app-signup',
  imports: [FormField],
  template: `<input [formField]="signupForm.email" />`,
})
export class Signup {
  protected readonly model = signal({ email: '', password: '', confirm: '' });

  protected readonly signupForm = form(this.model, (p) => {
    required(p.email, { message: 'Le courriel est obligatoire' });
    email(p.email, { message: 'Courriel invalide' });
    minLength(p.password, 8, { message: '8 caractères minimum' });
    validate(p.confirm, ({ value, valueOf }) =>
      value() !== valueOf(p.password)
        ? { kind: 'mismatch', message: 'Les mots de passe diffèrent' }
        : null,
    );
    validateHttp(p.email, {
      request: ({ value }) => (value() ? `/api/check-email?email=${value()}` : undefined),
      onSuccess: (res: { taken: boolean }) =>
        res.taken ? { kind: 'taken', message: 'Courriel déjà utilisé' } : null,
      onError: () => ({ kind: 'network', message: 'Vérification impossible' }),
    });
  });
}
```

**À retenir**

- La validation se déclare une seule fois, dans le schéma passé à `form()`.
- `validate()` crée une règle personnalisée ; `valueOf()` lit un autre champ.
- `validateHttp()` gère la validation asynchrone (voir le [chapitre 8](08-http.md) pour HTTP).
- Les champs `hidden`, `disabled` et `readonly` ne sont pas validés.

**Piège fréquent** — Supposer que `required` rejette `0` ou un tableau vide : ils comptent comme présents. Utilisez `min()` ou `minLength()`.

📖 Documentation officielle : [Validation](https://angular.dev/guide/forms/signals/validation) · [Async operations](https://angular.dev/guide/forms/signals/async-operations)

## 11.5 Debounce d'un champ avec `debounce()`

**Définition** — La règle `debounce()` retarde l'écriture de la saisie dans le modèle, afin d'éviter un travail à chaque frappe (validation, requête).

Comme les autres règles, `debounce()` se déclare dans le schéma et prend un chemin. Le second argument peut être un nombre de millisecondes ou la chaîne `'blur'` (le modèle est mis à jour à la sortie du champ). Il peut aussi être une fonction personnalisée qui renvoie une promesse.

Quand l'utilisateur quitte le champ, la valeur en attente est écrite immédiatement dans le modèle. Rien n'est donc perdu.

À ne pas confondre avec `debounced()` du [chapitre 9](09-signaux-avances.md), qui retarde un signal. Pour un champ de formulaire, utilisez `debounce()` de `@angular/forms/signals`.

**Exemple**

```ts
// src/app/search/search.ts
import { Component, signal } from '@angular/core';
import { debounce, form, FormField } from '@angular/forms/signals';

@Component({
  selector: 'app-search',
  imports: [FormField],
  template: `
    <input [formField]="searchForm.query" />
    <p>Recherche : {{ model().query }}</p>
  `,
})
export class Search {
  protected readonly model = signal({ query: '' });

  protected readonly searchForm = form(this.model, (p) => {
    debounce(p.query, 300);
  });
}
```

Le paragraphe ne change que 300 ms après la dernière frappe.

**À retenir**

- `debounce(path.query, 300)` retarde la mise à jour du modèle de 300 ms.
- `debounce(path.query, 'blur')` attend la sortie du champ.
- Il s'agit d'une règle de schéma, importée de `@angular/forms/signals`.
- `validateHttp()` et `validateAsync()` acceptent une option `debounce`, qui retarde seulement leur requête.

**Piège fréquent** — Débouncer un champ puis lire le modèle immédiatement après la frappe : la valeur n'est pas encore à jour.

📖 Documentation officielle : [Async operations](https://angular.dev/guide/forms/signals/async-operations) · [Form logic](https://angular.dev/guide/forms/signals/form-logic)

## 11.6 Les messages d'erreur

**Définition** — Un message d'erreur s'affiche à partir du signal `errors()` du champ, lorsque le champ a été touché et qu'il est invalide.

Chaque erreur est un objet avec une propriété `kind`, le nom de la règle qui a échoué (`required`, `email`…). Une propriété `message` facultative reprend le texte défini dans les options de la règle.

Afficher les erreurs dès le chargement du formulaire est pénible pour l'utilisateur. On attend donc que le champ soit `touched()`, c'est-à-dire que l'utilisateur l'ait quitté une première fois.

**Exemple**

```ts
// src/app/login/login.ts
import { Component, signal } from '@angular/core';
import { email, form, FormField, required } from '@angular/forms/signals';

@Component({
  selector: 'app-login',
  imports: [FormField],
  template: `
    <input type="email" [formField]="loginForm.email" />
    @if (loginForm.email().touched() && loginForm.email().invalid()) {
      <ul>
        @for (error of loginForm.email().errors(); track error) {
          <li>{{ error.message }}</li>
        }
      </ul>
    }
  `,
})
export class Login {
  protected readonly loginForm = form(signal({ email: '' }), (p) => {
    required(p.email, { message: 'Le courriel est obligatoire' });
    email(p.email, { message: 'Entrez un courriel valide' });
  });
}
```

**À retenir**

- `errors()` renvoie un tableau d'objets `{ kind, message }`.
- Combinez `touched()` et `invalid()` dans un `@if`.
- Définissez les messages dans les options des règles, au même endroit que la règle.
- Le formulaire entier expose `errorSummary()` pour lister toutes les erreurs.

**Piège fréquent** — Afficher l'erreur dès que `invalid()` est vrai : l'utilisateur voit des erreurs avant d'avoir commencé à saisir.

📖 Documentation officielle : [Validation](https://angular.dev/guide/forms/signals/validation) · [Field state management](https://angular.dev/guide/forms/signals/field-state-management)

## 11.7 La soumission

**Définition** — La soumission envoie les données du formulaire une fois qu'aucune règle n'échoue. Elle passe par la fonction `submit()` ou, plus simplement, par la directive `FormRoot` et l'option `submission` de `form()`.

Avec `[formRoot]` sur la balise `<form>`, Angular désactive la validation native du navigateur, empêche la navigation par défaut et appelle `submit()` à l'envoi. L'option `submission.action` reçoit le champ racine et exécute votre envoi.

Le déroulement est le suivant. Les champs interactifs sont marqués comme touchés. Si une règle échoue, l'action ne s'exécute pas ; sinon elle s'exécute et `submitting()` vaut `true` pendant l'envoi.

Par défaut, une validation asynchrone encore en attente ne bloque pas l'envoi : l'option `ignoreValidators: 'none'` permet de l'attendre. Si l'action renvoie un objet d'erreur (par exemple une erreur serveur), il est attaché au champ concerné.

On peut aussi appeler `submit(form, action)` à la main : la fonction renvoie une promesse de booléen, `true` en cas de succès.

**Exemple**

```ts
// src/app/contact/contact.ts
import { Component, signal } from '@angular/core';
import { form, FormField, FormRoot, required } from '@angular/forms/signals';

@Component({
  selector: 'app-contact',
  imports: [FormField, FormRoot],
  template: `
    <form [formRoot]="contactForm">
      <input [formField]="contactForm.name" />
      <button type="submit" [disabled]="contactForm().submitting()">Envoyer</button>
    </form>
  `,
})
export class Contact {
  protected readonly contactForm = form(
    signal({ name: '' }),
    (p) => required(p.name),
    {
      submission: {
        action: async (field) => {
          console.log('Envoi de', field().value());
          return null;
        },
      },
    },
  );
}
```

**À retenir**

- `[formRoot]` sur `<form>` branche la soumission sur l'option `submission`.
- L'action ne s'exécute que si aucune règle n'a échoué. Une validation asynchrone encore en cours ne bloque pas l'envoi, sauf avec `ignoreValidators: 'none'`.
- `submitting()` évite les envois en double.
- Renvoyer `null` ou rien signale le succès ; renvoyer une erreur l'affiche sur le champ.

**Piège fréquent** — Écrire sa propre gestion de `(submit)` sans `preventDefault()` : la page se recharge. `FormRoot` s'en charge.

📖 Documentation officielle : [Form submission](https://angular.dev/guide/forms/signals/form-submission) · [Signal Forms](https://angular.dev/essentials/signal-forms)

## 11.8 Reactive Forms

**Définition** — Les Reactive Forms construisent le formulaire dans la classe du composant, avec des objets `FormControl` et `FormGroup`, et les relient au template par des directives.

C'est l'approche historique, toujours soutenue et stable. Vous la rencontrerez dans la plupart des projets existants. Les Reactive Forms reposent sur des Observables : `valueChanges` émet à chaque modification (voir le [chapitre 12](12-rxjs-interoperabilite.md)).

Le composant importe `ReactiveFormsModule`. Les contrôles sont typés : `new FormControl('')` est de type `FormControl<string | null>`.

L'option `nonNullable: true` retire `null`, et `FormBuilder.nonNullable` l'applique à tout un groupe. `FormBuilder` s'obtient avec `inject()`, et les validateurs viennent de `Validators`.

Dans le template, `[formGroup]` lie le groupe à la balise `<form>`, `formControlName` lie chaque champ, et `(ngSubmit)` réagit à l'envoi.

**Exemple**

```ts
// src/app/profile/profile.ts
import { Component, inject } from '@angular/core';
import { FormBuilder, ReactiveFormsModule, Validators } from '@angular/forms';

@Component({
  selector: 'app-profile',
  imports: [ReactiveFormsModule],
  template: `
    <form [formGroup]="profileForm" (ngSubmit)="onSubmit()">
      <input formControlName="firstName" />
      <input formControlName="email" type="email" />
      <button type="submit" [disabled]="profileForm.invalid">Enregistrer</button>
    </form>
  `,
})
export class Profile {
  private readonly fb = inject(FormBuilder);

  protected readonly profileForm = this.fb.nonNullable.group({
    firstName: ['', Validators.required],
    email: ['', [Validators.required, Validators.email]],
  });

  protected onSubmit(): void {
    console.log(this.profileForm.getRawValue());
  }
}
```

**À retenir**

- Importez `ReactiveFormsModule` depuis `@angular/forms`.
- `FormControl`, `FormGroup` et `FormBuilder` décrivent la structure ; `Validators` fournit les règles.
- `[formGroup]` et `formControlName` relient la classe au template.
- Choix recommandé pour l'existant, les formulaires complexes ou dynamiques.

**Piège fréquent** — Utiliser `formControlName` sans que la balise soit dans un `[formGroup]` : Angular lève une erreur à l'exécution.

📖 Documentation officielle : [Reactive forms](https://angular.dev/guide/forms/reactive-forms) · [Typed forms](https://angular.dev/guide/forms/typed-forms) · [Comparaison](https://angular.dev/guide/forms/signals/comparison)

## 11.9 Template-driven Forms (aperçu)

**Définition** — Les Template-driven Forms déclarent le formulaire presque entièrement dans le template, avec la directive `ngModel`, et conviennent aux formulaires très simples.

Le composant importe `FormsModule`. Chaque contrôle porte `[(ngModel)]`, lié à une propriété du composant, et un attribut `name` obligatoire : Angular s'en sert pour enregistrer le contrôle.

Les attributs HTML comme `required` sont interprétés par Angular. Une variable de template `#field="ngModel"` donne accès à l'état du contrôle (`valid`, `touched`…). Angular ajoute aussi des classes CSS comme `ng-invalid` et `ng-touched`.

Cette approche est la plus rapide à écrire, mais la plus difficile à tester et à faire évoluer. La documentation la recommande pour des besoins simples, comme un formulaire de connexion ou de recherche.

**Exemple**

```ts
// src/app/newsletter/newsletter.ts
import { Component } from '@angular/core';
import { FormsModule } from '@angular/forms';

@Component({
  selector: 'app-newsletter',
  imports: [FormsModule],
  template: `
    <form #f="ngForm" (ngSubmit)="subscribe()">
      <input name="email" type="email" required [(ngModel)]="email" #field="ngModel" />
      @if (field.invalid && field.touched) {
        <p>Courriel obligatoire.</p>
      }
      <button type="submit" [disabled]="f.invalid">S'abonner</button>
    </form>
  `,
})
export class Newsletter {
  protected email = '';

  protected subscribe(): void {
    console.log('Abonnement de', this.email);
  }
}
```

**À retenir**

- Importez `FormsModule` et utilisez `[(ngModel)]` avec un attribut `name`.
- `#f="ngForm"` et `#field="ngModel"` exposent l'état du formulaire et du contrôle.
- Adapté aux formulaires simples ; pour le reste, préférez les Signal Forms ou les Reactive Forms.

**Piège fréquent** — Oublier l'attribut `name` sur un contrôle qui utilise `ngModel` à l'intérieur d'un `<form>` : Angular ne peut pas l'enregistrer.

📖 Documentation officielle : [Template-driven forms](https://angular.dev/guide/forms/template-driven-forms) · [Vue d'ensemble des formulaires](https://angular.dev/guide/forms)

## Récapitulatif

| Notion | En bref |
|---|---|
| Signal Forms | Formulaires fondés sur un signal ; stables en v22, recommandés pour les nouvelles applications. |
| `form()` | Transforme un signal-modèle en arborescence de champs ; second argument : le schéma. |
| `[formField]` | Directive `FormField` qui lie un champ à un contrôle HTML. |
| État d'un champ | `value()`, `valid()`, `invalid()`, `pending()`, `touched()`, `dirty()`, `errors()`. |
| Validation | `required`, `email`, `min`, `max`, `minLength`, `pattern`, `validate()`, `validateHttp()`. |
| `debounce()` | Règle de schéma qui retarde l'écriture dans le modèle. |
| Messages d'erreur | `errors()` combiné à `touched()` et `invalid()` dans un `@if`. |
| Soumission | `[formRoot]` + option `submission`, ou fonction `submit()` ; `submitting()` pendant l'envoi. |
| Reactive Forms | `FormGroup`, `FormControl`, `FormBuilder`, `Validators` ; adaptés à l'existant et aux cas complexes. |
| Template-driven Forms | `FormsModule` et `ngModel` ; pour les formulaires simples. |

## Pour aller plus loin

- [Signal Forms (essentials)](https://angular.dev/essentials/signal-forms) : le parcours de base, du modèle à la soumission.
- [Comparaison des systèmes de formulaires](https://angular.dev/guide/forms/signals/comparison) : critères pour choisir entre Signal, Reactive et Template-driven.
- [Reactive forms](https://angular.dev/guide/forms/reactive-forms) : construire et valider un formulaire avec `FormGroup` et `FormBuilder`.
- [Form submission](https://angular.dev/guide/forms/signals/form-submission) : erreurs serveur, `onInvalid` et options de `submit()`.
