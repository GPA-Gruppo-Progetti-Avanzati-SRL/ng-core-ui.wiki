# Toast (`core-toast`)

Notifiche non bloccanti posizionate in alto a destra dello schermo. Scompaiono automaticamente dopo un timeout. Colori semantici fissi indipendenti dal tema attivo.

> `<core-toast />` è già incluso in `MainLayoutComponent`. Non è necessario aggiungerlo nelle singole pagine.

---

## Utilizzo

Iniettare `ToastService` nel componente e chiamare i metodi:

```typescript
import { ToastService } from '@gpa-gruppo-progetti-avanzati-srl/ng-core-ui';

@Component({ ... })
export class MyComponent {
  private toast = inject(ToastService);

  salva() {
    this.service.save().subscribe({
      next: () => this.toast.success('Salvataggio completato'),
      error: () => this.toast.error('Errore durante il salvataggio'),
    });
  }
}
```

---

## API — `ToastService`

| Metodo | Durata default | Colore | Descrizione |
|--------|:-------------:|--------|-------------|
| `success(message, duration?)` | 3000 ms | Verde | Operazione completata con successo |
| `error(message, duration?)` | 5000 ms | Rosso | Errore o fallimento |
| `info(message, duration?)` | 3000 ms | Blu | Informazione neutrale |
| `warning(message, duration?)` | 4000 ms | Giallo | Avviso non bloccante |

Il parametro `duration` è in millisecondi. Il toast viene rimosso automaticamente allo scadere.

---

## Esempi

```typescript
// Durata standard
this.toast.success('Utente creato con successo');
this.toast.error('Connessione al server non riuscita');
this.toast.info('Nessuna modifica da salvare');
this.toast.warning('Sessione in scadenza tra 5 minuti');

// Durata personalizzata
this.toast.error('Errore critico — contatta il supporto', 10000);
this.toast.success('Importazione completata', 1500);
```

---

## Aggiunta manuale (layout custom)

Se non si usa `MainLayoutComponent`, aggiungere il componente nel template root:

```typescript
import { ToastComponent } from '@gpa-gruppo-progetti-avanzati-srl/ng-core-ui';

@Component({
  imports: [ToastComponent],
  template: `
    <router-outlet />
    <core-toast />
  `
})
```

---

## Vedi anche

- → [Confirm](Component-Confirm) — dialog modale con risposta booleana
- → [Alert](Component-Alert) — dialog informativo modale
- → [MainLayout](Layout-Main) — include già `core-toast`
