# Alert (`core-alert`)

Dialog modale informativo con un solo bottone di chiusura. Restituisce una `Promise<void>` che si risolve quando l'utente chiude il dialog. Utile per mostrare errori, avvisi o messaggi che richiedono attenzione prima di procedere.

> `<core-alert />` è già incluso in `MainLayoutComponent`. Non è necessario aggiungerlo nelle singole pagine.

---

## Utilizzo

```typescript
import { AlertService } from '@gpa-gruppo-progetti-avanzati-srl/ng-core-ui';

@Component({ ... })
export class MyComponent {
  private alert = inject(AlertService);

  async mostraErrore() {
    await this.alert.alert({
      title:   'Errore di validazione',
      message: 'Il codice fiscale inserito non è valido.',
      type:    'danger',
    });
    // l'esecuzione riprende dopo la chiusura del dialog
  }
}
```

---

## API — `AlertService`

### `alert(options): Promise<void>`

| Opzione | Tipo | Default | Descrizione |
|---------|------|---------|-------------|
| `message` | `string` | — | Testo del messaggio **(obbligatorio)** |
| `title` | `string` | `'Avviso'` | Titolo del dialog |
| `type` | `'info' \| 'success' \| 'warning' \| 'danger'` | `'info'` | Colore dell'intestazione |
| `closeLabel` | `string` | `'Chiudi'` | Etichetta del bottone di chiusura |

### Tipi e colori

| `type` | Colore intestazione | Uso tipico |
|--------|-------------------|------------|
| `'info'` | Blu | Informazioni generali, istruzioni |
| `'success'` | Verde | Completamento di un processo lungo |
| `'warning'` | Giallo | Avvisi che richiedono attenzione |
| `'danger'` | Rosso | Errori bloccanti, validazioni fallite |

---

## Esempi

### Errore di validazione

```typescript
await this.alert.alert({
  title:      'Dati non validi',
  message:    'Il codice fiscale inserito non corrisponde ai dati anagrafici.',
  type:       'danger',
  closeLabel: 'Ho capito',
});
```

### Avviso prima di un'azione

```typescript
await this.alert.alert({
  title:   'Attenzione',
  message: 'Il sistema andrà in manutenzione tra 10 minuti. Salva il tuo lavoro.',
  type:    'warning',
});
// L'utente ha letto il messaggio — procedi
```

### Conferma completamento

```typescript
await this.alert.alert({
  title:      'Importazione completata',
  message:    `Sono stati importati ${count} record con successo.`,
  type:       'success',
  closeLabel: 'Ottimo',
});
```

### In una catena async

```typescript
async elabora() {
  try {
    await this.service.process();
    await this.alert.alert({
      title:   'Elaborazione completata',
      message: 'Il file è stato elaborato correttamente.',
      type:    'success',
    });
    this.router.navigate(['/list']);
  } catch (e) {
    await this.alert.alert({
      title:   'Errore',
      message: 'Si è verificato un errore durante l\'elaborazione. Riprova.',
      type:    'danger',
    });
  }
}
```

---

## Differenza con Confirm

| | `AlertService` | `ConfirmService` |
|-|:-:|:-:|
| Bottoni | Solo chiusura | Conferma + Annulla |
| Ritorna | `Promise<void>` | `Promise<boolean>` |
| Uso | Informare l'utente | Richiedere una scelta |

---

## Aggiunta manuale (layout custom)

```typescript
import { AlertComponent } from '@gpa-gruppo-progetti-avanzati-srl/ng-core-ui';

@Component({
  imports: [AlertComponent],
  template: `
    <router-outlet />
    <core-alert />
  `
})
```

---

## Vedi anche

- → [Confirm](Component-Confirm) — dialog con scelta booleana
- → [Toast](Component-Toast) — notifiche automatiche non bloccanti
- → [MainLayout](Layout-Main) — include già `core-alert`
