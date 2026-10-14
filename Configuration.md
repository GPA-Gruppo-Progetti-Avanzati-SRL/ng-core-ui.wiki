# Configurazione ambiente

> Allineata al commit [`298bd68`](https://github.com/GPA-Gruppo-Progetti-Avanzati-SRL/ng-core-ui/commit/298bd686bd80e2137f6af17fe67c24c629edaa8a) di ng-core-ui.

## `environment.json`

File JSON servito staticamente e letto a runtime dalla libreria. Va posizionato in modo che sia raggiungibile all'URL configurato (default: `/environment/environment.json`).

```json
{
  "appId": "my-app",
  "appTitle": "My App",
  "appDescription": "La mia applicazione",
  "appTopBarTitle": "My App — Backoffice",
  "theme": "gpa",
  "language": "it",
  "logoutPath": "/logout",
  "logoUrl": "https://cdn.example.com/logo-myapp.png",
  "encryptToken": false,
  "properties": {
    "homeTitle": "Benvenuto",
    "homeSubTitle": "Seleziona una funzione dal menu laterale",
    "coreContext": "opem",
    "apiBaseUrl": "https://api.example.com"
  }
}
```

### Campi

| Campo | Tipo | Obbligatorio | Descrizione |
|-------|------|:---:|-------------|
| `appId` | `string` | ✓ | Identificativo applicazione. Inviato come header `AppId` nella chiamata token e come `X-AppId` dal `contextInterceptor`. Se `encryptToken: true` è anche la base della chiave di decodifica |
| `appTitle` | `string` | ✓ | Titolo nel tab del browser (via `Title` service), impostato quando il bootstrap completa con successo. Durante il caricamento e in errore il titolo viene dal dizionario (`Caricamento...` / `Errore`) |
| `appDescription` | `string` | ✓ | Nome applicazione mostrato nella toolbar (se `appTopBarTitle` è assente) |
| `appTopBarTitle` | `string` | — | Titolo della toolbar; ha la precedenza su `appDescription`. A sua volta può essere sovrascritto a runtime da `SystemService.setCurrentPageTitle()` |
| `theme` | `string` | ✓ | Tema grafico: `gpa`, `cobalt`, `forest` |
| `language` | `string` | — | Lingua della libreria (es. `"it"`, `"en"`, anche `"it-IT"`). Sceglie il dizionario dei testi, il locale del `DateAdapter` e i testi del paginator. Default `"it"`; lingue senza dizionario ricadono su `it`. Vedi → [Testi e lingua](Testi-e-Lingua) |
| `logoutPath` | `string` | ✓ | URL di logout (link nel layout) |
| `logoUrl` | `string` | — | URL del logo mostrato nell'app-switcher (HTTPS, CDN, path relativo). Se assente, il logo non viene visualizzato |
| `encryptToken` | `boolean` | — | Se `true`, la risposta del token endpoint è una stringa esadecimale AES-GCM che la libreria decodifica (vedi sotto) |
| `properties` | `Record<string, unknown>` | — | Configurazione arbitraria app-specific, accessibile via `SystemService.getEnvironmentProperty(key)` |

### Property riservate in `properties`

| Chiave | Usata da | Descrizione |
|--------|----------|-------------|
| `homeTitle` / `homeSubTitle` | Home generata dallo schematic | Titolo e sottotitolo della home |
| `coreContext` | [KV Picker](Component-KvPicker) URL-based | Segmento dell'endpoint `GET /api/<coreContext>/properties/<lookupName>` |

### `encryptToken` è offuscamento, non cifratura

Con `encryptToken: true` la risposta del token è `nonce (12 byte) + ciphertext + tag` in esadecimale, cifrata con AES-GCM. La chiave è lo **SHA-256 dell'`appId`**, che è pubblico (si legge da `environment.json`): chiunque può decodificare il token. Serve solo a non esporre il JSON in chiaro (es. nei log o negli strumenti del browser), **non** a proteggere dati riservati. La sicurezza resta affidata al backend (sessione, ACL).

---

## `provideGPAUICore()`

Chiamato in `app.config.ts`. Registra tutto ciò che serve alla libreria e avvia il bootstrap:

| Cosa registra | Dettaglio |
|---------------|-----------|
| `provideHttpClient(withInterceptors([...]))` | `contextInterceptor`, `redirectInterceptor`, `loadingInterceptor` — vedi → [Interceptors](Interceptors) |
| `MatPaginatorIntl` | `GpaPaginatorIntl`, testi dal dizionario della lingua corrente |
| `DateAdapter` | `GpaDateAdapter` (vedi sotto), con `MAT_DATE_LOCALE = 'it'` e `MAT_DATE_FORMATS` nativi; il locale segue poi `environment.language` |
| Environment initializer | Avvia `SystemService.bootstrap()` **senza bloccare il render**; l'eventuale errore è gestito da `layoutState` |

```typescript
// app.config.ts
import { provideHttpClient } from '@angular/common/http';
import { provideRouter } from '@angular/router';
import { provideGPAUICore, toRoutes } from '@gpa-gruppo-progetti-avanzati-srl/ng-core-ui';
import { APP_ROUTES } from './app.routes.config';

export const appConfig: ApplicationConfig = {
  providers: [
    provideRouter(toRoutes(APP_ROUTES)),
    provideHttpClient(),          // opzionale: anche con withFetch() o interceptor dell'app
    provideGPAUICore(),           // default
  ]
};
```

> Non serve aggiungere a mano `contextInterceptor`/`loadingInterceptor` in `withInterceptors`: sono già registrati da `provideGPAUICore()`. Il `provideHttpClient()` dell'app, anche con `withFetch()` e interceptor propri, convive con quello della libreria in qualsiasi ordine.

```typescript
// Con opzioni
provideGPAUICore({
  tokenUrl:           '/api/v2/token',
  environmentUrl:     '/config/env.json',
  trustedOrigins:     ['https://api.example.it'],
  bootstrapTimeoutMs: 15_000,
  labels: {
    it: { datatable: { empty: 'Nessuna pratica' } },
    en: { datatable: { empty: 'No records' } },
  },
})
```

### `GpaCoreOptions`

| Opzione | Default | Descrizione |
|---------|---------|-------------|
| `tokenUrl` | `/api/token` | Endpoint da cui la libreria recupera token e permessi utente (token `LIB_TOKEN_URL`) |
| `environmentUrl` | `/environment/environment.json` | Endpoint del file di ambiente (token `LIB_ENVIRONMENT_URL`) |
| `trustedOrigins` | `[]` (solo l'origin della pagina) | Origin aggiuntivi che ricevono `X-Context`/`X-AppId` e fanno scattare il reload SSO su status 0 (token `LIB_TRUSTED_ORIGINS`) |
| `bootstrapTimeoutMs` | `30000` | Timeout in ms di **ciascuna** chiamata del bootstrap (environment, token) (token `LIB_BOOTSTRAP_TIMEOUT`) |
| `labels` | `{}` | Override dei testi della libreria per lingua (token `LIB_LABELS`). Vedi → [Testi e lingua](Testi-e-Lingua) |

---

## Date — `GpaDateAdapter`

`provideGPAUICore()` sostituisce il `NativeDateAdapter` di Material con `GpaDateAdapter`:

- le date digitate sono lette **nell'ordine del locale** (`it`: gg/mm/aaaa; separatori `/ . -` e spazio; anno a 2 o 4 cifre) oltre che come `aaaa-mm-gg`; prima `05/03/2025` diventava il 3 maggio;
- le date inesistenti (es. `31/02`) sono invalide;
- le date create dal picker sono alle **12:00 locali**, così `JSON.stringify`/`toISOString` non le spostano al giorno prima.

Per inviare una data al backend come `'YYYY-MM-DD'` usare l'helper `toIsoDate`:

```typescript
import { toIsoDate } from '@gpa-gruppo-progetti-avanzati-srl/ng-core-ui';

const body = { ...this.formModel.model(), nascita: toIsoDate(this.formModel.model().nascita) };
// toIsoDate(null) → null
```

> **Breaking a runtime:** rispetto al `NativeDateAdapter` le date del datepicker hanno ora l'ora a 12:00 invece di 00:00 (`getTime()` cambia, giorno/mese/anno no).

---

## Versione e SHA — `BUILD_INFO`

`AppVersion` e `AppSha` si iniettano al build con `--define` (vedi → [Installazione e setup](Getting-Started#5-build-con-costanti-build-time)) e si leggono tramite `BUILD_INFO`:

```typescript
import { BUILD_INFO } from '@gpa-gruppo-progetti-avanzati-srl/ng-core-ui';

BUILD_INFO.version; // '1.2.3', oppure 'dev' senza --define
BUILD_INFO.sha;     // 'a1b2c3d', oppure 'dev' senza --define
```

Senza `--define` (`ng serve`, test) le globali non esistono: `BUILD_INFO` le legge con `typeof` e ripiega su `'dev'`, invece di lanciare un `ReferenceError` (che prima rompeva anche la pagina di errore).

---

## Lettura delle `properties` a runtime

```typescript
readonly system = inject(SystemService);

// lettura singola proprietà
const apiBase = this.system.getEnvironmentProperty('apiBaseUrl') as string;

// come computed signal
readonly apiBase = computed(() =>
  this.system.environmentProperties()['apiBaseUrl'] as string
);
```

---

## Temi disponibili

Il tema viene applicato automaticamente in base al campo `theme` nel file di ambiente.

| Valore | Colore primario | Colore terziario |
|--------|----------------|-----------------|
| `gpa` | `#274c77` (blu) | `#cae9ff` (celeste) |
| `cobalt` | `#1B44B5` (blu cobalto) | `#EBDD49` (giallo dorato) |
| `forest` | `#06975e` (verde foresta) | `#aff452` (lime) |

Vedi → [Temi e branding](Theming) per i dettagli tecnici.
