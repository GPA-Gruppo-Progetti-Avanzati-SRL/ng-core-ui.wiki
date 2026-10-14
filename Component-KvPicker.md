# KV Picker

> Allineata al commit [`298bd68`](https://github.com/GPA-Gruppo-Progetti-Avanzati-SRL/ng-core-ui/commit/298bd686bd80e2137f6af17fe67c24c629edaa8a) di ng-core-ui.

Quattro componenti picker per opzioni chiave-valore, in due varianti:

| Variante | Caricamento | Factory | Componente |
|---|---|---|---|
| **URL single** | `GET /api/<coreContext>/properties/<lookupName>` | `kvSinglePicker(data, title?, opts?)` | `KvSinglePickerComponent` |
| **URL multi** | stessa chiamata, selezione multipla | `kvMultiPicker(data, title?, opts?)` | `KvMultiPickerComponent` |
| **Signal single** | `Signal<KVOption[]>` già in memoria | `kvSignalSinglePicker(data, title?, opts?)` | `KvSignalSinglePickerComponent` |
| **Signal multi** | stessa signal, selezione multipla | `kvSignalMultiPicker(data, title?, opts?)` | `KvSignalMultiPickerComponent` |

Tutti includono un campo filtro testo che ricerca su `value` e `label` in modalità "contiene" (case-insensitive).

## Endpoint e `coreContext`

I picker URL-based chiamano:

```
GET /api/<coreContext>/properties/<lookupName>
```

dove `coreContext` è letto da `environment.json` → `properties.coreContext` e `lookupName` viene codificato nell'URL (`encodeURIComponent`):

```json
{
  "appId": "my-app",
  "properties": { "coreContext": "opem" }
}
```

Con `coreContext: "opem"` e `lookupName: 'tipo-contratto'` la chiamata è `GET /api/opem/properties/tipo-contratto`. Se `coreContext` è assente il segmento viene omesso (`/api/properties/tipo-contratto`). La risposta attesa è un array `KVProperty[]` (`{ key, value, order, kind }`), o `{ body: KVProperty[] }`.

---

## Utilizzo — factory function (pattern consigliato)

Le factory costruiscono il `LookupDialogConfig` completo con il tipo corretto su `data` — nessun `satisfies` necessario.

```typescript
import {
  kvSinglePicker, kvMultiPicker,
  kvSignalSinglePicker, kvSignalMultiPicker,
} from '@gpa-gruppo-progetti-avanzati-srl/ng-core-ui';

// URL-based: TypeScript valida { lookupName, labelColumn, ... }
readonly tipoConfig      = kvSinglePicker({ lookupName: 'tipo-contratto', labelColumn: 'Tipo' }, 'Seleziona tipo');
readonly categorieConfig = kvMultiPicker({ lookupName: 'categoria', confirmLabel: 'Applica' }, 'Categorie');

// Signal-based: TypeScript valida { options, labelColumn, ... }
readonly statiConfig     = kvSignalSinglePicker({ options: this.stati }, 'Seleziona stato');
readonly coloriConfig    = kvSignalMultiPicker({ options: signal(COLORI), valueColumn: 'Codice' }, 'Colori');
```

Uso nel layout della form:

```typescript
{
  field: ft.tipo,
  label: 'Tipo contratto',
  component: LookupFieldComponent,
  inputs: { dialogConfig: this.tipoConfig },
}
```

### Terzo parametro — `opts`

```typescript
readonly tipoConfig = kvSinglePicker(
  { lookupName: 'tipo-contratto' },
  'Seleziona tipo',
  { width: '900px', maxWidth: '95vw' },   // opzionale
);
```

---

## Interfacce di configurazione

### URL-based — `KvPickerBaseConfig`

| Campo | Tipo | Obbligatorio | Descrizione |
|-------|------|:---:|-------------|
| `lookupName` | `string` | ✓ | Chiave del lookup → `GET /api/<coreContext>/properties/<lookupName>` |
| `labelColumn` | `string` | — | Header colonna descrizione (default dizionario `picker.description`, it: `'Descrizione'`) |
| `valueColumn` | `string` | — | Header colonna codice/id, mostrata a sinistra. Se assente, non compare |
| `cancelLabel` | `string` | — | Etichetta bottone Annulla (default dizionario `picker.cancel`, it: `'Annulla'`) |

`KvSinglePickerConfig` è un **alias di tipo** di `KvPickerBaseConfig` (nessun campo aggiuntivo).
`KvMultiPickerConfig` aggiunge `confirmLabel?: string` (default dizionario `picker.confirm`, it: `'Conferma'`) e `initialIds?: unknown[]`.

### Signal-based — `KvSignalPickerBaseConfig`

| Campo | Tipo | Obbligatorio | Descrizione |
|-------|------|:---:|-------------|
| `options` | `Signal<KVOption[]>` | ✓ | Signal con le opzioni da mostrare |
| `labelColumn` | `string` | — | Header colonna descrizione (default dizionario `picker.description`, it: `'Descrizione'`) |
| `valueColumn` | `string` | — | Header colonna codice/id, mostrata a sinistra. Se assente, non compare |
| `cancelLabel` | `string` | — | Etichetta bottone Annulla (default dizionario `picker.cancel`, it: `'Annulla'`) |

`KvSignalSinglePickerConfig` è un **alias di tipo** di `KvSignalPickerBaseConfig`.
`KvSignalMultiPickerConfig` aggiunge `confirmLabel?: string` (default dizionario `picker.confirm`, it: `'Conferma'`) e `initialIds?: unknown[]`.

> **Breaking:** `KvSinglePickerConfig` e `KvSignalSinglePickerConfig` sono ora alias di tipo, non più interfacce estendibili per declaration merging.

---

## Risultato restituito (`LookupResult`)

```typescript
// Selezione singola
{ id: 'CODICE_VALORE', label: 'Descrizione leggibile' }

// Selezione multipla
{ id: ['VAL1', 'VAL2'], label: 'Descrizione 1, Descrizione 2' }
```

Nei multi-picker le voci già selezionate vengono pre-spuntate alla riapertura (`LookupFieldComponent` passa gli id correnti come `initialIds`). Confermare senza alcuna selezione imposta il campo a `null`.

---

## Opzioni per combobox — `loadKVOptions`

Per riempire un `ComboboxFieldComponent` (o radio/checkbox) da un endpoint che ritorna `KVProperty[]`:

```typescript
import { loadKVOptions, buildApiPath } from '@gpa-gruppo-progetti-avanzati-srl/ng-core-ui';

// in contesto di iniezione (field initializer o costruttore)
readonly tipi = loadKVOptions(buildApiPath('/api', 'opem', 'properties', 'tipo-contratto'));
// Signal<KVOption[]>: [{ value: '', label: '' }, …] ordinati per `order`

readonly tipiSenzaVuoto = loadKVOptions('/api/opem/properties/tipo-contratto', false);
```

| Parametro | Default | Descrizione |
|-----------|---------|-------------|
| `url` | — | Path completo dell'endpoint |
| `blank` | `true` | Aggiunge in testa un'opzione vuota `{ value: '', label: '' }` |

Le proprietà sono mappate `key → value`, `value → label` e ordinate per `order`; una risposta `null` vale lista vuota e la risposta non viene mutata. In caso di errore compare un toast `kvOptions.loadError` (it: "Errore nel caricamento delle opzioni"). `buildApiPath(...segmenti)` concatena con `/` i soli segmenti non vuoti.

---

## Note tecniche

- **URL-based**: URL costruita con `buildApiPath('/api', coreContext, 'properties', encodeURIComponent(lookupName))`. Usa `createInMemoryLoader` (cache in-memory, risposta `T[]` o `{ body: T[] }` GPA). Il filtro richiama `refresh(true)` al cambio testo.
- **Ordinamento per `order`**: i picker URL-based ordinano i record per il campo `KVProperty.order` (ascending) in modo automatico. Il click su una colonna sovrascrive il default.
- **Signal-based**: nessuna HTTP call. Il filtro è un `computed` reattivo — nessun `refresh()` necessario.
- Tutti iniettano `MAT_DIALOG_DATA` (fornito da `LookupPickerDialogComponent`) e `MatDialogRef`.

---

## Vedi anche

- → [FormShell](Component-FormShell) — sistema di form con `LookupFieldComponent`
- → [DataTable](Component-Datatable) — datatable con selezione righe
- → [Configurazione ambiente](Configuration) — `coreContext` in `environment.properties`
