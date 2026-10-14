# Interceptors HTTP

> Allineata al commit [`320c506`](https://github.com/GPA-Gruppo-Progetti-Avanzati-SRL/ng-core-ui/commit/320c506ef9c96c1c4e9cd7e79c868f7b4498ee03) di ng-core-ui.

La libreria fornisce tre `HttpInterceptorFn`. **Sono già registrati da `provideGPAUICore()`**, nell'ordine:

```typescript
provideHttpClient(withInterceptors([contextInterceptor, redirectInterceptor, loadingInterceptor]))
```

---

## Configurazione

Non serve aggiungerli in `app.config.ts`:

```typescript
// app.config.ts
export const appConfig: ApplicationConfig = {
  providers: [
    provideRouter(toRoutes(APP_ROUTES)),
    provideHttpClient(withFetch(), withInterceptors([myAuditInterceptor])), // opzionale
    provideGPAUICore(),   // registra contextInterceptor, redirectInterceptor, loadingInterceptor
  ]
};
```

Il `provideHttpClient()` dell'app (con `withFetch()` e interceptor propri) convive con quello di `provideGPAUICore()` in qualsiasi ordine. Gli interceptor restano esportati dalla public API per chi costruisce un setup HTTP custom.

---

## Origin "fidati" — `trustedOrigins`

`contextInterceptor` e `redirectInterceptor` agiscono **solo** sulle richieste verso:

- l'origin della pagina (URL relativi o assoluti sullo stesso origin);
- gli origin elencati in `provideGPAUICore({ trustedOrigins })` (token `LIB_TRUSTED_ORIGINS`).

```typescript
provideGPAUICore({ trustedOrigins: ['https://api.example.it'] })
```

> **Breaking a runtime:** le richieste verso host terzi non ricevono più `X-Context`/`X-AppId`. Se un backend su un altro origin li usa, va dichiarato in `trustedOrigins`.

---

## `contextInterceptor`

Aggiunge gli header di contesto GPA alle richieste same-origin o verso un `trustedOrigins`:

| Header | Valore | Fonte |
|--------|--------|-------|
| `X-Context` | URL completo della pagina corrente | `window.location.href` |
| `X-AppId` | `appId` dell'applicazione (se l'ambiente è già caricato) | `environment().appId` |

Verso host terzi la richiesta passa invariata: l'URL della pagina non esce dal perimetro e l'header custom non provoca un preflight CORS che farebbe fallire la chiamata.

---

## `redirectInterceptor`

Gestisce i redirect SSO (es. `302` emessi dal proxy davanti al frontdoor su sessione scaduta) che il browser segue automaticamente sulle XHR. Se il redirect porta a un origin che non abilita CORS, la XHR fallisce con **status 0** e l'URL di destinazione non è leggibile: l'interceptor ricarica la pagina con `window.location.reload()`, perché la navigazione top-level non è soggetta a CORS e il browser arriva al login SSO.

Lo status 0 arriva però anche con rete assente, backend giù o CORS fallita verso servizi terzi. Per non ricaricare in loop, il reload avviene **solo se tutte** queste condizioni sono vere:

| Condizione | Dettaglio |
|------------|-----------|
| Richiesta verso origin fidato | Origin della pagina o un `trustedOrigins` |
| Browser online | `navigator.onLine !== false` |
| Nessun reload recente | Al massimo un reload ogni **10 secondi**; il timestamp è salvato in `sessionStorage` con chiave `gpa-core:redirect-reload` (senza `sessionStorage` non ricarica) |

Negli altri casi l'errore viene propagato al chiamante. Al bootstrap questo significa che, con backend giù o rete assente, compare la pagina di errore con "Riprova" invece di un reload infinito.

---

## `loadingInterceptor`

Gestisce automaticamente lo stato di caricamento per ogni chiamata HTTP:

1. Chiama `LoadingService.show()` all'avvio della request
2. Chiama `LoadingService.hide()` al completamento tramite `finalize()` — garantito sia in caso di successo che di errore

```typescript
// Equivalente manuale (non necessario con l'interceptor)
this.loading.show();
this.http.get('/api/data').pipe(
  finalize(() => this.loading.hide())
).subscribe(...);
```

---

## Escludere una request dal loading — `SKIP_LOADING`

Per chiamate in background (polling, autocomplete, refresh silenziosi) usare l'`HttpContextToken` `SKIP_LOADING`: la richiesta non tocca il contatore di `LoadingService`.

```typescript
import { HttpContext } from '@angular/common/http';
import { SKIP_LOADING } from '@gpa-gruppo-progetti-avanzati-srl/ng-core-ui';

this.http.get('/api/notifiche', {
  context: new HttpContext().set(SKIP_LOADING, true),
}).subscribe(...);
```

---

## Vedi anche

- → [LoadingService](Service-Loading) — contatore e signal `isLoading`
- → [Loading Overlay](Component-Loading) — componente visuale spinner
- → [SystemService](Service-System) — bootstrap e `environment`
- → [Configurazione ambiente](Configuration) — `provideGPAUICore({ trustedOrigins })`
