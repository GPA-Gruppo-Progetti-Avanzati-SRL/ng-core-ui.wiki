# Topbar (`core-topbar`)

> Allineata al commit [`320c506`](https://github.com/GPA-Gruppo-Progetti-Avanzati-SRL/ng-core-ui/commit/320c506ef9c96c1c4e9cd7e79c868f7b4498ee03) di ng-core-ui.

Barra di intestazione di sezione con titolo, descrizione opzionale e azioni a destra. Su desktop mostra le azioni come bottoni icona+etichetta; su mobile (< 640 px) le collassa in un menu `more_vert`.

Da usare in cima alle pagine con lista o form.

> **OnPush:** `TopbarComponent` usa `ChangeDetectionStrategy.OnPush`. Le funzioni `visible` e `disabled` delle azioni vengono rivalutate solo quando cambia un **signal** che leggono (o un input della topbar): devono quindi basarsi su signal/`computed`, non su campi normali del componente. *(Breaking rispetto alla 0.1.10.)*

---

## Utilizzo

```typescript
import { TopbarComponent, TopbarAction } from '@gpa-gruppo-progetti-avanzati-srl/ng-core-ui';

@Component({
  imports: [TopbarComponent],
  ...
})
export class MyPageComponent {
  readonly actions: TopbarAction[] = [
    {
      icon: 'add',
      label: 'Nuovo',
      onClick: () => this.create(),
    },
    {
      icon: 'download',
      label: 'Esporta',
      onClick: () => this.export(),
      disabled: () => this.items().length === 0,
    },
  ];
}
```

```html
<core-topbar title="Elenco ordini" description="Visualizza tutti gli ordini attivi" [actions]="actions" />
```

---

## API

### Inputs

| Input | Tipo | Default | Descrizione |
|-------|------|---------|-------------|
| `title` | `string` | `''` | Titolo della sezione (a sinistra) |
| `description` | `string` | `''` | Sottotitolo / descrizione (opzionale, sotto il titolo) |
| `actions` | `TopbarAction[]` | `[]` | Azioni da mostrare a destra |

### Interfaccia `TopbarAction`

| Campo | Tipo | Obbligatorio | Descrizione |
|-------|------|:---:|-------------|
| `icon` | `string` | ✓ | Nome icona Material |
| `label` | `string` | ✓ | Etichetta dell'azione (visibile su desktop, nel menu su mobile) |
| `onClick` | `() => void` | ✓ | Callback al click |
| `visible` | `() => boolean` | — | Se `false` l'azione è nascosta. Default: `true` |
| `disabled` | `() => boolean` | — | Se `true` l'azione è disabilitata (opacità ridotta, click bloccato). Default: `false` |

> `label` è anche la chiave di tracking delle azioni: usare etichette diverse per azioni diverse.

---

## Comportamento responsive

| Breakpoint | Visualizzazione |
|-----------|----------------|
| ≥ 640 px | Riga di bottoni icona + etichetta, separatori verticali tra le azioni |
| < 640 px | Bottone `more_vert` che apre un `mat-menu` con le stesse azioni |

## Accessibilità

- Su desktop ogni azione è un vero `<button type="button">`: raggiungibile con Tab e attivabile con Invio/Spazio; `disabled` usa l'attributo nativo (opacità ridotta, click bloccato)
- L'etichetta multi-riga è il nome accessibile del bottone; le icone sono `aria-hidden`
- Su mobile il bottone `more_vert` ha `aria-label` dal dizionario (it: "Azioni")

Oltre alle `actions`, il contenuto proiettato (`<ng-content>`) viene reso in coda a destra.

---

## Esempi

### Solo titolo

```html
<core-topbar title="Dettaglio ordine" />
```

### Con azione di creazione

```typescript
readonly actions: TopbarAction[] = [
  { icon: 'add', label: 'Nuovo utente', onClick: () => this.openCreate() },
];
```

```html
<core-topbar title="Utenti" description="Anagrafica completa" [actions]="actions" />
```

### Con visible e disabled signal-based

```typescript
readonly canExport = computed(() => this.selected().length > 0);

readonly actions: TopbarAction[] = [
  {
    icon: 'refresh',
    label: 'Aggiorna',
    onClick: () => this.refresh(),
  },
  {
    icon: 'download',
    label: 'Esporta',
    onClick: () => this.export(),
    disabled: () => !this.canExport(),
  },
  {
    icon: 'delete',
    label: 'Elimina',
    onClick: () => this.delete(),
    visible: () => this.isAdmin(),
    disabled: () => this.selected().length === 0,
  },
];
```

---

## Vedi anche

- → [Page Header](Component-Page-Header) — intestazione con titolo + sottotitolo + divisore (senza azioni)
- → [DataTable](Component-Datatable) — `DatatableAction` usa la stessa firma `visible`/`disabled`