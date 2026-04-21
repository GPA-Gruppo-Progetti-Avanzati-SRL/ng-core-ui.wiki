# FormShell (`core-form-shell`)

Sistema dichiarativo per form basato su **Angular Signal Forms** (`@angular/forms/signals`). Si dichiara il modello, i validatori e la UI in un unico posto con `withFields()` — la shell gestisce la griglia responsive, i valori, la validazione e il submit.

---

## Utilizzo base

```typescript
import {
  FormShellComponent,
  withFields,
  TextInputFieldComponent,
  ComboboxFieldComponent,
} from '@gpa-gruppo-progetti-avanzati-srl/ng-core-ui';
import { required } from '@angular/forms/signals';

@Component({
  standalone: true,
  imports: [FormShellComponent],
  ...
})
export class PersonaEditComponent {
  protected readonly { sf, fields } = withFields(
    { nome: '', cognome: '', categoria: null },
    p => {
      required(p.nome,     { message: 'Nome obbligatorio' });
      required(p.cognome,  { message: 'Cognome obbligatorio' });
    },
    [
      { key: 'nome',      label: 'Nome',      component: TextInputFieldComponent },
      { key: 'cognome',   label: 'Cognome',   component: TextInputFieldComponent },
      { key: 'categoria', label: 'Categoria', component: ComboboxFieldComponent,
        inputs: { options: [{ value: 'A', label: 'Tipo A' }, { value: 'B', label: 'Tipo B' }] } },
    ],
  );

  onSubmit(): void {
    // sf è il signal form — accedi ai valori tramite sf[key]().value()
    const nome = this.sf['nome']().value();
    console.log(nome);
  }
}
```

```html
<core-form-shell
  [fields]="fields"
  [columns]="2"
  (submitted)="onSubmit()"
  (cancelled)="goBack()"
/>
```

---

## `withFields()` — dichiarazione unica

`withFields()` è l'API canonica. Crea il signal form e la definizione dei campi UI in un unico posto, senza nessun bridge manuale.

```typescript
import { withFields } from '@gpa-gruppo-progetti-avanzati-srl/ng-core-ui';
import { form, required, min, max } from '@angular/forms/signals';

protected readonly { sf, fields } = withFields(
  model,      // oggetto con i valori iniziali (passato a form())
  validators, // funzione di validazione (passata a form())
  defs,       // array di FormFieldUIDef
);
```

Restituisce `{ sf, fields }`:
- `sf` — il signal form (`ReturnType<typeof form<T>>`). Usato per leggere i valori nel submit o in computed signals.
- `fields` — `FormFieldDef[]` da passare a `[fields]` della shell.

### Alternativa a basso livello

Se crei `sf` separatamente (es. per riutilizzarlo in più posti), usa `signalFormFields()`:

```typescript
protected sf = form(this.model, p => { required(p.nome); });
protected readonly fields = signalFormFields(this.sf, [
  { key: 'nome', label: 'Nome', component: TextInputFieldComponent },
]);
```

---

## Input / Output della shell

| Input | Tipo | Default | Descrizione |
|---|---|---|---|
| `fields` | `FormFieldDef[]` | — | Definizione campi **(obbligatorio)** |
| `columns` | `number` | `2` | Colonne della griglia |
| `submitLabel` | `string` | `'Salva'` | Testo bottone submit |
| `cancelLabel` | `string` | `'Annulla'` | Testo bottone annulla |
| `showCancel` | `boolean` | `true` | Mostra il bottone annulla |

| Output | Tipo | Descrizione |
|---|---|---|
| `submitted` | `void` | Emesso al submit se tutti i campi sono validi |
| `cancelled` | `void` | Emesso al click su Annulla |

> **Nota:** `submitted` emette `void`. I valori del form si leggono direttamente da `sf` (source of truth).

---

## `FormFieldUIDef` — proprietà

Queste sono le proprietà che il developer dichiara nell'array passato a `withFields()`:

