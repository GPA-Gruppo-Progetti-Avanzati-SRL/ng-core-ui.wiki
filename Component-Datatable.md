# DataTable (`core-datatable`)

Tabella generica con paginazione e ordinamento, integrata con la convenzione API GPA. Supporta due modalità di caricamento:

| Modalità | Factory | Quando usarla |
|---|---|---|
| **Server-side** | `createPagedLoader` | Dataset grandi, filtri/sort delegati al backend |
| **In-memory** | `createInMemoryLoader` | Dataset piccoli/medi, filtro e sort lato client |

La tabella mostra esattamente le righe restituite, senza righe placeholder di riempimento. In caso di errore HTTP viene mostrato un banner di errore inline al posto della tabella e del paginator.

**Convenzione API GPA (server-side):**
- Request: `GET /endpoint?pagenumber=N&pagesize=M` (pagina 1-based)
- Response body: `T[]` (array diretto)
- Response header: `totalCount: <count>`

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

## Ordinamento

### Server-side (`createPagedLoader`)

Aggiungere `sortable: true` alle colonne. La tabella passa il sort come query param `sort=field:dir`:

```typescript
readonly columns: DatatableColumn[] = [
  { key: 'cognome', label: 'Cognome', sortable: true },
  { key: 'nome',    label: 'Nome',    sortable: true },
  { key: 'email',   label: 'Email' },
];
```

### Client-side (`createInMemoryLoader`)

Il sort viene applicato automaticamente sul dataset in cache — basta aggiungere `sortable: true` alla colonna. Non richiede configurazione aggiuntiva.

### `DatatableSort`

```typescript
type DatatableSort = { field: string; dir: 'asc' | 'desc' } | null;
```

---

## Tipi di colonna

> **Priorità di rendering:** `component` > `format` > `key`

### 1. Colonna semplice

```typescript
{ key: 'nome',    label: 'Nome' }
{ key: 'cognome', label: 'Cognome', width: '150px' }
```

### 2. Colonna con notazione dot

```typescript
{ key: 'indirizzo.citta',    label: 'Città' }
{ key: 'contratto.tipo.cod', label: 'Codice tipo' }
```

### 3. Colonna calcolata (`format`)

```typescript
{
  key: '_',
  label: 'Nome completo',
  format: (row: User) => `${row.nome} ${row.cognome}`,
},
{
  key: 'importo',
  label: 'Importo',
  format: (row: Order) =>
    row.importo.toLocaleString('it-IT', { style: 'currency', currency: 'EUR' }),
},
```

### 4. Colonna con componente custom (`component`)

```typescript
// stato-badge.component.ts
@Component({
  standalone: true,
  template: `
    <span class="px-2 py-0.5 rounded-full text-xs font-medium"
          [style.background-color]="bgColor()" [style.color]="fgColor()">
      {{ label() }}
    </span>
  `
})
export class StatoBadgeComponent {
  value = input<unknown>();
  row   = input<unknown>();
  protected label   = computed(() => STATI[this.value() as string]?.label ?? String(this.value()));
  protected bgColor = computed(() => STATI[this.value() as string]?.bg ?? '#e5e7eb');
  protected fgColor = computed(() => STATI[this.value() as string]?.fg ?? '#374151');
}
```

```typescript
readonly columns: DatatableColumn[] = [
  { key: 'nome',  label: 'Nome' },
  { key: 'stato', label: 'Stato', component: StatoBadgeComponent },
];
```

---

## Bottoni azione per riga

```typescript
readonly actions: DatatableAction<User>[] = [
  {
    icon: 'visibility', tooltip: 'Visualizza',
    onClick: (row) => this.router.navigate(['/users', row.id]),
  },
  {
    icon: 'edit', tooltip: 'Modifica',
    onClick:  (row) => this.openEdit(row),
    disabled: (row) => !this.canEdit,
  },
  {
    icon: 'delete', tooltip: 'Elimina',
    onClick:  (row) => this.elimina(row),
    visible:  (row) => row.canDelete,
  },
];
```

