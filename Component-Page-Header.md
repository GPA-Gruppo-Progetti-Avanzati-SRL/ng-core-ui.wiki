# Page Header (`core-page-header`)

> Allineata al commit [`320c506`](https://github.com/GPA-Gruppo-Progetti-Avanzati-SRL/ng-core-ui/commit/320c506ef9c96c1c4e9cd7e79c868f7b4498ee03) di ng-core-ui.

Intestazione di pagina con titolo, sottotitolo opzionale e divisore orizzontale. Da usare in cima al template di una pagina di dettaglio o form.

---

## Utilizzo

```typescript
import { PageHeaderComponent } from '@gpa-gruppo-progetti-avanzati-srl/ng-core-ui';

@Component({
  imports: [PageHeaderComponent],
  ...
})
```

```html
<core-page-header
  title="Dettaglio ordine"
  subtitle="Visualizza e modifica i dati dell'ordine selezionato"
/>
```

---

## API

| Input | Tipo | Default | Descrizione |
|-------|------|---------|-------------|
| `title` | `string` | `''` | Titolo principale della pagina |
| `subtitle` | `string` | `''` | Sottotitolo descrittivo (opzionale) |

---

## Esempi

### Pagina di dettaglio

```html
<core-page-header
  title="Ordine #{{ ordine.numero }}"
  subtitle="Creato il {{ ordine.data | date:'dd/MM/yyyy' }}"
/>

<div class="p-4">
  <!-- contenuto pagina -->
</div>
```

### Solo titolo

```html
<core-page-header title="Impostazioni" />
```

### Con titolo dinamico

```typescript
readonly ordine = signal<Ordine | null>(null);
readonly headerTitle = computed(() =>
  this.ordine() ? `Ordine #${this.ordine()!.numero}` : 'Caricamento...'
);
```

```html
<core-page-header [title]="headerTitle()" subtitle="Dettaglio e modifica" />
```

---

## Differenza con Topbar

| | `core-page-header` | `core-topbar` |
|-|-|-|
| Stile | Titolo grande + divisore | Barra compatta con sfondo |
| Azioni | — | ✓ (input `actions: TopbarAction[]`, responsive) |
| Uso tipico | Pagine di dettaglio / form | Liste, tabelle, sezioni con azioni |

- → [Topbar](Component-Topbar)
