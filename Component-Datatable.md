# DataTable (`core-datatable`)

Tabella generica con paginazione e ordinamento server-side, integrata con la convenzione API GPA. Supporta colonne semplici, calcolate, con componenti custom, bottoni azione per riga e colorazione condizionale delle righe.

**Convenzione API GPA:**
- Request: `GET /endpoint?page=N&pageSize=M` (pagina 1-based)
- Response body: `{ body: T[] }`
- Response header: `total-elements: <count>`

La tabella mantiene sempre la stessa altezza indipendentemente dal numero di righe restituite (le righe mancanti vengono riempite con placeholder).

---

## Utilizzo base

```typescript
import {
  DatatableComponent,
  DatatableColumn,
  createPagedLoader,
} from '@gpa-gruppo-progetti-avanzati-srl/ng-core-ui';

@Component({
  imports: [DatatableComponent],
  ...
})
export class UsersComponent {
  readonly columns: DatatableColumn[] = [
    { key: 'nome',    label: 'Nome' },
    { key: 'cognome', label: 'Cognome' },
    { key: 'email',   label: 'Email' },
  ];

  readonly loader = createPagedLoader<User>(
    inject(HttpClient),
    '/api/v1/users',
  );
}
```

```html
<core-datatable [columns]="columns" [load]="loader" />
```

---

## Input disponibili

| Input | Tipo | Default | Descrizione |
|-------|------|---------|-------------|
| `columns` | `DatatableColumn[]` | — | Definizione colonne **(obbligatorio)** |
| `load` | `DatatableLoader` | — | Funzione di caricamento **(obbligatorio)** |
| `actions` | `DatatableAction[]` | `[]` | Bottoni azione per riga |
| `rowBackground` | `(row) => string \| null` | — | Colore di sfondo CSS della riga |
| `pageSizeOptions` | `number[]` | `[10, 25, 50]` | Opzioni per il selettore pageSize |
| `initialPageSize` | `number` | `10` | Dimensione pagina iniziale |

---

## Ordinamento server-side

Aggiungere `sortable: true` alle colonne che supportano l'ordinamento. La tabella mostrerà icone sugli header cliccabili (`unfold_more`, `arrow_upward`, `arrow_downward`) e passerà il sort corrente come terzo argomento al loader.

```typescript
readonly columns: DatatableColumn[] = [
  { key: 'cognome', label: 'Cognome', sortable: true },
  { key: 'nome',    label: 'Nome',    sortable: true },
  { key: 'email',   label: 'Email' },
  { key: '_',       label: 'Età', format: (row) => `${calcAge(row.dataNascita)} anni` },
];
```

> **Regola:** impostare `sortable: true` solo sulle colonne con `key` diretto — le colonne `format` e `component` non hanno un field server-side univoco.

### `DatatableSort`

```typescript
type DatatableSort = { field: string; dir: 'asc' | 'desc' } | null;
```

Il loader riceve `sort` come terzo parametro:

```typescript
export type DatatableLoader<T> = (
  page: number,
  pageSize: number,
  sort?: DatatableSort,
) => Observable<DatatableResult<T>>;
```

### `createPagedLoader` con sort

`createPagedLoader` passa automaticamente il sort al server come query param `sort=field:dir`:

```
GET /api/v1/users?page=1&pageSize=10&sort=cognome:asc
```

### Loader personalizzato con sort

Per API con convenzioni di sort diverse:

```typescript
readonly loader: DatatableLoader<Person> = (page, pageSize, sort) => {
  const params: Record<string, string | number> = {
    pagenumber: page,
    pagesize:   pageSize,
  };
  if (sort) {
    params['sortField'] = sort.field;
    params['sortDir']   = sort.dir;
  }
  return this.http.get<Person[]>('/api/v1/persons', { params, observe: 'response' }).pipe(
    map(resp => ({
      items: resp.body ?? [],
      total: parseInt(resp.headers.get('totalCount') ?? '0', 10),
    })),
  );
};
```

---

## Tipi di colonna

> **Priorità di rendering:** `component` > `format` > `key`

### 1. Colonna semplice

Legge un campo diretto dell'oggetto riga:

```typescript
{ key: 'nome',    label: 'Nome' }
{ key: 'cognome', label: 'Cognome', width: '150px' }
```

### 2. Colonna con notazione dot

Naviga oggetti annidati di qualsiasi profondità:

```typescript
{ key: 'indirizzo.citta',    label: 'Città' }
{ key: 'contratto.tipo.cod', label: 'Codice tipo' }
{ key: 'meta.created.by',    label: 'Creato da' }
```