| Proprietà | Tipo | Descrizione |
|---|---|---|
| `key` | `string` | Chiave del campo, deve corrispondere a una proprietà del modello |
| `label` | `string` | Etichetta visibile |
| `component` | `Type<CoreFieldComponent>` | Componente da renderizzare |
| `span` | `number?` | Colonne occupate nella griglia (default: `1`, max: `columns`) |
| `inputs` | `Record<string, any>?` | Input aggiuntivi passati al componente (es. `options`) |
| `hidden` | `(values) => boolean` | Nasconde il campo in base ai valori correnti |
| `disabled` | `(values) => boolean` | Disabilita il campo in base ai valori correnti |

Validazione e valore iniziale si dichiarano nel signal form (`form(model, validators)`), non nel `FormFieldUIDef`.

---

## Validazione

La validazione è gestita dal signal form Angular (`@angular/forms/signals`). I validatori si definiscono nella funzione passata a `withFields()`:

```typescript
import { required, min, max, minLength } from '@angular/forms/signals';

protected readonly { sf, fields } = withFields(
  { nome: '', eta: 0, codice: '' },
  p => {
    required(p.nome,    { message: 'Nome obbligatorio' });
    min(p.eta, 18,      { message: 'Età minima 18 anni' });
    max(p.eta, 120,     { message: 'Età massima 120 anni' });
    minLength(p.codice, 3, { message: 'Almeno 3 caratteri' });
  },
  [ ... ],
);
```

Gli errori vengono mostrati nei campi solo dopo il primo tentativo di submit (comportamento `touched`).

---

## Edit mode (valori iniziali)

Il modello passato a `withFields()` definisce i valori iniziali. Per aprire il form in modifica, passa l'oggetto esistente:

```typescript
protected readonly { sf, fields } = withFields(
  this.persona,  // { nome: 'Mario', cognome: 'Rossi', ... }
  p => { required(p.nome); required(p.cognome); },
  [ ... ],
);
```

---

## `hidden` e `disabled` — reattività cross-field

```typescript
protected readonly { sf, fields } = withFields(
  { tipo: null, piva: '', cf: '', note: '' },
  p => { required(p.tipo, { message: 'Tipo obbligatorio' }); },
  [
    { key: 'tipo',  label: 'Tipo',  component: ComboboxFieldComponent,
      inputs: { options: [{ value: 'azienda', label: 'Azienda' }, { value: 'persona', label: 'Persona' }] } },
    { key: 'piva',  label: 'P.IVA', component: TextInputFieldComponent,
      hidden: v => v['tipo'] !== 'azienda' },
    { key: 'cf',    label: 'C.F.',  component: TextInputFieldComponent,
      hidden: v => v['tipo'] !== 'persona' },
    { key: 'note',  label: 'Note',  component: TextareaFieldComponent, span: 2,
      disabled: v => !v['tipo'] },
  ],
);
```

---

## Grid responsive

La griglia usa CSS Grid con `grid-template-columns: repeat(columns, 1fr)`. Ogni campo occupa `span` colonne (default `1`). Se `span > columns`, viene cappato automaticamente.

| `columns` | Uso tipico |
|---|---|
| `1` | Mobile, form semplici |
| `2` | Default, form standard |
| `3` | Form articolati, schermi larghi |
| `4` | Dashboard, form molto ricchi |

---

## Field component built-in

### `TextInputFieldComponent`

```typescript
{ key: 'email', label: 'Email', component: TextInputFieldComponent,
  inputs: { type: 'email' } }
{ key: 'eta',   label: 'Età',   component: TextInputFieldComponent,
  inputs: { type: 'number' } }
```

| Input extra | Default | |
|---|---|---|
| `type` | `'text'` | Tipo HTML dell'input (`text`, `email`, `number`, `password`, ...) |

---

### `TextareaFieldComponent`

```typescript
{ key: 'note', label: 'Note', component: TextareaFieldComponent, span: 2,
  inputs: { rows: 4 } }
```

| Input extra | Default | |
|---|---|---|
| `rows` | `3` | Numero righe visibili |

