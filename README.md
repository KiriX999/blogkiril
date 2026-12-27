# Kiril Buzylo

**[kirix999.github.io/blogkiril](https://kirix999.github.io/blogkiril/)**

[![Il sito: il mio nome accanto a un buco nero inciso](img/anteprima.jpg)](https://kirix999.github.io/blogkiril/)

Il mio portfolio non si legge, si gira. Cadi in un buco nero, esci dal faro del mio scooter e fai il giro di un lago: ogni progetto è un posto, con i suoi colori. Se premi **Guida tu**, lo scooter lo guidi tu.

Ho 17 anni e studio Informatica all’ENAIP di Varese. Al momento lavoro in [BTP Softel](https://www.btpsoftel.it) e sono aperto a collaborazioni: **besenes8@gmail.com**, oppure [@kirilTrasher](https://t.me/kirilTrasher) su Telegram.

## I posti

| Posto | Che cos’è |
|---|---|
| Cinema all’aperto | Lo showreel, 83 secondi |
| AKAYAMI | Un manga in sumi-e che si legge scorrendo |
| STILLWATCH | Horror per Roblox, da 1 a 4 giocatori |
| KateZoora | L’AI che ti fa le domande invece di darti le risposte |
| Orbita | Mette in ordine i progetti sul PC |
| RenderPulse | Tiene d’occhio i render di Blender |
| CaraTalk | Chat, chiamate e vocali in una PWA |
| ODDYARN | Shorts animati in 2D |
| BTP Softel | Il sito dell’azienda |
| Questo sito | Una TV che mostra quello che stai guardando |
| Casa | Contatti |

## Guida

| Tasto | Cosa fa |
|---|---|
| Frecce o WASD | Guidi (sul telefono c’è una leva) |
| Spazio | Impenni |
| Invio | Entri nel posto più vicino |
| Esc | Torni alla pagina |

C’è un timbro rosso per ogni posto e un cronometro. Il record resta nel tuo browser.

## Come è fatto

- **Three.js e GLSL.** La scena 3D non salva colori ma quanta luce c’è, dove va l’accento e in che verso tratteggiare. L’ultimo shader la stampa come una xilografia, con tre inchiostri per posto.
- **Il buco nero** calcola per ogni pixel come la gravità piega la luce.
- **Il carattere** è Anybody: i titoli si allargano o si stringono per riempire la colonna.
- **Si adatta.** Se il dispositivo fatica, il mondo abbassa la risoluzione. Con “riduci movimento” o senza WebGL resta una pagina normale, con le illustrazioni.
- **Sicurezza.** Content-Security-Policy con hash SHA-256, nessuno script inline libero, nessun dato di visita raccolto. Segnalazioni: [security.txt](.well-known/security.txt).

Il codice pubblicato qui è la versione compilata.

## Licenza

© 2026 Kiril Buzylo. Tutti i diritti riservati: il codice si può guardare, non riusare. Vedi [LICENSE](LICENSE).
