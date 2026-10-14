# Loading Overlay (`core-loading-overlay`)

> Allineata al commit [`320c506`](https://github.com/GPA-Gruppo-Progetti-Avanzati-SRL/ng-core-ui/commit/320c506ef9c96c1c4e9cd7e79c868f7b4498ee03) di ng-core-ui.

Spinner semitrasparente che copre il container padre. Il container deve avere `position: relative`. Gestito da `LoadingService` tramite un contatore: più chiamate concorrenti a `show()` richiedono altrettante `hide()` prima che lo spinner scompaia.

---

## Utilizzo

```typescript
import { LoadingOverlayComponent } from '@gpa-gruppo-progetti-avanzati-srl/ng-core-ui';

@Component({
  imports: [LoadingOverlayComponent],
  ...
})
```

```html
<div class="relative">
  <core-loading-overlay />
  <!-- contenuto della sezione -->
</div>
```

---

## `LoadingService`

### Controllo manuale

```typescript
readonly loading = inject(LoadingService);

async caricaDati() {
  this.loading.show();
  try {
    this.dati = await this.service.getDati();
  } finally {
    this.loading.hide();   // sempre eseguito, anche in caso di errore
  }
}
```

### `isLoading` — signal read-only

```typescript
readonly loading = inject(LoadingService);

// Usare in template
isLoading = this.loading.isLoading;
```

```html
<button [disabled]="isLoading()">Salva</button>
```

### Comportamento del contatore

```typescript
this.loading.show(); // count = 1 → spinner visibile
this.loading.show(); // count = 2
this.loading.hide(); // count = 1 → ancora visibile
this.loading.hide(); // count = 0 → spinner nascosto
// count non scende mai sotto 0
```

---

## `loadingInterceptor` — attivazione automatica su HTTP

`loadingInterceptor` è **già registrato da `provideGPAUICore()`**: lo spinner si attiva automaticamente su **tutte** le chiamate HTTP, senza configurazione in `app.config.ts`.

L'interceptor chiama `show()` all'inizio della request e `hide()` al completamento (sia successo che errore), usando `finalize()` di RxJS. Per escludere una richiesta (polling, autocomplete) usare `SKIP_LOADING`:

```typescript
import { HttpContext } from '@angular/common/http';
import { SKIP_LOADING } from '@gpa-gruppo-progetti-avanzati-srl/ng-core-ui';

this.http.get('/api/stato', { context: new HttpContext().set(SKIP_LOADING, true) });
```

> I layout della libreria usano `<core-loading-overlay />` durante il bootstrap (`layoutState() === 'loading'`). Nelle pagine va posizionato dove serve, dentro un contenitore `relative`: il componente si mostra da solo quando `isLoading()` è `true`.

---

## Esempi

### Tabella con loading locale

```html
<div class="relative rounded-lg border">
  <core-loading-overlay />
  <table>...</table>
</div>
```

### Form con loading durante il salvataggio

```html
<form class="relative">
  @if (saving()) {
    <core-loading-overlay />
  }
  <!-- campi form -->
  <button (click)="salva()">Salva</button>
</form>
```

```typescript
saving = signal(false);

async salva() {
  this.saving.set(true);
  try {
    await this.service.save(this.form.value);
    this.toast.success('Salvato');
  } finally {
    this.saving.set(false);
  }
}
```

### Con `isLoading` signal globale

`<core-loading-overlay />` legge già `LoadingService.isLoading()`: non serve avvolgerlo in un `@if`.

```html
<div class="ui:relative">
  <core-loading-overlay />
  <!-- contenuto -->
</div>
```

---

## Vedi anche

- → [Interceptors](Interceptors) — `loadingInterceptor` e `contextInterceptor`
- → [SystemService](Service-System) — bootstrap e stato globale