### 3. Colonna calcolata (`format`)

Valore stringa derivato da più campi, senza componente Angular. Utile per concatenazioni, formattazioni, calcoli semplici:

```typescript
{
  key: '_',   // key ignorata quando è presente format
  label: 'Nome completo',
  format: (row: User) => `${row.nome} ${row.cognome}`,
},
{
  key: '_',
  label: 'Età',
  format: (row: User) => {
    const anni = new Date().getFullYear() - new Date(row.dataNascita).getFullYear();
    return `${anni} anni`;
  },
},
{
  key: 'importo',
  label: 'Importo',
  format: (row: Order) =>
    row.importo.toLocaleString('it-IT', { style: 'currency', currency: 'EUR' }),
},
{
  key: '_',
  label: 'Indirizzo',
  format: (row: User) => `${row.via}, ${row.cap} ${row.citta}`,
},
```

### 4. Colonna con componente custom (`component`)

Per celle con layout arbitrario: icone, badge colorati, chip, link, immagini. Definire un componente standalone con gli input `value` e `row`:

```typescript
// stato-badge.component.ts
@Component({
  standalone: true,
  template: `
    <span
      class="px-2 py-0.5 rounded-full text-xs font-medium"
      [style.background-color]="bgColor()"
      [style.color]="fgColor()"
    >
      {{ label() }}
    </span>
  `
})
export class StatoBadgeComponent {
  value = input<unknown>();   // valore del campo key
  row   = input<unknown>();   // intera riga

  protected label   = computed(() => STATI[this.value() as string]?.label ?? String(this.value()));
  protected bgColor = computed(() => STATI[this.value() as string]?.bg ?? '#e5e7eb');
  protected fgColor = computed(() => STATI[this.value() as string]?.fg ?? '#374151');
}

const STATI: Record<string, { label: string; bg: string; fg: string }> = {
  attivo:    { label: 'Attivo',    bg: '#dcfce7', fg: '#14532d' },
  sospeso:   { label: 'Sospeso',   bg: '#fef9c3', fg: '#78350f' },
  eliminato: { label: 'Eliminato', bg: '#fee2e2', fg: '#7f1d1d' },
};
```

```typescript
// icona-bool.component.ts
@Component({
  standalone: true,
  imports: [MatIconModule],
  template: `
    <mat-icon [style.color]="value() ? '#14532d' : '#7f1d1d'">
      {{ value() ? 'check_circle' : 'cancel' }}
    </mat-icon>
  `
})
export class IconaBoolComponent {
  value = input<unknown>();
  row   = input<unknown>();
}
```

```typescript
// Nel componente pagina
readonly columns: DatatableColumn[] = [
  { key: 'nome',    label: 'Nome' },
  { key: 'stato',   label: 'Stato',   component: StatoBadgeComponent },
  { key: 'premium', label: 'Premium', component: IconaBoolComponent },
];
```

```html
<core-datatable [columns]="columns" [load]="loader" />
```

Il componente riceve sempre:
- `value` — il valore del campo `key` sulla riga corrente
- `row` — l'intera riga (per logiche che dipendono da più campi)

---

## Bottoni azione per riga

```typescript
import { DatatableAction } from '@gpa-gruppo-progetti-avanzati-srl/ng-core-ui';

readonly actions: DatatableAction<User>[] = [
  {
    icon:    'visibility',
    tooltip: 'Visualizza',
    onClick: (row) => this.router.navigate(['/users', row.id]),
  },
  {
    icon:     'edit',
    tooltip:  'Modifica',
    onClick:  (row) => this.openEdit(row),
    disabled: (row) => !this.canEdit,
  },
  {
    icon:    'delete',
    tooltip: 'Elimina',
    onClick: (row) => this.elimina(row),
    hidden:  (row) => !row.canDelete,
  },
];
```

```html
<core-datatable [columns]="columns" [load]="loader" [actions]="actions" />
```

| Campo | Tipo | Descrizione |
|-------|------|-------------|
| `icon` | `string` | Nome icona Material |
| `tooltip` | `string?` | Testo tooltip al hover |
| `onClick` | `(row) => void` | Handler al click |
| `hidden` | `(row) => boolean?` | Nasconde il bottone per quella riga |
| `disabled` | `(row) => boolean?` | Disabilita il bottone per quella riga |

---

## Colore di sfondo per riga

`rowBackground` accetta una funzione che ritorna un valore CSS diretto o `null`:

