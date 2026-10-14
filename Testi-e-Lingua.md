# Testi e lingua

> Allineata al commit [`320c506`](https://github.com/GPA-Gruppo-Progetti-Avanzati-SRL/ng-core-ui/commit/320c506ef9c96c1c4e9cd7e79c868f7b4498ee03) di ng-core-ui.

Tutti i testi mostrati dalla libreria (titolo del browser, pagine di errore/404/403, layout, confirm/alert, toast, card, topbar, datatable, field, KV picker, paginator) vengono da un **dizionario** scelto in base a `environment.language`. Non ci sono più stringhe fisse nei template.

---

## Scelta della lingua

```json
// environment.json
{ "language": "en" }
```

| `language` | Dizionario usato |
|------------|------------------|
| assente | `it` |
| `"it"`, `"it-IT"`, `"it_IT"` | `it` (`CORE_LABELS_IT`) |
| `"en"`, `"en-GB"`, `"en-US"` | `en` (`CORE_LABELS_EN`) |
| altra lingua senza dizionario (es. `"fr"`) | `it` |

La stessa `language` imposta anche il locale del `DateAdapter` (`DateAdapter.setLocale`), quindi l'ordine giorno/mese/anno con cui `GpaDateAdapter` interpreta le date digitate, e i testi del paginator (`GpaPaginatorIntl`). Vedi → [Configurazione ambiente](Configuration#date--gpadateadapter).

> **Testi cambiati rispetto alla 0.1.x (cambiati nella 0.2.0):** 404 e 403 sono in italiano ("Pagina non trovata", "Accesso negato"), "Logout" è diventato "Esci"; con `language: 'en'` tutti i testi sono in inglese.

---

## Override dei testi — `provideGPAUICore({ labels })`

Gli override sono **parziali e per lingua**: si sovrascrivono solo le chiavi indicate, sezione per sezione; il resto resta quello del dizionario.

```typescript
provideGPAUICore({
  labels: {
    it: {
      datatable: { empty: 'Nessuna pratica trovata' },
      card:      { action: 'Apri' },
      layout:    { logout: 'Disconnetti' },
    },
    en: {
      datatable: { empty: 'No cases found' },
    },
  },
})
```

Il tipo è `CoreLabelsOverrides` (`Record<lingua, { [sezione]?: Partial<sezione> }>`). La chiave della lingua è quella normalizzata (`it`, `en`); è accettata anche la stringa esatta di `environment.language` in minuscolo.

---

## Leggere i testi nel codice — `CoreLabelsService`

```typescript
import { CoreLabelsService } from '@gpa-gruppo-progetti-avanzati-srl/ng-core-ui';

export class MyComponent {
  protected readonly t = inject(CoreLabelsService).labels;   // Signal<CoreLabels>
}
```

```html
<button mat-button>{{ t().confirm.cancel }}</button>
```

`labels` è un `computed` reattivo su `environment()?.language` e sugli override: cambia da solo quando l'ambiente viene caricato.

Funzioni esportate per usi fuori dai componenti:

| Export | Descrizione |
|--------|-------------|
| `CORE_LABELS_IT`, `CORE_LABELS_EN` | Dizionari completi |
| `CoreLabels` | Interfaccia del dizionario |
| `CoreLabelsOverrides` | Tipo degli override per lingua |
| `LIB_LABELS` | `InjectionToken` valorizzato da `provideGPAUICore({ labels })` |
| `labelsLanguage(language)` | Normalizza la lingua (`'it-IT'` → `'it'`, lingue sconosciute → `'it'`) |
| `resolveLabels(language, overrides?)` | Dizionario della lingua con gli override applicati |

---

## Sezioni del dizionario

| Sezione | Chiavi | Default `it` |
|---------|--------|--------------|
| `browserTitle` | `loading`, `error` | `Caricamento...`, `Errore` |
| `errorPage` | `title`, `message`, `contact`, `retry` | `Servizio non disponibile`, `Impossibile avviare l'applicazione.`, `Se il problema persiste, contattare l'amministratore di sistema.`, `Riprova` |
| `notFound` | `title`, `message` | `Pagina non trovata`, `La pagina richiesta non esiste.` |
| `forbidden` | `title`, `message` | `Accesso negato`, `Non hai i permessi per accedere a questa risorsa.` |
| `layout` | `menuToggle`, `primaryNav`, `logout`, `appsMenu`, `home`, `version` | `Apri/Chiudi menu`, `Menu principale`, `Esci`, `Apri il menu delle applicazioni`, `Vai alla home`, `Versione` |
| `confirm` | `title`, `confirm`, `cancel` | `Conferma`, `Conferma`, `Annulla` |
| `alert` | `title`, `close` | `Avviso`, `Chiudi` |
| `toast` | `close` | `Chiudi notifica` |
| `card` | `action`, `unavailable` | `Procedi`, `Non disponibile` |
| `topbar` | `actions` | `Azioni` |
| `datatable` | `loadError`, `retry`, `empty` | `Errore durante il caricamento dei dati`, `Riprova`, `Nessun dato` |
| `field` | `invalid`, `noFile`, `filesSelected(n)`, `selectFile`, `clearFile`, `clearSelection`, `select(label)` | `Campo non valido`, `Nessun file selezionato`, `n file selezionati`, `Seleziona file`, `Annulla selezione file`, `Rimuovi selezione`, `Seleziona <label>` |
| `picker` | `title`, `search`, `description`, `cancel`, `confirm`, `close` | `Seleziona`, `Cerca`, `Descrizione`, `Annulla`, `Conferma`, `Chiudi` |
| `kvOptions` | `loadError` | `Errore nel caricamento delle opzioni` |
| `paginator` | `itemsPerPage`, `nextPage`, `previousPage`, `firstPage`, `lastPage`, `rangeLabel(page, size, length)` | `Righe per pagina:`, `Pagina successiva`, `Pagina precedente`, `Prima pagina`, `Ultima pagina`, `1 – 10 di 42` |

> `filesSelected`, `select` e `rangeLabel` sono funzioni: negli override vanno passate come funzioni, es. `field: { filesSelected: n => `${n} allegati` }`.

I messaggi passati esplicitamente dall'app (es. `confirmLabel` di `ConfirmService.confirm()`, `buttonLabel` di `core-card`, `emptyMessage` di `core-datatable`, i `message` dei validatori) hanno sempre la precedenza sul dizionario.

---

## Vedi anche

- → [Configurazione ambiente](Configuration) — `environment.language`, `provideGPAUICore()`
- → [SystemService](Service-System) — titolo del browser e `layoutState`
