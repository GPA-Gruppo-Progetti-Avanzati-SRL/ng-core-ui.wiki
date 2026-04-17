# Loading Overlay (`core-loading-overlay`)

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

Aggiungere in `app.config.ts` per mostrare lo spinner automaticamente su **tutte** le chiamate HTTP:

```typescript
import { loadingInterceptor, contextInterceptor } from '@gpa-gruppo-progetti-avanzati-srl/ng-core-ui';

provideHttpClient(
  withInterceptors([contextInterceptor, loadingInterceptor])
)
```

L'interceptor chiama `show()` all'inizio della request e `hide()` al completamento (sia successo che errore), usando `finalize()` di RxJS.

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

```html
<core-loading-overlay *ngIf="loading.isLoading()" />
```

---

## Vedi anche

- → [Interceptors](Interceptors) — `loadingInterceptor` e `contextInterceptor`
- → [SystemService](Service-System) — bootstrap e stato globale
