---
name: aurora
description: Create and maintain Aurora applications and framework code. Use for components, custom elements, templates, directives, pipes, forms, signals, reactivity, host bindings and listeners, events, routing outlets, Shadow DOM, slots, services, and Aurora CLI/build workflows.
license: MIT
metadata:
  version: '1.0'
---

# Aurora Developer Guidelines

## Start by checking the repository and Aurora version

Aurora APIs and template syntax can vary by release. Before generating code:

1. Read `package.json`, the relevant package exports, and nearby examples.
2. Prefer APIs demonstrated in the repository over assumptions from Angular or other frameworks.
3. If an API is unclear, trace `@ibyar/aurora` exports into `src/aurora/index.ts` and the owning `src/<area>/index.ts`.
4. Keep framework implementation changes separate from application usage changes.

The repository examples are primarily under `example/src/`. Use the closest example as the source of syntax and lifecycle behavior.

## Components

Aurora components are custom-element-oriented and use decorator metadata:

```ts
import { Component } from '@ibyar/aurora';

@Component({
  selector: 'hello-app',
  template: `<p>Hello {{ name }}</p>`
})
export class HelloApp {
  name = 'Aurora';
}
```

Use `@Component({ selector, template, imports, ... })`. Add child components, directives, and pipes to `imports` when required. Read the parent/module example because dependencies are not necessarily global.

Custom-element/component metadata may include `extend`, `formAssociated`, `encapsulation`, `shadowRootInit`, and `disabledFeatures`. Use them only according to a repository example and native/custom-element constraints.

Lifecycle names used in Aurora examples include `onInit()`, `onDestroy()`, `afterViewInit()`, and related view lifecycle interfaces. Clean up timers, subscriptions, effects, listeners, and created views.

Do not run view-child-dependent work in `onInit()` if the repository demonstrates that it belongs in a later view lifecycle phase.

## Templates

Aurora combines custom-element concepts with framework-specific template syntax. Verify exact syntax in nearby examples:

- interpolation: `{{ expression }}`;
- property binding: `[property]="expression"`;
- event binding: `(event)="handler()"` or `@event="handler()"` where demonstrated;
- two-way binding: `[(property)]="model"` where supported;
- structural directives: `*forOf="..."`, `*if="..."`, and related syntax;
- block control flow: `@for(...) {}`, `@if(...) {}`, `@else`, `@empty`, and `@let`.

Do not treat Angular, Vue, React, or another framework's template syntax as Aurora syntax unless Aurora source/tests/examples prove it.

Find a working example of the intended directive/control-flow/binding shape before introducing a new pattern.

## Signals and reactivity

Aurora signals are object-like reactive values:

```ts
import { computed, effect, signal } from '@ibyar/aurora';

count = signal(0);
double = computed(() => this.count.get() * 2);

increment(): void {
  this.count.update(value => value + 1);
}

reset(): void {
  this.count.set(0);
}
```

Common operations:

- read with `get()`;
- replace with `set(value)`;
- transform with `update(fn)`;
- derive with `computed()`;
- observe/react with `effect()`;
- use `lazy()` and `untracked()` only according to the installed API and repository examples.

Use `.get()` for imperative reads/comparisons. Do not assume every template expression requires `.get()`; follow repository examples and the compiled/template behavior.

Keep derived values in `computed()`, keep effects small and destroy them when owned, and prefer explicit immutable updates for arrays/objects where clear new references are needed:

```ts
items = signal<Item[]>([]);

append(item: Item): void {
  this.items.update(current => [...current, item]);
}
```

Use `untracked()` only for intentional non-tracked reads. `effect()` cleanup should match Aurora's effect return API.

Some components use `zone: 'manual'`. If asynchronous work requires it, use `ChangeDetectorRef.markForCheck()` only where demonstrated rather than applying manual change detection universally:

```ts
private cd = inject(ChangeDetectorRef);

async load(): Promise<void> {
  this.items = await fetchItems();
  this.cd.markForCheck();
}
```

## Inputs and outputs