| Campo | Tipo | Descrizione |
|-------|------|-------------|
| `icon` | `string` | Nome icona Material |
| `tooltip` | `string?` | Testo tooltip al hover |
| `onClick` | `(row) => void` | Handler al click |
| `visible` | `(row) => boolean?` | Mostra il bottone per quella riga (default `true`). Se il row param viene ignorato funziona come toggle globale signal-based |
| `disabled` | `(row) => boolean?` | Disabilita il bottone per quella riga |
| `buttonClass` | `string?` | Classe CSS aggiuntiva da applicare al bottone |

> **Colonna Actions automatica:** se tutte le azioni hanno `visible` che ritorna `false` (es. `visible: () => isAdmin()` con `isAdmin()` falso), la colonna Actions scompare automaticamente dalla tabella.

---

## Colore di sfondo per riga

```typescript
readonly rowBackground = (row: Order): string | null => {
  if (row.scaduto)    return '#fee2e2';
  if (row.inScadenza) return '#fef9c3';
  return null;
};
```

> Usare valori CSS diretti (hex, rgba) — non classi Tailwind.

---

## `createPagedLoader` — paginazione server-side

Factory per la convenzione API GPA. Ogni cambio pagina/sort esegue una nuova chiamata HTTP.

Firma: `createPagedLoader<T>(http, url, params?, headers?)`

| Parametro | Tipo | Descrizione |
|-----------|------|-------------|
| `params` | `() => Record<string,string\|number>` | Parametri query aggiuntivi, rievalutati ad ogni chiamata |
| `headers` | `() => Record<string,string>` | Header HTTP custom da iniettare nella richiesta |

```typescript
// Base
readonly loader = createPagedLoader<User>(inject(HttpClient), '/api/v1/users');

// Con parametri fissi
readonly loader = createPagedLoader<User>(
  inject(HttpClient), '/api/v1/users',
  () => ({ stato: 'attivo' }),
);

// Con filtri signal-based (riletti ad ogni chiamata)
readonly filtroNome = signal('');
readonly loader     = createPagedLoader<User>(
  inject(HttpClient), '/api/v1/users',
  () => ({ nome: this.filtroNome() }),
);

// Con header custom (es. multi-tenant)
readonly loader = createPagedLoader<User>(
  inject(HttpClient), '/api/v1/users',
  () => ({ stato: 'attivo' }),
  () => ({ 'X-Tenant': this.tenantId() }),
);
```

---

## `createInMemoryLoader` — paginazione in-memory

Scarica **tutti i record in un'unica chiamata** HTTP, poi gestisce paginazione, ordinamento e filtro interamente lato client. Ideale per liste di dimensione limitata (< 5000 righe) dove non serve il sort server-side.

```typescript
import {
  DatatableComponent,
  createInMemoryLoader,
} from '@gpa-gruppo-progetti-avanzati-srl/ng-core-ui';

// Base — una chiamata HTTP, poi tutto client-side
readonly loader = createInMemoryLoader<Comune>(inject(HttpClient), '/api/v1/comuni');
```

```html
<core-datatable [columns]="columns" [load]="loader" />
```

### Con filtro testo

```typescript
readonly filterText = signal('');

readonly loader = createInMemoryLoader<Comune>(inject(HttpClient), '/api/v1/comuni', {
  filter: () => this.filterText(),
  // filterFn omesso → ricerca case-insensitive su tutti i campi stringa (default)
});
```

```html
<mat-form-field>
  <input matInput placeholder="Cerca..." (input)="onFilter($event)" />
</mat-form-field>

<core-datatable #table [columns]="columns" [load]="loader" />
```

```typescript
@ViewChild('table') table!: DatatableComponent;

onFilter(event: Event): void {
  this.filterText.set((event.target as HTMLInputElement).value);
  this.table.refresh(true);  // reset alla pagina 1
}
```

