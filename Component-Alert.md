# Alert (`AlertService`)

> Allineata al commit [`320c506`](https://github.com/GPA-Gruppo-Progetti-Avanzati-SRL/ng-core-ui/commit/320c506ef9c96c1c4e9cd7e79c868f7b4498ee03) di ng-core-ui.

Dialog modale informativo con un solo bottone di chiusura, basato su **`MatDialog`**. `alert(options)` restituisce una `Promise<void>` che si risolve quando l'utente chiude il dialog (bottone, **Esc** o backdrop). Utile per mostrare errori, avvisi o messaggi che richiedono attenzione prima di procedere.

> **Nessun tag da aggiungere.** Il dialog è aperto da `MatDialog` e funziona in ogni layout. `<core-alert />` **non va messo** nei template: `AlertComponent` è solo il contenuto del dialog. Se presente da versioni precedenti, rimuoverlo.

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

### `alert(options: AlertOptions): Promise<void>`

| Opzione | Tipo | Default | Descrizione |
|---------|------|---------|-------------|
| `message` | `string` | — | Testo del messaggio **(obbligatorio)** |
| `isHtml` | `boolean` | `false` | Se `true`, `message` è reso come HTML sanitizzato (come in [Confirm](Component-Confirm#messaggio-html--ishtml)) |
| `title` | `string` | dizionario `alert.title` (it: `'Avviso'`) | Titolo del dialog |
| `type` | `AlertType` = `'info' \| 'success' \| 'warning' \| 'danger'` | `'info'` | Colore e icona dell'intestazione |
| `closeLabel` | `string` | dizionario `alert.close` (it: `'Chiudi'`) | Etichetta del bottone di chiusura |

> **Breaking:** `AlertService.state` e `close()` non esistono più.

### Tipi e colori

| `type` | Icona | Colore intestazione | Uso tipico |
|--------|-------|-------------------|------------|
| `'info'` | `info` | Blu | Informazioni generali, istruzioni |
| `'success'` | `check_circle` | Verde | Completamento di un processo lungo |
| `'warning'` | `warning` | Giallo | Avvisi che richiedono attenzione |
| `'danger'` | `error` | Rosso | Errori bloccanti, validazioni fallite |

I colori sono semantici fissi, indipendenti dal tema.

---

## Accessibilità e comportamento

- `role="alertdialog"`, focus trap, focus iniziale sul bottone di chiusura, ripristino del focus (nativi di `MatDialog`)
- **Esc**, click sul backdrop o bottone risolvono la `Promise`
- Più avvisi si **impilano** e ognuno risolve la propria `Promise`
- Larghezza `24rem`, `maxWidth: 95vw`, pannello con classi `ui core-dialog`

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

### Messaggio formattato

```typescript
await this.alert.alert({
  title:   'Importazione parziale',
  message: 'Importati <b>120</b> record.<ul><li>3 scartati per CF non valido</li><li>1 duplicato</li></ul>',
  isHtml:  true,
  type:    'warning',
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
| Ruolo ARIA | `alertdialog` | `dialog` |
| Uso | Informare l'utente | Richiedere una scelta |

---

## Vedi anche

- → [Confirm](Component-Confirm) — dialog con scelta booleana
- → [Toast](Component-Toast) — notifiche automatiche non bloccanti
- → [FullLayout](Layout-Full) — nessun tag da aggiungere nel layout
