# FormShell (`core-form-shell`)

> Allineata al commit [`320c506`](https://github.com/GPA-Gruppo-Progetti-Avanzati-SRL/ng-core-ui/commit/320c506ef9c96c1c4e9cd7e79c868f7b4498ee03) di ng-core-ui.

Sistema dichiarativo per form basato su **Angular Signal Forms** (`@angular/forms/signals`). Si dichiara il modello, i validatori e il layout UI in un unico `FormModel` — la shell gestisce la griglia responsive, la validazione e le azioni.

---

## Utilizzo base

```typescript
import {
  FormShellComponent,
  FormShellAction,
  FormModel,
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

  protected readonly formModel = new FormModel(
    { nome: '', cognome: '', categoria: null as string | null },
    p => {
      required(p.nome,    { message: 'Nome obbligatorio' });
      required(p.cognome, { message: 'Cognome obbligatorio' });
    },
    ft => [
      { field: ft.nome,      label: 'Nome',      component: TextInputFieldComponent },
      { field: ft.cognome,   label: 'Cognome',   component: TextInputFieldComponent },
      { field: ft.categoria, label: 'Categoria', component: ComboboxFieldComponent,
        inputs: { options: [{ value: 'A', label: 'Tipo A' }, { value: 'B', label: 'Tipo B' }] } },
    ],
  );

  protected readonly actions: FormShellAction[] = [
    {
      label: 'Salva', icon: 'save', variant: 'filled',
      disabled: () => this.formModel.submitting(),
      onClick: () => this.formModel.submit(() => this.save()),
    },
    {
      label: 'Annulla', variant: 'text',
      onClick: () => this.goBack(),
    },
  ];

  private async save(): Promise<void> {
    const values = this.formModel.model(); // { nome: 'Mario', cognome: 'Rossi', categoria: 'A' }
    await firstValueFrom(this.service.save(values));
  }

  private goBack(): void { /* navigate away */ }
}
```

```html
<core-form-shell
  [model]="formModel"
  [columns]="2"
  [actions]="actions"
/>
```

---

## `FormModel` — costruzione

`FormModel<T>` è una classe che racchiude la signal form Angular e il layout UI.

```typescript
new FormModel<T>(
  initialValue: T,                              // oggetto con i valori iniziali
  schema,                                       // funzione schema (required, min, max, ...)
  layout: (ft: FieldTree<T>) => FormFieldDef<T>[], // factory che riceve ft e restituisce i campi
)
```

Il terzo argomento è una **factory function** che riceve il `FieldTree<T>` tipizzato e restituisce la definizione UI dei campi. Grazie alla tipizzazione su `T`, TypeScript cattura a compile time qualsiasi typo nei nomi dei campi.

> `FormModel` usa `form()` di `@angular/forms/signals`, che richiede un contesto di iniezione: crearlo come field initializer o nel costruttore del componente.

### Accesso ai valori

```typescript
// Intero oggetto (al submit o in qualsiasi momento)
const values = this.formModel.model();   // T — tutti i valori correnti

// Un campo reattivo in computed()
readonly preview = computed(() =>
  `Ciao ${this.formModel.ft.nome().value()}`
);
```

### Metodi di utility

| Membro | Descrizione |
|---|---|
| `submit(action: () => unknown): Promise<boolean>` | Valida e, se valido, esegue `action` (vedi sotto). Ritorna `true` se l'azione è stata eseguita senza errori |
| `submitting` | `Signal<boolean>` — `true` mentre l'azione di `submit()` è in corso (utile per disabilitare il bottone) |
| `markAllAsTouched()` | Marca touched **l'intero albero** (anche campi annidati e array, non solo quelli del layout) |
| `reset(value?: T)` | Resetta lo stato touched/dirty di tutti i campi; opzionalmente aggiorna il valore |
| `invalid` | `Signal<boolean>` — `true` se almeno un campo è invalido |
| `model` | `WritableSignal<T>` — valori correnti |
| `ft` | `FieldTree<T>` — accesso tipizzato ai singoli campi |
| `fields` | `FormFieldDef<T>[]` — layout calcolato dalla factory |

### `submit()` in dettaglio

`submit()` è basato su `submit()` di `@angular/forms/signals`:

- marca touched tutto l'albero, così gli errori diventano visibili;
- **non parte** se il form è invalido **o ha validatori asincroni ancora `pending`**;
- **ignora il doppio click**: mentre un'azione è in corso un secondo `submit()` ritorna subito `false`, niente doppio POST;
- `action` può essere **asincrona**: `submitting()` resta `true` finché la `Promise` non si chiude;
- se `action` ritorna errori di validazione (`{ kind, message, fieldTree? }` o un array), vengono applicati ai campi come **errori server**.

```typescript
onClick: async () => {
  const ok = await this.formModel.submit(async () => {
    try {
      await firstValueFrom(this.service.save(this.formModel.model()));
    } catch (e) {
      if (isConflict(e)) {
        // errore mostrato sotto il campo "codice"
        return { kind: 'server', message: 'Codice già esistente', fieldTree: this.formModel.ft.codice };
      }
      throw e;
    }
    return undefined;
  });
  if (ok) this.toast.success('Salvato');
}
```

> **Breaking:** `submit()` ritorna `Promise<boolean>` (prima `void`) e non esegue l'azione se ci sono validatori asincroni in corso.

### Edit mode (valori iniziali)

```typescript
protected readonly formModel = new FormModel(
  this.persona,   // { nome: 'Mario', cognome: 'Rossi', ... }
  p => { required(p.nome); required(p.cognome); },
  ft => [
    { field: ft.nome,    label: 'Nome',    component: TextInputFieldComponent },
    { field: ft.cognome, label: 'Cognome', component: TextInputFieldComponent },
  ],
);
```

---

## Input della shell

| Input | Tipo | Default | Descrizione |
|---|---|---|---|
| `model` | `FormModel` | — | Il form model **(obbligatorio)** |
| `columns` | `number` | `2` | Colonne della griglia |
| `actions` | `FormShellAction[]` | `[]` | Bottoni azione della form |

> La shell non emette output. Tutte le azioni si gestiscono tramite `actions`.

---

## `FormShellAction` — bottoni azione

```typescript
export interface FormShellAction {
  icon?:     string;           // nome icona Material
  label?:    string;           // testo bottone
  tooltip?:  string;           // tooltip al hover
  variant?:  'icon' | 'text' | 'filled'; // stile (default: 'icon' inline, 'filled' footer)
  color?:    ButtonColor;      // colore del bottone (default: 'tertiary')
  position?: 'inline' | 'footer';        // posizione (default: 'inline')
  onClick:   () => void;
  visible?:  () => boolean;    // funzione reattiva per nascondere/mostrare (default: true)
  disabled?: () => boolean;    // funzione reattiva per disabilitare (default: false)
}
```

### `variant`

| Valore | Rendering | Quando usarlo |
|---|---|---|
| `'icon'` | `mat-icon-button` (solo icona, sfondo vuoto) | Azioni secondarie compatte |
| `'text'` | `mat-button` (testo, sfondo vuoto) | Azioni secondarie con label |
| `'filled'` | `mat-flat-button` (sfondo pieno) | Azione principale (submit) |

> Se `variant` è omesso il default dipende dalla posizione: `'icon'` per le azioni `inline`, `'filled'` per quelle `footer`. Per un'azione inline con etichetta indicare quindi `variant: 'text'` o `'filled'`.

### `color`

| Valore | Sorgente colore |
|---|---|
| `'primary'` | Token Material `--color-primary` / `--color-on-primary` |
| `'secondary'` | Token Material `--color-secondary` / `--color-on-secondary` |
| `'tertiary'` | Token Material `--color-tertiary` / `--color-on-tertiary` *(default)* |
| `'error'` | Token Material `--color-error` / `--color-on-error` |
| `'success'` | Tailwind `green-600` / `white` |
| `'info'` | Tailwind `sky-600` / `white` |
| `'warn'` | Tailwind `amber-500` / `black` |

I colori Material si adattano automaticamente al tema attivo (`gpa`, `cobalt`, `forest`). I colori semantici sono fissi.

### `position`

| Valore | Rendering |
|---|---|
| `'inline'` | Colonna a destra dei campi su schermi medi e grandi; sotto i campi su mobile/tablet (default) |
| `'footer'` | Riga dedicata sotto la griglia, allineata a destra |

`visible` e `disabled` sono funzioni rivalutate in un `computed`: basarle su signal (es. `() => this.formModel.submitting()`).

### Esempio con azioni miste

```typescript
protected readonly actions: FormShellAction[] = [
  // Azione inline icon-only
  { icon: 'attachment', tooltip: 'Allega file', onClick: () => this.openAttach() },
  // Azione inline text
  { label: 'Annulla', variant: 'text', onClick: () => this.goBack() },
  // Azione inline filled con colore primario (submit)
  {
    label: 'Salva', icon: 'save', variant: 'filled', color: 'primary',
    disabled: () => someSignal(),
    onClick: () => this.formModel.submit(() => this.save()),
  },
  // Azione su riga dedicata con colore error
  {
    label: 'Elimina', icon: 'delete', variant: 'text', color: 'error', position: 'footer',
    onClick: () => this.delete(),
  },
  // Azione visibile solo in edit mode (signal-based)
  {
    icon: 'delete', tooltip: 'Elimina',
    visible:  () => this.isEditMode(),
    onClick:  () => this.delete(),
  },
];
```

---

## Validazione

I validatori si dichiarano nello schema (secondo argomento di `FormModel`):

```typescript
import { required, min, max, minLength, email } from '@angular/forms/signals';

new FormModel(
  { nome: '', eta: 0, email: '', codice: '' },
  p => {
    required(p.nome,       { message: 'Nome obbligatorio' });
    min(p.eta, 18,         { message: 'Età minima 18 anni' });
    max(p.eta, 120,        { message: 'Età massima 120 anni' });
    email(p.email,         { message: 'Email non valida' });
    minLength(p.codice, 3, { message: 'Almeno 3 caratteri' });
  },
  ft => [ ... ],
)
```

Gli errori vengono mostrati nei campi solo dopo che sono stati toccati. `formModel.submit(action)` marca touched l'intero albero automaticamente prima di validare.

---

## `FormFieldDef` — proprietà

| Proprietà | Tipo | Descrizione |
|---|---|---|
| `field` | `FieldTree<any>` | Riferimento diretto al nodo del form (es. `ft.nome`) — **type-safe** |
| `label` | `string` | Etichetta visibile |
| `component` | `Type<CoreFieldComponent>` | Componente da renderizzare |
| `span` | `number?` | Colonne occupate nella griglia (default: `1`, max: `columns`) |
| `inputs` | `Record<string, any>?` | Input aggiuntivi passati al componente (es. `options`) |

> **`FormFieldDef` è solo layout UI.** Validazione, visibilità e disabilitazione si dichiarano nello schema del `FormModel`.
>
> Usando `field: ft.nomeCampo` invece di una stringa `key`, TypeScript cattura i typo a compile time.

---

## Hidden e Disabled — via schema

Visibilità e disabilitazione si dichiarano nello schema del `FormModel` con `hidden()` e `disabled()` di `@angular/forms/signals`. La shell legge `FieldState.hidden()` e `FieldState.disabled()` direttamente — nessuna callback nel layout.

```typescript
import { required, hidden, disabled } from '@angular/forms/signals';

new FormModel(
  { tipo: null as string | null, piva: '', cf: '', note: '' },
  p => {
    required(p.tipo, { message: 'Tipo obbligatorio' });
    hidden(p.piva,  () => p.tipo().value() !== 'azienda');
    hidden(p.cf,    () => p.tipo().value() !== 'persona');
    disabled(p.note, () => !p.tipo().value());
  },
  ft => [
    { field: ft.tipo,  label: 'Tipo',  component: ComboboxFieldComponent,
      inputs: { options: [{ value: 'azienda', label: 'Azienda' }, { value: 'persona', label: 'Persona' }] } },
    { field: ft.piva,  label: 'P.IVA', component: TextInputFieldComponent },
    { field: ft.cf,    label: 'C.F.',  component: TextInputFieldComponent },
    { field: ft.note,  label: 'Note',  component: TextareaFieldComponent, span: 2 },
  ],
)
```

---

## Grid responsive

| `columns` | Uso tipico |
|---|---|
| `1` | Mobile, form semplici |
| `2` | Default, form standard |
| `3` | Form articolati, schermi larghi |
| `4` | Dashboard, form molto ricchi |

Ogni campo occupa `span` colonne (default `1`). Se `span > columns` viene cappato automaticamente.

Riduzione automatica delle colonne per breakpoint: **XSmall → 1**, **Small → min(2, columns)**, **Medium+ → columns**.

L'ordine visivo e di tabulazione coincide sempre con l'ordine dei campi nel layout (la shell non usa più `direction: rtl`). Con azioni inline e una sola riga incompleta, i campi vengono allineati a destra (vicino ai bottoni) con un **offset** sulla prima colonna, senza invertirne l'ordine.

---

## Field component built-in

### `TextInputFieldComponent`

```typescript
{ field: ft.email, label: 'Email', component: TextInputFieldComponent,
  inputs: { type: 'email' } }
{ field: ft.eta,   label: 'Età',   component: TextInputFieldComponent,
  inputs: { type: 'number' } }
```

| Input extra | Default | |
|---|---|---|
| `type` | `'text'` | Tipo HTML dell'input (`text`, `email`, `number`, `password`, ...) |

---

### `TextareaFieldComponent`

```typescript
{ field: ft.note, label: 'Note', component: TextareaFieldComponent, span: 2,
  inputs: { rows: 4 } }
```

| Input extra | Default | |
|---|---|---|
| `rows` | `2` | Numero righe visibili |

---

### `ComboboxFieldComponent`

```typescript
{ field: ft.stato, label: 'Stato', component: ComboboxFieldComponent,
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
| `options` | `KVOption[] \| Signal<KVOption[]>` | Array (o signal) di `{ value, label }` |

Con il campo `readonly` (da schema) il pannello non si apre ma il campo mantiene l'aspetto normale. Le opzioni da un endpoint GPA `KVProperty[]` si caricano con `loadKVOptions(url)` → vedi [KV Picker](Component-KvPicker#opzioni-per-combobox--loadkvoptions).

---

### `DatepickerFieldComponent`

```typescript
{ field: ft.nascita, label: 'Data di nascita', component: DatepickerFieldComponent }
```

Nessun input extra. Il valore nel modello è un oggetto `Date`, creato da `GpaDateAdapter` alle **12:00 locali**; il testo digitato è letto nell'ordine del locale (`it`: gg/mm/aaaa) e le date inesistenti sono invalide. Per il backend usare `toIsoDate(date)` → `'YYYY-MM-DD'`. Con `readonly`/`disabled` il toggle del calendario è nascosto. Vedi → [Configurazione ambiente](Configuration#date--gpadateadapter).

---

### `LookupFieldComponent`

Apre una dialog custom implementata nell'app e riceve un `{ id, label }`.

```typescript
import { LookupFieldComponent, LookupResult } from '@gpa-gruppo-progetti-avanzati-srl/ng-core-ui';

{ field: ft.persona, label: 'Persona', component: LookupFieldComponent,
  inputs: {
    dialogConfig: {
      component: PersonaPickerDialog,
      width:     '800px',
      data:      { tipo: 'fisica' },
    }
  },
}
```

La validazione si dichiara nello schema:

```typescript
required(p.persona, { message: 'Selezionare una persona' });
```

Il valore è `LookupResult | null`:

```typescript
onClick: () => this.formModel.submit(() => {
  const persona = this.formModel.model().persona as LookupResult;
  console.log(persona.id, persona.label);
})
```

Il componente viene mostrato dentro `LookupPickerDialogComponent`, che aggiunge intestazione con titolo e bottone di chiusura. Una conferma con `id` vuoto (`null` o `[]`) imposta il campo a `null`, così `required` resta valido come controllo. Con `readonly`/`disabled` i bottoni di apertura e rimozione sono nascosti.

**Contratto del dialog:**

```typescript
@Component({ ... })
export class PersonaPickerDialog {
  private ref = inject(MatDialogRef<PersonaPickerDialog>);
  readonly data = inject(MAT_DIALOG_DATA);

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
| `dialogConfig.component` | `Type<any>` | Componente da mostrare nel dialog **(obbligatorio)** |
| `dialogConfig.title` | `string?` | Titolo del dialog (default dizionario `picker.title`, it: `'Seleziona'`) |
| `dialogConfig.data` | `Record<string, any>?` | Dati passati via `MAT_DIALOG_DATA`, con in più `initialIds` (id della selezione corrente) |
| `dialogConfig.width` | `string?` | Larghezza dialog (default: `'600px'`) |
| `dialogConfig.maxWidth` | `string?` | Larghezza massima (default: `'95vw'`) |

---

### `RadioButtonListFieldComponent`

```typescript
{ field: ft.sesso, label: 'Sesso', component: RadioButtonListFieldComponent,
  inputs: { options: [{ value: 'M', label: 'Maschio' }, { value: 'F', label: 'Femmina' }], inline: true } }
```

| Input extra | Tipo | Default | |
|---|---|---|---|
| `options` | `KVOption[] \| Signal<KVOption[]>` | `[]` | Opzioni |
| `inline` | `boolean` | `false` | Opzioni affiancate (da md in su) invece che in colonna |

Il gruppo ha `aria-labelledby` sull'etichetta.

---

### `CheckboxListFieldComponent`

Il valore del campo è un **array** dei `value` selezionati.

```typescript
{ field: ft.interessi, label: 'Interessi', component: CheckboxListFieldComponent,
  inputs: { options: INTERESSI, inline: true } }
```

| Input extra | Tipo | Default | |
|---|---|---|---|
| `options` | `KVOption[] \| Signal<KVOption[]>` | `[]` | Opzioni |
| `inline` | `boolean` | `false` | Opzioni affiancate |

Rispetta `disabled` e `readonly` dichiarati nello schema (le checkbox non sono modificabili). Il gruppo ha `aria-labelledby` sull'etichetta.

---

### `FileInputFieldComponent`

```typescript
import { FileInputFieldComponent, mimeTypeValidator, maxFileSizeValidator } from '@gpa-gruppo-progetti-avanzati-srl/ng-core-ui';
import { required, validate } from '@angular/forms/signals';

new FormModel(
  { documento: null as File | null, allegati: [] as File[] },
  p => {
    required(p.documento, { message: 'Allegare il documento' });
    validate(p.documento, mimeTypeValidator({ allowedTypes: ['application/pdf', 'image/*', '.p7m'] }));
    validate(p.allegati,  maxFileSizeValidator({ maxBytes: 5 * 1024 * 1024 }));
  },
  ft => [
    { field: ft.documento, label: 'Documento', component: FileInputFieldComponent,
      inputs: { acceptedMimeTypes: ['application/pdf', 'image/*', '.p7m'] } },
    { field: ft.allegati,  label: 'Allegati',  component: FileInputFieldComponent,
      inputs: { multiple: true } },
  ],
)
```

| Input extra | Tipo | Default | |
|---|---|---|---|
| `multiple` | `boolean` | `false` | Con `true` il valore è `File[]` con **tutti** i file selezionati (vuoto = `[]`); altrimenti `File \| null` |
| `acceptedMimeTypes` | `string[]` | `[]` | Valore dell'attributo `accept` del selettore file (filtro del browser, non è una validazione) |
| `showAsRequired` | `boolean` | `false` | Mostra l'asterisco anche senza `required` nello schema |
| `valuePlaceHolder` | `string` | dizionario `field.noFile` (it: `'Nessun file selezionato'`) | Testo quando non c'è un file |

Supporta il drag & drop; con più di 3 file mostra "n file selezionati".

> **Breaking:** con `multiple: true` il valore è `File[]` (prima veniva tenuto solo il primo file).

#### Validatori file

| Validatore | Opzioni | Errore (`kind`) | Messaggio di default |
|---|---|---|---|
| `mimeTypeValidator` | `{ allowedTypes: string[], message? }` — MIME esatto (`application/pdf`), wildcard (`image/*`) o estensione (`.pdf`), senza distinzione maiuscole/minuscole | `mimeType` | `Tipologia file non accettata` |
| `maxFileSizeValidator` | `{ maxBytes: number, message? }` — dimensione massima di **ciascun** file | `maxFileSize` | `File troppo grande (massimo 5 MB)` |

Entrambi funzionano su valore singolo e multiplo; un campo vuoto è valido (per l'obbligatorietà usare `required`). Alcuni browser/OS lasciano `file.type` vuoto (es. `.msg`, `.p7m`, certi `.csv` su Windows): in quel caso `mimeTypeValidator` decide solo in base alle estensioni elencate. È esportato anche l'helper `isFileTypeAllowed(file, allowedTypes)`.

---

## Campo custom

Qualsiasi componente che implementa il contratto `CoreFieldComponent` può essere usato:

```typescript
@Component({
  standalone: true,
  template: `
    <label>{{ label() }}</label>
    <input
      type="range" min="0" max="100"
      [formField]="formField()"
    />
    @if (formField()().touched() && formField()().errors().length) {
      <p class="ui:text-error ui:text-xs">{{ formField()().errors()[0]?.message }}</p>
    }
  `
})
export class SliderFieldComponent {
  readonly formField = input.required<any>();
  readonly label     = input<string>('');
}
```

Il pattern `formField()()`:
- `formField()` — chiama l'InputSignal → restituisce il `FieldTree`
- `formField()()` — chiama il `FieldTree` → restituisce `FieldState` con `.value`, `.errors()`, `.touched()`, `.invalid()`

---

## Vedi anche

- → [DataTable](Component-Datatable) — lista con paginazione e sort server-side
- → [Confirm](Component-Confirm) — conferma prima di azioni distruttive
- → [Toast](Component-Toast) — notifiche dopo il salvataggio
