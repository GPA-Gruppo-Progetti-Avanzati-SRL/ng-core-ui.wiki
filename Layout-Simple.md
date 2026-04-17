# SimpleLayoutComponent

Shell minimale con sola toolbar. Da usare per pagine che non richiedono navigazione laterale (login, wizard, pagine pubbliche).

---

## Utilizzo

```typescript
// app.config.ts
provideRouter(toRoutes(APP_ROUTES, { layout: 'simple' }))
```

oppure solo per alcune rotte, usando layout misti non ancora supportati nativamente — in quel caso montare `SimpleLayoutComponent` direttamente come layout di una sotto-gerarchia di rotte.

---

## Differenze rispetto a MainLayout

| Funzionalità | MainLayout | SimpleLayout |
|-------------|:---------:|:------------:|
| Sidenav con menu | ✓ | — |
| Toolbar con titolo | ✓ | ✓ |
| App-switcher | ✓ | — |
| Nome utente / Logout | ✓ | — |
| `core-toast` integrato | ✓ | — |
| `core-confirm` integrato | ✓ | — |
| `core-alert` integrato | ✓ | — |

Con `SimpleLayoutComponent` aggiungere manualmente i componenti overlay se necessari:

```html
<!-- Nel template del layout custom o della pagina root -->
<core-toast />
<core-confirm />
<core-alert />
```

---

## Vedi anche

- → [MainLayout](Layout-Main) — layout completo con sidenav
