# Button — `core-button`

> Allineata al commit [`298bd68`](https://github.com/GPA-Gruppo-Progetti-Avanzati-SRL/ng-core-ui/commit/298bd686bd80e2137f6af17fe67c24c629edaa8a) di ng-core-ui.

Pulsante standalone (`CoreButtonComponent`) basato su Angular Material 3. Supporta quattro varianti di stile e sette colori semantici.

```typescript
import { CoreButtonComponent } from '@gpa-gruppo-progetti-avanzati-srl/ng-core-ui';
```

---

## Utilizzo

```html
<!-- Default: filled, tertiary -->
<core-button icon="save" label="Salva" />

<!-- Colore esplicito -->
<core-button icon="delete" label="Elimina" color="error" />

<!-- Icon-only -->
<core-button icon="add" variant="icon" color="primary" />

<!-- Solo testo -->
<core-button label="Annulla" variant="text" color="secondary" />

<!-- Con tooltip -->
<core-button icon="download" tooltip="Scarica il report" />
```

---

## Input

| Input | Tipo | Default | Descrizione |
|-------|------|---------|-------------|
| `icon` | `string` | — | Nome dell'icona Material (es. `'save'`, `'delete'`) |
| `label` | `string` | — | Testo del pulsante |
| `tooltip` | `string` | `''` | Tooltip Material |
| `variant` | `'icon' \| 'iconfilled' \| 'text' \| 'filled'` | `'filled'` | Stile del pulsante |
| `color` | `ButtonColor` | `'tertiary'` | Colore del pulsante |
| `disabled` | `boolean` | `false` | Disabilita il pulsante |

### `ButtonColor`

```typescript
type ButtonColor = 'primary' | 'secondary' | 'tertiary' | 'success' | 'info' | 'warn' | 'error';
```

| Valore | Sorgente colore |
|--------|----------------|
| `primary` | Token Material `--color-primary` / `--color-on-primary` |
| `secondary` | Token Material `--color-secondary` / `--color-on-secondary` |
| `tertiary` | Token Material `--color-tertiary` / `--color-on-tertiary` |
| `error` | Token Material `--color-error` / `--color-on-error` |
| `success` | Tailwind `green-600` / `white` |
| `info` | Tailwind `sky-600` / `white` |
| `warn` | Tailwind `amber-500` / `black` |

---

## Varianti

| Variante | Directive Material | Descrizione |
|----------|--------------------|-------------|
| `filled` | `matButton="filled"` | Pulsante pieno con sfondo colorato |
| `text` | `matButton="text"` | Solo testo, sfondo trasparente |
| `icon` | `matIconButton` | Solo icona, 40×40 px, sfondo trasparente |
| `iconfilled` | `matIconButton` | Solo icona, 44×44 px, sfondo pieno (`bgClass`), angoli arrotondati |

### Esempio `iconfilled`

```html
<!-- Icona con sfondo primario -->
<core-button icon="edit" variant="iconfilled" color="primary" />

<!-- Icona con sfondo errore -->
<core-button icon="delete" variant="iconfilled" color="error" />
```

---

## Utilizzo con FormShell

Nella `FormShellAction`, se `variant` è omesso il default dipende dalla posizione: `'icon'` per le azioni `inline` (default), `'filled'` per quelle con `position: 'footer'`. Se `color` è omesso, il default è `'tertiary'`.

```typescript
actions: FormShellAction[] = [
  {
    icon: 'save',
    label: 'Salva',
    variant: 'filled',          // inline: senza variant sarebbe 'icon'
    onClick: () => this.form.submit(() => this.save()),
    // color: 'tertiary' — implicito
  },
  {
    label: 'Annulla',
    variant: 'text',
    color: 'secondary',
    onClick: () => this.cancel(),
  },
];
```

---

## Note tecniche

- Il `<button>` interno ha sempre `type="button"`: dentro un `<form>` non fa submit (prima lo faceva).
- Il componente non dichiara output: il click si intercetta con `(click)` sull'elemento `core-button` (come fa la FormShell).
- `ViewEncapsulation.None` — le classi Tailwind sono nell'output globale `components.css`.
- I colori Material usano i token del **color bridge** (`--color-*` → `--mat-sys-*`), quindi si adattano automaticamente al tema attivo (`gpa`, `cobalt`, `forest`).
- I colori semantici (`success`, `info`, `warn`) sono classi Tailwind fisse, indipendenti dal tema.