```typescript
readonly rowBackground = (row: Order): string | null => {
  if (row.scaduto)     return '#fee2e2';           // rosso chiaro
  if (row.inScadenza)  return '#fef9c3';           // giallo chiaro
  if (row.priorita === 'alta') return 'rgba(239,68,68,0.08)';
  return null;
};
```

```html
<core-datatable [columns]="columns" [load]="loader" [rowBackground]="rowBackground" />
```

> Usare valori CSS diretti (hex, rgb, rgba) — non classi Tailwind, che non vengono rilevate a build time quando restituite da funzioni dinamiche.

---

## Loader e filtri dinamici

### `createPagedLoader`

Factory che gestisce la convenzione API GPA:

```typescript
// Loader base
readonly loader = createPagedLoader<User>(
  inject(HttpClient),
  '/api/v1/users',
);

// Con parametri fissi
readonly loader = createPagedLoader<User>(
  inject(HttpClient),
  '/api/v1/users',
  () => ({ stato: 'attivo' }),
);

// Con filtri signal-based (riletti ad ogni cambio pagina)
readonly filtroNome = signal('');
readonly loader     = createPagedLoader<User>(
  inject(HttpClient),
  '/api/v1/users',
  () => ({
    nome:  this.filtroNome(),
    stato: 'attivo',
  }),
);
```

### Loader personalizzato

Per API con convenzioni diverse implementare `DatatableLoader<T>` direttamente:

```typescript
readonly loader: DatatableLoader<User> = (page, pageSize, sort) =>
  this.http.get<UserPage>(`/api/users`, { params: { p: page - 1, size: pageSize } }).pipe(
    map(resp => ({ items: resp.content, total: resp.totalElements }))
  );
```

---

## Refresh manuale

Utile dopo un salvataggio, una creazione o un'eliminazione:

```html
<core-datatable #table [columns]="columns" [load]="loader" />
```

```typescript
@ViewChild('table') table!: DatatableComponent;

async afterSave() {
  await this.service.save(this.form.value);
  this.toast.success('Salvato');
  this.table.refresh();   // ricarica la pagina corrente
}
```

---

## Esempio completo

```typescript
@Component({
  imports: [DatatableComponent, TopbarComponent],
  template: `
    <core-topbar title="Utenti">
      <button mat-flat-button (click)="nuovo()">
        <mat-icon>add</mat-icon> Nuovo
      </button>
    </core-topbar>

    <core-datatable
      #table
      [columns]="columns"
      [load]="loader"
      [actions]="actions"
      [rowBackground]="rowBackground"
      [initialPageSize]="25"
    />
  `
})
export class UsersComponent {
  private http    = inject(HttpClient);
  private router  = inject(Router);
  private confirm = inject(ConfirmService);
  private toast   = inject(ToastService);

  @ViewChild('table') table!: DatatableComponent;

  readonly columns: DatatableColumn[] = [
    { key: 'cognome',  label: 'Cognome', sortable: true },
    { key: 'nome',     label: 'Nome',    sortable: true },
    { key: 'email',    label: 'Email',   sortable: true },
    { key: 'stato',    label: 'Stato', component: StatoBadgeComponent },
    { key: 'premium',  label: 'Premium', component: IconaBoolComponent },
    { key: '_',        label: 'Registrato il',
      format: (row: User) => new Date(row.createdAt).toLocaleDateString('it-IT') },
  ];

  readonly loader = createPagedLoader<User>(this.http, '/api/v1/users');

  readonly actions: DatatableAction<User>[] = [
    { icon: 'edit',   tooltip: 'Modifica', onClick: (r) => this.router.navigate(['/users', r.id]) },
    { icon: 'delete', tooltip: 'Elimina',  onClick: (r) => this.elimina(r), hidden: (r) => !r.canDelete },
  ];

  readonly rowBackground = (row: User): string | null =>
    row.stato === 'sospeso' ? '#fef9c3' : null;

  async elimina(user: User) {
    const ok = await this.confirm.confirm({
      title: 'Elimina utente',
      message: `Eliminare ${user.nome} ${user.cognome}?`,
      type: 'danger',
    });
    if (!ok) return;
    await firstValueFrom(this.http.delete(`/api/v1/users/${user.id}`));
    this.toast.success('Utente eliminato');
    this.table.refresh();
  }
}
```

---

## Vedi anche

- → [Loading Overlay](Component-Loading) — spinner per sezioni in caricamento
- → [Confirm](Component-Confirm) — conferma prima di azioni distruttive
- → [Topbar](Component-Topbar) — barra con titolo e bottoni azione
