# Divisori per cassetti in cartone

Pagina statica per progettare le divisioni di un cassetto con strisce di cartone e connettori stampati in 3D.

- Editor della pianta: aggiungi, dividi, unisci e ridimensiona gli scomparti. I connettori (L, T, X e la giunta dritta I) vengono calcolati in automatico e si possono modificare nodo per nodo.
- Parametri: cassetto, spessore del cartone, fessura, profondità dell'alloggio, pareti calcolate dalle impostazioni dello slicer (wall loops e larghezze di linea), raccordi e invito.
- Con "Conferma progetto e genera STL" ottieni un STL per ogni tipo di connettore, con la quantità da stampare, più un tester della fessura. Ottieni anche la lista dei pezzi di cartone raggruppati per misura e il piano di taglio sui fogli che hai a disposizione.

Tutto gira nel browser: nessun server e nessun dato inviato. Il progetto si salva da solo nel browser e si può esportare o importare in JSON.

## Pubblicare su GitHub Pages

1. Crea un repository e carica `index.html` e la cartella `vendor/` nella radice.
2. Apri *Settings → Pages* e scegli *Deploy from a branch*, ramo `main`, cartella `/ (root)`.
3. Dopo un minuto la pagina è online su `https://<utente>.github.io/<repository>/`.

La cartella `vendor/` contiene il motore geometrico [manifold-3d](https://github.com/elalish/manifold) (licenza Apache-2.0). Se la ometti, la pagina lo scarica da jsDelivr.

Per provarla in locale serve un piccolo server, perché i moduli e il WASM non si caricano da `file://`:

```
python3 -m http.server
```
