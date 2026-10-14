# LoadingService

> Allineata al commit [`298bd68`](https://github.com/GPA-Gruppo-Progetti-Avanzati-SRL/ng-core-ui/commit/298bd686bd80e2137f6af17fe67c24c629edaa8a) di ng-core-ui.

Servizio singleton (`providedIn: 'root'`) che gestisce lo stato di caricamento globale tramite un contatore interno. Più operazioni concorrenti possono richiedere lo spinner indipendentemente — lo spinner scompare solo quando tutte le operazioni sono completate.

---

## API

| Metodo / Proprietà | Tipo | Descrizione |
|--------------------|------|-------------|
| `show()` | `void` | Incrementa il contatore (mostra lo spinner) |
| `hide()` | `void` | Decrementa il contatore (nasconde lo spinner se arriva a 0) |
| `isLoading` | `Signal<boolean>` | `true` quando il contatore è > 0 |

Il contatore non scende mai sotto 0.

---

## Utilizzo manuale

```typescript
readonly loading = inject(LoadingService);

async carica() {
  this.loading.show();
  try {
    this.dati = await firstValueFrom(this.service.getDati());
  } finally {
    this.loading.hide();  // garantito anche in caso di errore
  }
}
```

---

## `isLoading` nel template

```typescript
readonly loading = inject(LoadingService);
```

```html
<!-- Disabilita un bottone durante il caricamento -->
<button mat-flat-button [disabled]="loading.isLoading()" (click)="salva()">
  Salva
</button>

<!-- Mostra un indicatore inline -->
@if (loading.isLoading()) {
  <mat-progress-bar mode="indeterminate" />
}
```

---

## Integrazione automatica con HTTP

`loadingInterceptor` è **già registrato da `provideGPAUICore()`**: ogni chiamata HTTP chiama automaticamente `show()` all'inizio e `hide()` al completamento. Non serve aggiungerlo in `withInterceptors`.

Per escludere una singola richiesta (polling, autocomplete, chiamate in background) usare `SKIP_LOADING`:

```typescript
import { HttpContext } from '@angular/common/http';
import { SKIP_LOADING } from '@gpa-gruppo-progetti-avanzati-srl/ng-core-ui';

this.http.get('/api/stato', { context: new HttpContext().set(SKIP_LOADING, true) });
```

---

## Vedi anche

- → [Loading Overlay](Component-Loading) — componente visuale spinner
- → [Interceptors](Interceptors) — `loadingInterceptor`, `SKIP_LOADING` e gli altri interceptor
