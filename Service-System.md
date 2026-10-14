# SystemService

> Allineata al commit [`320c506`](https://github.com/GPA-Gruppo-Progetti-Avanzati-SRL/ng-core-ui/commit/320c506ef9c96c1c4e9cd7e79c868f7b4498ee03) di ng-core-ui.

Servizio singleton (`providedIn: 'root'`) che gestisce il bootstrap dell'applicazione e mantiene lo stato globale tramite Angular signals. È il punto centrale di accesso alle informazioni sull'utente autenticato, sui permessi e sull'ambiente.

---

## Bootstrap

Il bootstrap **non parte più dal costruttore** di `SystemService`: lo avvia `provideGPAUICore()` con un environment initializer **non bloccante** (il render prosegue e i layout mostrano lo spinner). Iniettare `SystemService` in un test non fa quindi partire chiamate HTTP.

> **Breaking:** senza `provideGPAUICore()` (già aggiunto da `ng add`) il bootstrap non parte; in quel caso va chiamato esplicitamente `system.bootstrap()`.

I layout e le pagine non avviano il bootstrap — leggono lo stato tramite `layoutState`. Il `MenuGuard` ne attende la `Promise` con `await system.bootstrap()`.

La sequenza è:
1. `GET {environmentUrl}` → popola `environment`
2. `GET {tokenUrl}` (con header `AppId: {appId}`, risposta testuale; decodificata se `encryptToken: true`) → popola `whoami`, `paths`, `apps` e i contesti
3. `menuTree` è un `computed` derivato da `paths` — si aggiorna automaticamente

Ogni chiamata ha un **timeout** configurabile con `provideGPAUICore({ bootstrapTimeoutMs })` (default 30 000 ms): un backend che non risponde porta all'errore invece di uno spinner infinito.

### Deduplicazione e failure

Chiamate concorrenti riusano la stessa `Promise` (`bootstrapPromise`); se i dati sono già caricati `bootstrap()` ritorna subito. In caso di **errore** la promise rifiutata resta in cache — nessun retry automatico — e `layoutState()` diventa `'error'`: il layout mostra `<core-error-page />` con il bottone **Riprova**, che ricarica la pagina allo stesso URL (il guard non reindirizza più a `/error`, quindi l'URL richiesto è conservato).

### Effetti

| Effetto | Cosa fa |
|---------|---------|
| Tema | `StyleManagerService.setTheme(environment().theme)` a ogni cambio di ambiente |
| Titolo del browser | `loading` → testo `browserTitle.loading` (it: `Caricamento...`), `error` → `browserTitle.error` (it: `Errore`), `ready` → `environment().appTitle` |
| Locale date | `DateAdapter.setLocale(environment().language ?? 'it')` |

---

## Segnali esposti

| Signal | Tipo | Kind | Descrizione |
|--------|------|------|-------------|
| `whoami` | `{ user, roles, capabilities } \| null` | signal | Utente autenticato |
| `paths` | `PathNode[] \| null` | signal | Tutti i path consentiti dal token |
| `menuTree` | `PathNode[] \| null` | computed | Nodi con `menu: true`, ordinati per `order` (poi per `id`) |
| `apps` | `App[] \| null` | signal | Applicazioni disponibili nell'app-switcher (ordinate) |
| `environment` | `Environment \| null` | signal | Configurazione runtime |
| `environmentProperties` | `Record<string, unknown>` | computed | Da `environment().properties` |
| `layoutState` | `'loading' \| 'ready' \| 'error'` | computed | Stato del ciclo di vita del bootstrap |
| `allowedEndpoints` | `Set<string>` | computed | Endpoint normalizzati da `paths` |
| `currentPageTitle` | `string` | computed | Titolo della toolbar: override → `appTopBarTitle` → `appDescription` → `'Enterprise App'` |

### `PathNode`

```typescript
interface PathNode {
  id: string;
  name?: string;          // etichetta del menu
  description?: string;
  icon?: string;
  endpoint?: string | null;
  order?: number;
  menu?: boolean;
}
```

---

## Metodi

### `canDo(action)`

Verifica se l'utente ha una specifica capability. Accetta un `CoreAction` o l'id stringa, confrontato **esattamente** con `whoami().capabilities`:

```typescript
const puoEliminare = this.system.canDo('cap:my-app:action:delete');
const puoCreare    = this.system.canDo(ACTION_CREATE);   // CoreAction
```

### `getEnvironmentProperty(key)`

```typescript
const apiBase = this.system.getEnvironmentProperty('apiBaseUrl') as string;
```

### `setCurrentPageTitle(title?)` / `resetCurrentPageTitle()`

Sovrascrive (o ripristina) il titolo mostrato nella toolbar dei layout:

```typescript
this.system.setCurrentPageTitle(`Pratica ${pratica.numero}`);
// ...
this.system.resetCurrentPageTitle();
```

### `getContextByType(contextType)` / `getContext(contextType, id)`

Ritornano `Signal` sui contesti ricevuti dal token (`contexts`), filtrati per `contextType` (ed eventualmente `id`):

```typescript
readonly siti = this.system.getContextByType('site');            // Signal<Context[]>
readonly sito = this.system.getContext('site', 'roma');          // Signal<Context | undefined>
```

### `normalizePath(path)`

Normalizza un path (rimuove trailing slash, aggiunge leading slash, ignora query string).

### `bootstrap()`, `loadEnvironment()`, `loadToken()`

Pubblici ma normalmente non vanno chiamati: `bootstrap()` è avviato da `provideGPAUICore()`.

---

## Uso nei componenti

```typescript
@Component({ ... })
export class MyComponent {
  readonly system = inject(SystemService);

  readonly utente = this.system.whoami;
  readonly canCreate = computed(() => this.system.canDo(ACTION_CREATE));
  readonly apiBase = computed(() =>
    this.system.getEnvironmentProperty('apiBaseUrl') as string
  );
}
```

```html
<span>Benvenuto, {{ system.whoami()?.user }}</span>

@if (canCreate()) {
  <button mat-flat-button (click)="nuovo()">Nuovo</button>
}
```

---

## Vedi anche

- → [Configurazione ambiente](Configuration) — struttura di `environment.json`, `provideGPAUICore()`
- → [Testi e lingua](Testi-e-Lingua) — dizionario e `environment.language`
- → [Routing e permessi](Routing) — `MenuGuard`, capability e rotte
- → [MenuGuard](Service-MenuGuard)