```ts
import { input, output } from '@ibyar/aurora';

readonly name = input('default');
readonly requiredName = input.required();
readonly saved = output<string>();

save(): void {
  this.saved.emit(this.requiredName.get());
}
```

Use aliases where the public template name differs:

```ts
readonly name = input('default', { alias: 'external-name' });
```

Read inputs through the Aurora input API in imperative code unless the target version/example uses a different template integration.

## Host bindings, listeners, and events

Use `@HostBinding(hostProperty)` for a component/directive host property:

```ts
import { Component, HostBinding, HostListener } from '@ibyar/aurora';

@Component({
  selector: 'host-color',
  extend: 'div',
  template: `<p>Host color</p>`
})
export class HostColor {
  @HostBinding('style.background-color')
  selectedColor = '';

  @HostListener('click', '$event')
  onHostClick(event: Event): void {
    // handle event
  }
}
```

Narrow DOM event targets in TypeScript:

```ts
onInput(event: Event): void {
  const input = event.target as HTMLInputElement;
  this.value = input.value;
}
```

Template events commonly use `$event`, for example `$event.target.value`. Aurora examples use parenthesized and `@` event syntax; verify the syntax in the target source/build.

For direct custom DOM events, set `bubbles` and `composed` intentionally for Shadow DOM boundaries. For Aurora component outputs, use `output<T>()` and `emit(...)`, and verify parent listener syntax in examples rather than assuming Angular output semantics.

Clean up manually registered DOM listeners in `onDestroy()` and use the same named listener reference for add/remove.

## Directives

Attribute directives do not begin with `*` and should extend `AttributeDirective`; structural directives begin with `*` and should extend `StructuralDirective`.

```ts
import { AttributeDirective, Directive, HostListener } from '@ibyar/aurora';

@Directive({ selector: 'highlight', exportAs: 'highlight' })
export class HighlightDirective extends AttributeDirective {
  @HostListener('mouseover')
  highlight(): void {
    this.el.style.outline = '2px solid red';
  }
}
```

Structural directives can use `templateRef` and `viewContainerRef`:

```ts
import {
  Directive,
  OnDestroy,
  OnInit,
  StructuralDirective
} from '@ibyar/aurora';

@Directive({ selector: '*panel', imports: [PanelComponent] })
export class PanelDirective extends StructuralDirective implements OnInit, OnDestroy {
  onInit(): void {
    this.viewContainerRef.createEmbeddedView(this.templateRef);
  }

  onDestroy(): void {
    this.viewContainerRef.clear();
  }
}
```

`@Directive(...)` options include `selector`, `exportAs`, `zone`, `successors`, and `imports`. Aliased directive inputs should be read/written through Aurora input APIs. Destroy effects/subscriptions and clear created views.

Framework directives belong in the owning package barrel and package exports; application directives must be available through `imports`/module registration.

## Pipes

Synchronous pipe:

```ts
import { Pipe, PipeTransform } from '@ibyar/aurora';

@Pipe({ name: 'double' })
export class DoublePipe implements PipeTransform<number, number> {
  transform(value: number): number {
    return value * 2;
  }
}
```

Aurora examples use pipeline syntax:

```html
{{ count |> double }}
{{ items |> slice:1:3 }}
{{ object |> keyvalue |> json }}
```

Arguments are repository/pipeline syntax examples; verify colon-separated argument behavior rather than assuming another template engine. Chained pipes pass the previous output to the next input.

Custom pipes need `@Pipe({ name })`, `PipeTransform`, availability in the component/template imports/module, and exports from the owning package barrel. For async pipes, inspect Aurora's `AsyncPipeTransform` and async pipe implementation and clean up subscriptions on destroy.

Handle null/undefined and invalid input explicitly; preserve overloads if string/array/null behavior differs.

## Forms

Aurora has multiple form approaches. Use one intentionally.

### Native/custom-element form-associated controls

Use native `name` attributes and `FormData` for native submission:

```ts
@HostListener('submit', ['$event'])
onSubmit(event: Event): void {
  event.preventDefault();
  const formData = new FormData(event.target as HTMLFormElement);
  // collect entries
}
```