### Con `filterFn` custom

```typescript
readonly loader = createInMemoryLoader<Person>(inject(HttpClient), '/api/v1/persons', {
  filter: () => this.filterText(),
  filterFn: (row, text) => {
    const lower = text.toLowerCase();
    return row.cognome.toLowerCase().includes(lower)
        || row.nome.toLowerCase().includes(lower)
        || row.codiceFiscale.toLowerCase().includes(lower);
  },
});
```

### `invalidate()` — forzare il re-fetch

Il dataset viene cachato nel closure. Per ri-scaricare i dati dopo una modifica:

```typescript
async afterSave() {
  await this.service.save(data);
  this.loader.invalidate();       // svuota la cache
  this.table.refresh(true);       // ri-scarica tutto e torna a pagina 1
}
```

### `InMemoryLoaderOptions`

| Opzione | Tipo | Descrizione |
|---|---|---|
| `extraParams` | `() => Record<string, string \| number>` | Parametri URL aggiuntivi, valutati solo al momento del fetch |
| `headers` | `() => Record<string, string>` | Header HTTP custom, valutati solo al momento del fetch |
| `filter` | `() => string` | Segnale/funzione che restituisce il testo di ricerca |
| `filterFn` | `(row: T, text: string) => boolean` | Predicato custom. Se omesso: ricerca su tutti i campi stringa |

### Formato risposta supportato

`createInMemoryLoader` accetta entrambi i formati:

```
T[]              // array diretto
{ body: T[] }    // convenzione GPA
```

---

## Refresh manuale

```html
<core-datatable #table [columns]="columns" [load]="loader" />
```

```typescript
@ViewChild('table') table!: DatatableComponent;

// Ricarica la pagina corrente
this.table.refresh();

// Ricarica e torna a pagina 1
this.table.refresh(true);
```

---

## Loader personalizzato

Per API con convenzioni diverse implementare `DatatableLoader<T>` direttamente:

```typescript
readonly loader: DatatableLoader<User> = (page, pageSize, sort) =>
  this.http.get<UserPage>('/api/users', {
    params: { p: page - 1, size: pageSize },
  }).pipe(
    map(resp => ({ items: resp.content, total: resp.totalElements })),
  );
```

---

## Esempio completo — in-memory con filtro

```typescript
@Component({
  standalone: true,
  imports: [DatatableComponent, MatFormFieldModule, MatInputModule],
  template: `
    <mat-form-field class="w-full mb-4">
      <mat-label>Cerca comune</mat-label>
      <input matInput (input)="onFilter($event)" />
    </mat-form-field>

    <core-datatable #table [columns]="columns" [load]="loader" [initialPageSize]="25" />
  `,
})
export class ComuniComponent {
  private http = inject(HttpClient);

  @ViewChild('table') table!: DatatableComponent;

  readonly filterText = signal('');

  readonly columns: DatatableColumn[] = [
    { key: 'codice',    label: 'Codice',    sortable: true },
    { key: 'nome',      label: 'Nome',      sortable: true },
    { key: 'provincia', label: 'Provincia', sortable: true },
    { key: 'regione',   label: 'Regione' },
  ];

  readonly loader = createInMemoryLoader<Comune>(this.http, '/api/v1/comuni', {
    filter: () => this.filterText(),
    filterFn: (row, text) => {
      const lower = text.toLowerCase();
      return row.nome.toLowerCase().includes(lower)
          || row.codice.toLowerCase().includes(lower);
    },
  });

  onFilter(event: Event): void {
    this.filterText.set((event.target as HTMLInputElement).value);
    this.table.refresh(true);
  }
}
```

---

## Vedi anche

- → [Loading Overlay](Component-Loading) — spinner per sezioni in caricamento
- → [Confirm](Component-Confirm) — conferma prima di azioni distruttive
- → [Topbar](Component-Topbar) — barra con titolo e bottoni azione
