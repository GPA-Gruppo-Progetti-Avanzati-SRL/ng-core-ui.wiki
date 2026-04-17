# Topbar (`core-topbar`)

Barra di intestazione di sezione con titolo, descrizione opzionale e uno slot a destra per bottoni e azioni custom. Da usare in cima alle pagine con lista o form.

---

## Utilizzo

```typescript
import { TopbarComponent } from '@gpa-gruppo-progetti-avanzati-srl/ng-core-ui';

@Component({
  imports: [TopbarComponent, MatIconModule, MatButtonModule],
  ...
})
```

```html
<core-topbar title="Elenco ordini" description="Visualizza tutti gli ordini attivi">
  <button mat-icon-button (click)="refresh()" matTooltip="Aggiorna">
    <mat-icon>refresh</mat-icon>
  </button>
  <button mat-icon-button (click)="export()" matTooltip="Esporta CSV">
    <mat-icon>download</mat-icon>
  </button>
</core-topbar>
```

---

## API

| Input | Tipo | Default | Descrizione |
|-------|------|---------|-------------|
| `title` | `string` | `''` | Titolo della sezione (a sinistra) |
| `description` | `string` | `''` | Sottotitolo / descrizione (opzionale, sotto il titolo) |

Il contenuto proiettato tramite `<ng-content>` viene posizionato a destra, allineato verticalmente. Adatto a `mat-icon-button` e `mat-flat-button`.

---

## Esempi

### Solo titolo

```html
<core-topbar title="Dettaglio ordine" />
```

### Con bottone di creazione

```html
<core-topbar title="Utenti" description="Anagrafica completa">
  <button mat-flat-button color="primary" (click)="openCreate()">
    <mat-icon>add</mat-icon>
    Nuovo utente
  </button>
</core-topbar>
```

### Con più azioni

```html
<core-topbar title="Prodotti">
  <button mat-icon-button (click)="toggleFiltri()" matTooltip="Filtri">
    <mat-icon>filter_list</mat-icon>
  </button>
  <button mat-icon-button (click)="refresh()" matTooltip="Aggiorna">
    <mat-icon>refresh</mat-icon>
  </button>
  <button mat-flat-button (click)="nuovo()">
    <mat-icon>add</mat-icon> Nuovo
  </button>
</core-topbar>
```

---

## Vedi anche

- → [Page Header](Component-Page-Header) — intestazione con titolo + sottotitolo + divisore (senza slot azioni)