A form-associated component can use `formAssociated: true` and `formValue`:

```ts
@Component({
  selector: 'custom-input',
  template: `<input [(value)]="numberValue">`,
  formAssociated: true
})
export class CustomInput {
  numberValue = formValue(99);
}
```

For the `ValueControl<T>` contract, implement `writeValue(...)`, `registerOnChange(...)`, and disabled-state handling where applicable. The advanced example may attach `formAssociated: CustomInputValueControl`; do not assume that inline `formAssociated: true` and external control metadata are interchangeable.

### FormBuilder and FormGroup

Aurora also exports form classes from `@ibyar/forms`:

```ts
import { inject, Component, OnInit } from '@ibyar/aurora';
import { FormBuilder, FormGroup, Validators } from '@ibyar/forms';

@Component({
  selector: 'user-form',
  template: `<form [formGroup]="group">...</form>`
})
export class UserForm implements OnInit {
  private fb = inject(FormBuilder);
  group: FormGroup<any>;

  onInit(): void {
    this.group = this.fb.group({
      name: this.fb.control('', { validators: [Validators.required()] }),
      age: this.fb.control(15)
    });
  }
}
```

Use `control`, `group`, and `array` from `FormBuilder` and inspect `GroupeControls`, `ArrayControls`, `FormControl`, `FormGroup`, and `FormArray` for exact generics. Read `example/src/form-group/form-group.component.ts` and do not assume Angular's complete reactive forms behavior.

For native submission, keep `name` attributes and use `FormData`; for custom controls, make reset, disabled, and change callback behavior explicit.

## Dependency injection

Aurora uses `@Service`, `inject()`, and provider metadata. Read the owning framework/service example before introducing provider scopes:

```ts
@Service()
export class AppStateService {
  // state
}

class Feature {
  state = inject(AppStateService);
}
```

Do not assume Angular `providedIn`, hierarchy, or injection-context behavior unless Aurora source proves it.

## Shadow DOM and slots

Use `encapsulation: 'shadow-dom'` and `shadowRootInit` for the repository's Shadow DOM patterns. Automatic slots use native `<slot>`; manual slots require manual `slotAssignment` and `slot.assign(...)`. Listen to `slotchange` and account for view-query timing.

Template refs/view queries are unavailable at the initialization phase shown by examples and are established later (for example `afterViewInit()`).

## Routing and async data

Aurora's current repository router surface includes structural outlet directives such as `*router-outlet`, `*component-outlet`, and `*lazy-outlet`. Verify their exact input shape:

- component outlet expects a component type;
- router outlet expects route data with `selector`;
- lazy outlet caches/adopts/moves component views.

Do not present them as a full URL/history/guard router unless repository source proves those features exist.

For fetch, handle response status, loading/error state, stale/destroyed results, and cancellation. In manual-zone components, mark for check after async state assignment when required.

## Framework implementation changes

When changing framework source:

1. identify the owning package under `src/<area>/`;
2. inspect `src/<area>/index.ts` and `src/aurora/index.ts`;
3. inspect relevant `tsconfig.json` project references;
4. change source rather than generated `packages/*` output;
5. update examples/tests and public barrels;
6. run the narrowest package/build and then broader builds.

Common areas:

- `core/`: components, directives, binding, lifecycle, DI, views;
- `decorators/`: decorator metadata;
- `elements/` and `html/`: DOM/HTML/template AST;
- `expressions/`: expression/reactive scope/signals;
- `platform/`: patch/diff/render support;
- `cli/`: compiler/TypeScript transforms/loaders;
- `forms/`, `router/`, `pipes/`, `directives/`: feature packages.

## Validation

Use the narrowest relevant command:

- example TypeScript: `npm run build:example`;
- Aurora/example compile: `npm run ibyar:example`;
- package/source builds: relevant package scripts or `npm run build:src`;
- full repository: `npm run build`.

Confirm root and `example/package.json` scripts before running. Test browser behavior for DOM, Shadow DOM, events, slots, forms, and control-flow syntax. Report unrelated dirty files and do not revert them.
