# DataTable (`core-datatable`)

> Allineata al commit [`320c506`](https://github.com/GPA-Gruppo-Progetti-Avanzati-SRL/ng-core-ui/commit/320c506ef9c96c1c4e9cd7e79c868f7b4498ee03) di ng-core-ui.

Tabella generica con paginazione e ordinamento. Supporta tre modalità di caricamento:

| Modalità | Come si usa | Quando usarla |
|---|---|---|
| **Signal** | `[data]="mySignal"` | Dati già in memoria come signal Angular — si aggiorna automaticamente |
| **In-memory** | `[load]="createInMemoryLoader(...)"` | Fetch HTTP unico, poi filtro/sort/pagina lato client |
| **Server-side** | `[load]="createPagedLoader(...)"` | Dataset grandi, filtri/sort delegati al backend |

La tabella mostra esattamente le righe restituite, senza righe placeholder di riempimento, e segue il tema (sfondo `bg-surface`, niente più `bg-white` fisso su celle e colonna azioni).

| Stato | Visualizzazione |
|-------|-----------------|
| Primo caricamento (nessuna riga) | Spinner al posto del corpo tabella |
| Ricaricamento (righe già presenti) | Spinner semitrasparente sopra le righe correnti |
| Nessun dato | Messaggio `emptyMessage` (default dizionario `datatable.empty`, it: "Nessun dato") |
| Errore del loader | Messaggio di errore (`role="alert"`) con bottone **Riprova** al posto di tabella e paginator; emesso l'output `loadError` |

**Convenzione API GPA (server-side):**
- Request: `GET /endpoint?pagenumber=N&pagesize=M` (pagina 1-based)
- Response body: `T[]` (array diretto)
- Response header: `totalCount: <count>`

---

## Input disponibili

| Input | Tipo | Default | Descrizione |
|-------|------|---------|-------------|
| `columns` | `DatatableColumn[]` | — | Definizione colonne **(obbligatorio)** |
| `data` | `(() => T[]) \| null` | `null` | Signal (o getter) come sorgente dati reattiva |
| `load` | `DatatableLoader \| null` | `null` | Funzione di caricamento HTTP |
| `actions` | `DatatableAction[]` | `[]` | Bottoni azione per riga |
| `selectionMode` | `DatatableSelectionMode` | `'none'` | Modalità di selezione righe (`'none'` \| `'single'` \| `'multi'`) |
| `initialSelection` | `unknown[]` | `[]` | Righe pre-selezionate |
| `rowKey` | `((row) => unknown) \| null` | `null` | Identità di una riga per la selezione (es. `row => row.id`). Senza, le righe si confrontano per riferimento |
| `rowBackground` | `(row) => string \| null` | — | Colore di sfondo CSS della riga |
| `emptyMessage` | `string` | dizionario `datatable.empty` (it: `'Nessun dato'`) | Testo mostrato quando non ci sono righe |
| `pageSizeOptions` | `number[]` | `[10, 25, 50]` | Opzioni per il selettore pageSize |
| `initialPageSize` | `number` | `10` | Dimensione pagina iniziale |

### Output e API pubblica

| Membro | Tipo | Descrizione |
|--------|------|-------------|
| `(selectionChange)` | `unknown[]` | Emesso a ogni cambio di selezione |
| `(loadError)` | `unknown` | Errore del loader (la tabella mostra comunque messaggio e "Riprova") |
| `selectedRows` | `Signal<unknown[]>` | Selezione corrente |
| `refresh(resetPage?)` | `void` | Ricarica i dati; `true` torna a pagina 1 |
| `clearSelection()` | `void` | Svuota la selezione |

> `data` e `load` sono entrambi facoltativi. Fornire esattamente uno dei due; se nessuno è fornito la tabella rimane vuota (warning in dev).

---

## Modalità signal — `[data]`

Passare un `Signal<T[]>` direttamente. La tabella si aggiorna automaticamente ad ogni cambiamento del signal — nessun `refresh()` necessario.

```typescript
import { DatatableComponent, DatatableColumn } from '@gpa-gruppo-progetti-avanzati-srl/ng-core-ui';

@Component({
  imports: [DatatableComponent],
  template: `<core-datatable [columns]="columns" [data]="items" />`,
})
export class UsersComponent {
  readonly items = signal<User[]>([]);

  readonly columns: DatatableColumn[] = [
    { key: 'nome',    label: 'Nome' },
    { key: 'cognome', label: 'Cognome' },
    { key: 'email',   label: 'Email' },
  ];

  // La tabella si aggiorna automaticamente
  load() {
    this.http.get<User[]>('/api/v1/users').subscribe(data => this.items.set(data));
  }
}
```

Poiché `Signal<T>` è una funzione `() => T`, il binding `[data]="items"` passa il signal stesso (non il suo valore). La tabella chiama `items()` internamente ad ogni ciclo reattivo.

### Con ordinamento client-side

```typescript
readonly columns: DatatableColumn[] = [
  { key: 'cognome', label: 'Cognome', sortable: true },
  { key: 'nome',    label: 'Nome',    sortable: true },
];
```

Il click sull'intestazione colonna ordina i dati in memoria automaticamente, senza configurazione aggiuntiva.

---

## `createSignalLoader` — loader da signal (alternativa)

Factory da usare con `[load]` quando si preferisce il pattern loader ma con dati da signal. Utile quando il componente già usa `[load]` e si vuole aggiungere un filtro testo.

```typescript
import { createSignalLoader } from '@gpa-gruppo-progetti-avanzati-srl/ng-core-ui';

readonly filterText = signal('');
readonly items      = signal<User[]>([]);

readonly loader = createSignalLoader(() => this.items(), {
  filter: () => this.filterText(),
});
```

```html
<core-datatable [columns]="columns" [load]="loader" />
```

Per riflettere un cambiamento del signal chiamare `datatable.refresh()`.

### `SignalLoaderOptions`

| Opzione | Tipo | Descrizione |
|---|---|---|
| `filter` | `() => string` | Testo di ricerca, rievalutato ad ogni chiamata |
| `filterFn` | `(row: T, text: string) => boolean` | Predicato custom. Se omesso: ricerca su tutti i campi stringa |

> **Preferire `[data]` quando possibile** — è più semplice e si aggiorna senza `refresh()`. Usare `createSignalLoader` solo quando occorre il filtro testo con il pattern loader esistente.

---

## Utilizzo base — `createPagedLoader`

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

### Client-side (`createInMemoryLoader`, `createSignalLoader`, `[data]`)

Il sort viene applicato automaticamente sul dataset — basta aggiungere `sortable: true` alla colonna.

### `DatatableSort`

```typescript
type DatatableSort = { field: string; dir: 'asc' | 'desc' } | null;
```

Il primo click su un'intestazione ordina `asc`, il secondo `desc`; ogni cambio di ordinamento torna a pagina 1.

### Accessibilità

Le intestazioni ordinabili sono `<button type="button">` raggiungibili da tastiera (Tab + Invio/Spazio) e la cella `th` espone `aria-sort` (`ascending` / `descending` / `none`). I bottoni azione di riga hanno `aria-label` (= `tooltip`, o il nome dell'icona).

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

## Selezione righe

Aggiungere `selectionMode` per abilitare la selezione. Sono disponibili tre modalità:

| Modalità | UI | Comportamento |
|---|---|---|
| `'none'` (default) | nessuna colonna | zero breaking changes, invariato |
| `'single'` | radio button a sinistra | click per selezionare / ri-click per deselezionare |
| `'multi'` | checkbox per riga + select-all nell'header | selezione multipla, persiste tra i cambi di pagina |

### `rowKey` — selezione stabile con loader server-side

Senza `rowKey` le righe selezionate si confrontano **per riferimento**. Con un loader server-side (`createPagedLoader` o loader custom) ogni fetch crea oggetti nuovi, quindi tornando su una pagina o dopo un `refresh()` la selezione non risulterebbe più evidenziata. Passare una funzione che estrae l'identità della riga:

```html
<core-datatable
  [columns]="columns"
  [load]="loader"
  selectionMode="multi"
  [rowKey]="byId"
/>
```

```typescript
readonly byId = (row: Ordine) => row.id;
```

> **Breaking:** con un loader server-side e la selezione attiva `rowKey` va passato. Con `[data]` o `createInMemoryLoader` (stessi oggetti in cache) il confronto per riferimento resta sufficiente.

### API selezione

| | Tipo | Descrizione |
|---|---|---|
| `selectionChange` | `OutputRef<unknown[]>` | emette ad ogni cambio, sempre un array |
| `selectedRows` | `Signal<unknown[]>` | signal readonly con la selezione corrente |
| `clearSelection()` | `() => void` | resetta la selezione (utile dopo azioni bulk) |

### Esempio — multi selezione con azione bulk

```typescript
@Component({
  imports: [DatatableComponent],
  template: `
    <core-datatable
      [columns]="columns"
      [load]="loader"
      selectionMode="multi"
      (selectionChange)="selected = $event"
      #dt
    />
    <button mat-flat-button (click)="deleteSelected()">
      Elimina {{ selected.length }} selezionati
    </button>
  `,
})
export class OrdiniComponent {
  @ViewChild('dt') dt!: DatatableComponent;

  selected: unknown[] = [];

  async deleteSelected(): Promise<void> {
    await this.service.deleteMany(this.selected as Ordine[]);
    this.dt.clearSelection();
    this.dt.refresh(true);
  }
}
```

### Esempio — selezione singola

```html
<core-datatable
  [columns]="columns"
  [load]="loader"
  selectionMode="single"
  (selectionChange)="onRowSelect($event[0])"
/>
```

```typescript
onRowSelect(row: unknown): void {
  this.detail = row as Ordine;  // $event[0] oppure undefined se deselezionato
}
```

> **`select-all` nell'header** agisce solo sulla pagina corrente. La selezione cross-page persiste automaticamente: selezionare dalla pagina 1, andare alla pagina 2 e selezionare altre righe — entrambe le selezioni sono in `selectedRows`.

> **`rowBackground` e selezione**: se viene fornito sia `rowBackground` che `selectionMode`, il colore di `rowBackground` ha la precedenza sull'highlight di selezione (`bg-primary/5`). Entrambi ora sono visibili: le celle non hanno più uno sfondo bianco fisso che li copriva.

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
| `visible` | `(row) => boolean?` | Mostra il bottone per quella riga (default `true`) |
| `disabled` | `(row) => boolean?` | Disabilita il bottone per quella riga |
| `buttonClass` | `string?` | Classe CSS aggiuntiva da applicare al bottone |

> **Colonna Actions automatica:** la colonna compare se almeno un'azione è visibile su almeno una riga della pagina corrente; altrimenti scompare. `visible` riceve **sempre una riga vera** (mai `null`), quindi predicati come `r => r.stato === 'BOZZA'` sono sicuri.

> **Durante un ricaricamento** le righe correnti restano sotto lo spinner semitrasparente, che ne blocca l'interazione.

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

## Errori di caricamento — `loadError` e "Riprova"

Se l'Observable del loader va in errore, la tabella nasconde righe e paginator e mostra il messaggio `datatable.loadError` (it: "Errore durante il caricamento dei dati") con il bottone **Riprova**, che rilancia la stessa pagina. L'errore è anche emesso su `(loadError)`:

```html
<core-datatable [columns]="columns" [load]="loader" (loadError)="onLoadError($event)" />
```

```typescript
onLoadError(err: unknown): void {
  console.error('Caricamento ordini fallito', err);
}
```

---

## Pagina oltre la fine

Se la pagina corrente risulta vuota ma esistono dati (es. dopo aver cancellato l'ultima riga dell'ultima pagina e chiamato `refresh()`), la tabella torna automaticamente all'ultima pagina esistente invece di mostrare una pagina vuota.

---

## Spinner globale e `SKIP_LOADING`

La tabella ha il proprio spinner. Le chiamate HTTP dei loader passano comunque dal `loadingInterceptor` e incrementano il contatore di `LoadingService`: se nella pagina c'è anche un `<core-loading-overlay />` e non si vuole il doppio spinner, il loader custom può marcare la richiesta con `SKIP_LOADING`:

```typescript
readonly loader: DatatableLoader<User> = (page, pageSize) =>
  this.http.get<User[]>('/api/v1/users', {
    params: { pagenumber: page, pagesize: pageSize },
    observe: 'response',
    context: new HttpContext().set(SKIP_LOADING, true),
  }).pipe(map(r => ({ items: r.body ?? [], total: +(r.headers.get('totalCount') ?? 0) })));
```

---

## Refresh manuale

Funziona con tutte e tre le modalità. In modalità `[data]` è necessario solo per il reset pagina — i cambiamenti del signal si riflettono automaticamente.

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

## Esempio completo — signal con filtro

```typescript
@Component({
  standalone: true,
  imports: [DatatableComponent, MatFormFieldModule, MatInputModule],
  template: `
    <mat-form-field class="w-full mb-4">
      <mat-label>Cerca</mat-label>
      <input matInput [value]="filterText()" (input)="filterText.set($any($event.target).value)" />
    </mat-form-field>

    <core-datatable [columns]="columns" [data]="filteredItems" />
  `,
})
export class UsersComponent {
  private readonly _allItems = signal<User[]>([]);
  readonly filterText = signal('');

  readonly filteredItems = computed(() => {
    const text = this.filterText().toLowerCase();
    if (!text) return this._allItems();
    return this._allItems().filter(u =>
      u.cognome.toLowerCase().includes(text) || u.nome.toLowerCase().includes(text),
    );
  });

  readonly columns: DatatableColumn[] = [
    { key: 'cognome', label: 'Cognome', sortable: true },
    { key: 'nome',    label: 'Nome',    sortable: true },
    { key: 'email',   label: 'Email' },
  ];
}
```

> Con `[data]` il filtro può stare in un `computed()` nel componente — senza `filterFn` nel loader e senza `refresh()`.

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
