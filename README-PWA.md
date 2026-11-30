# Circolo Canottieri Lazio — nuova app PWA (anteprima tecnica 0.1)

Questi file costituiscono soltanto la **prima versione pubblica dell'interfaccia**, per verificare il caricamento in Safari e Chrome e l'aggiunta alla schermata Home.

## Stato
- **NON** collegata al gestionale Google Sheets.
- **NON** mostra tessere personali, QR, presenze o dati dei soci.
- **NON** contiene password, token o endpoint segreti.
- Non sostituisce le app Google Apps Script né il repository `circolo-lazio-scanner`.

## Pubblicazione su GitHub Pages
Settings → Pages → Build and deployment → Deploy from a branch → Branch `main`, folder `/ (root)` → Save.

L'anteprima sarà all'indirizzo `https://canottieri-lazio.github.io/circolo-lazio-app/` dopo la pubblicazione.

## Passo successivo
Collaudare l'apertura della pagina in Safari e Chrome su iPhone. Solo dopo, progettare un'API autenticata: nessun dato riservato verrà pubblicato nel repository GitHub. Evitare di modificare i link delle email già operative prima del collaudo del nuovo accesso.

## File
- `index.html`: pagina pubblica di anteprima
- `manifest.webmanifest`: installazione PWA
- `service-worker.js`: cache limitata ai soli file statici pubblici
- `assets/`: logo e icone ufficiali