---

### `ComboboxFieldComponent`

```typescript
{ key: 'stato', label: 'Stato', component: ComboboxFieldComponent,
  inputs: {
    options: [
      { value: 'attivo',  label: 'Attivo' },
      { value: 'sospeso', label: 'Sospeso' },
    ]
  }
}
```

| Input extra | Tipo | |
|---|---|---|
| `options` | `ComboboxOption[]` | Array di `{ value, label }` |

---

### `DatepickerFieldComponent`

```typescript
{ key: 'nascita', label: 'Data di nascita', component: DatepickerFieldComponent }
```

Nessun input extra. Il valore nel signal è un oggetto `Date`.

---

### `LookupFieldComponent`

Apre una dialog custom implementata nell'app e riceve un `{ id, label }`.

```typescript
import { LookupFieldComponent, LookupResult } from '@gpa-gruppo-progetti-avanzati-srl/ng-core-ui';

{ key: 'persona', label: 'Persona', component: LookupFieldComponent,
  inputs: {
    dialogConfig: {
      component: PersonaPickerDialog,   // dialog implementata nell'app
      width:     '800px',
      data:      { tipo: 'fisica' },    // accessibile nel dialog via inject(MAT_DIALOG_DATA)
    }
  },
}
```

La validazione va dichiarata nel signal form:

```typescript
protected readonly { sf, fields } = withFields(
  { persona: null },
  p => { required(p.persona, { message: 'Selezionare una persona' }); },
  [ ... ],
);
```

Il valore nel signal è `LookupResult | null`:

```typescript
onSubmit(): void {
  const persona = this.sf['persona']().value() as LookupResult;
  console.log(persona.id);    // es. '123'
  console.log(persona.label); // es. 'Mario Rossi'
}
```

**Contratto del dialog:**

```typescript
@Component({ ... })
export class PersonaPickerDialog {
  private ref = inject(MatDialogRef<PersonaPickerDialog>);
  readonly data = inject(MAT_DIALOG_DATA); // { tipo: 'fisica' }

  select(p: Persona): void {
    this.ref.close({ id: p.id, label: `${p.nome} ${p.cognome}` });
  }

  cancel(): void {
    this.ref.close(null);
  }
}
```

| Input extra | Tipo | |
|---|---|---|
| `dialogConfig.component` | `Type<any>` | Dialog da aprire **(obbligatorio)** |
| `dialogConfig.data` | `Record<string, any>?` | Dati passati via `MAT_DIALOG_DATA` |
| `dialogConfig.width` | `string?` | Larghezza dialog (default: `'600px'`) |
| `dialogConfig.maxWidth` | `string?` | Larghezza massima (default: `'95vw'`) |

---

## Campo custom

Qualsiasi componente che rispetta il contratto `CoreFieldComponent` può essere usato:

```typescript
@Component({
  standalone: true,
  template: `
    <label class="block text-sm text-text-muted mb-1">{{ field().label }}</label>
    <input
      type="range" min="0" max="100"
      [value]="valueSignal()()"
      [disabled]="disabled()"
      (input)="valueSignal().set(+$any($event.target).value)"
      class="w-full"
    />
    <span class="text-sm">{{ valueSignal()() ?? 0 }}%</span>
    @if (error()) { <p class="text-red-500 text-xs mt-1">{{ error() }}</p> }
  `
})
export class SliderFieldComponent {
  readonly valueSignal = input.required<WritableSignal<unknown>>();
  readonly field       = input.required<FormFieldDef>();
  readonly disabled    = input<boolean>(false);
  readonly error       = input<string | null>(null);
}
```

```typescript
{ key: 'percentuale', label: 'Percentuale', component: SliderFieldComponent, span: 2 }
```

---

## Vedi anche

- → [DataTable](Component-Datatable) — lista con paginazione e sort server-side
- → [Confirm](Component-Confirm) — conferma prima di azioni distruttive
- → [Toast](Component-Toast) — notifiche dopo il salvataggio
