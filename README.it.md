# Basket

[English](README.md) | **Italiano**

Gioco di tiro a canestro in 3D che gira nel browser, su computer e telefono. Si disegna col dito (o col mouse) l'arco dal pallone al ferro: la forma del tratto decide la traiettoria, la velocità del gesto decide la potenza.

**[Gioca ora](https://chircoff.github.io/basket/)**

![Il menu principale, disegnato come un tabellone da basket](docs/menu.jpg)

## Indice

- [Il gioco in breve](#il-gioco-in-breve)
- [Flusso delle schermate](#flusso-delle-schermate)
- [Flusso di un tiro](#flusso-di-un-tiro)
- [Modalità](#modalità)
- [Punteggio](#punteggio)
- [Difficoltà](#difficoltà)
- [Le tre arene](#le-tre-arene)
- [Come è fatto](#come-è-fatto)
- [Avvio in locale](#avvio-in-locale)
- [Crediti](#crediti)

## Il gioco in breve

1. Scegli arena, difficoltà e modalità dal tabellone.
2. Appoggia il dito sul pallone e traccia l'arco fino al ferro.
3. Mentre disegni, il colore del tratto dice se la velocità è giusta: verde va bene, azzurro è troppo lento, rosso è troppo veloce.
4. Stacca il dito e il pallone parte.

Il gioco è in italiano e in inglese. Parte nella lingua del browser e si cambia con il pulsante IT/EN nel menu.

Se curvi il tratto di lato dai effetto al pallone. Se lo chiudi sul tabellone tiri di sponda.

![Una partita in corso: due canestri di fila, il pubblico esulta e i pannelli LED mostrano "SWISH! +1"](docs/partita.jpg)

## Flusso delle schermate

```mermaid
flowchart TD
    L[Caricamento] --> M[Menu]
    M -->|Regole| R[Regole]
    R --> M
    M -->|Allenamento| A[Allenamento libero]
    M -->|"Gioca: Lunetta"| I[Presentazione del rivale]
    M -->|"Gioca: altre modalità"| D[Presentazione della sfida]
    I --> C[Conto alla rovescia]
    D --> C
    C --> P[Partita]
    P <-->|"tasto, Esc, P o indietro"| Z[Pausa]
    A <--> Z
    Z -->|Esci| M
    P --> F[Risultato]
    F -->|"turno vinto"| I
    F -->|"finale vinta"| V[Vittoria]
    F -->|"turno perso: riprova"| I
    F -->|"gioca ancora"| D
    F -->|Menu| M
    V -->|"gioca di nuovo"| I
    V -->|Menu| M
```

Ogni schermata ha il suo indirizzo (`#menu`, `#regole`, `#turno`, `#partita`, `#allenamento`, `#risultato`, `#vittoria`), quindi il tasto indietro del browser funziona: durante una partita mette in pausa invece di chiudere il gioco. La pausa scatta da sola anche quando si cambia scheda.

![La presentazione del primo rivale, con la scelta del carrello d'oro](docs/turno.jpg)

## Flusso di un tiro

```mermaid
flowchart TD
    S[Il pallone passa dal carrello alla mano] --> T{Il tocco parte dal pallone?}
    T -->|no| H[Suggerimento: parti dal pallone]
    H --> T
    T -->|sì| G[Si registra il tratto: punti e tempi]
    G --> X{Dove finisce il tratto?}
    X -->|"vicino al ferro"| X1[Tiro al ferro]
    X -->|"sul tabellone"| X2[Tiro di sponda]
    X -->|altrove| X3[Tiro fuori bersaglio]
    X1 --> V[La velocità del gesto corregge la profondità]
    X2 --> V
    X3 --> B
    V --> B[L'altezza dell'arco sceglie il tempo di volo, la curva laterale dà l'effetto]
    B --> N[Simulazione fisica: ferro, tabellone, retina, pavimento]
    N --> E{Passa nel ferro dall'alto?}
    E -->|sì| E1[Punti, serie, festa del pubblico]
    E -->|no| E2[Serie azzerata e consiglio su cosa correggere]
```

### Dal gesto alla traiettoria

Il lavoro lo fa `planShot()`, in quattro passi:

| Cosa disegni | Cosa controlla | Come viene calcolato |
|---|---|---|
| Punto finale | La mira | Un raggio parte dalla telecamera, passa dal punto toccato e incrocia il piano del ferro o quello del tabellone |
| Velocità | La potenza | Lunghezza del tratto divisa per la distanza pallone-ferro sullo schermo e per la durata. Così conta il gesto, non la grandezza dello schermo |
| Altezza dell'arco | La parabola | Si provano tempi di volo da 1,0 a 2,6 secondi e si tiene quello il cui punto più alto sullo schermo somiglia di più al disegno |
| Curva laterale | L'effetto | Lo scostamento massimo dalla linea retta diventa un'accelerazione laterale e una rotazione del pallone |

La velocità ideale è `3,5 + 0,09 × distanza in metri`: da lontano serve un gesto un po' più rapido. Se si esce dal margine di tolleranza, il bersaglio si sposta in avanti (troppo veloce, tiro lungo) o indietro (troppo lento, tiro corto). Alla fine si aggiunge un piccolo tremolio casuale, minore quando la velocità è perfetta.

Dal bersaglio si ricava la velocità iniziale con la formula del moto parabolico. Da lì in poi decide la fisica: nessun canestro è assegnato in anticipo.

## Modalità

| Modalità | Obiettivo | Fine partita |
|---|---|---|
| **Lunetta** | Tre rivali in fila, 25 palloni da cinque posizioni in 60 secondi | Palloni o tempo finiti. Per passare bisogna superare il punteggio del rivale |
| **Percorso** | Otto tappe, da sotto canestro fino a metà campo. Si avanza solo segnando | Otto tappe completate. Conta il tempo |
| **Tre vite** | Tiri da punti sempre diversi e tendenzialmente più lontani, 10 secondi ciascuno | Tre errori |
| **Un minuto** | Più punti possibile, posizione nuova a ogni tiro | Tempo scaduto |
| **Cecchino** | Dieci tiri da tre, due per posizione | Dieci tiri |
| **Giro del mondo** | Sette posizioni attorno al canestro. Due errori dalla stessa posizione riportano all'inizio | Giro completato. Conta il tempo |

Percorso e Giro del mondo si chiudono comunque dopo quattro minuti. C'è anche l'**Allenamento**, senza tempo né avversari.

In Lunetta i rivali diventano più forti e la mano trema di più:

| Turno | Rivale | Punti del rivale |
|---|---|---|
| Primo turno | Bruno "Molla" Ferrante | 11–13 |
| Semifinale | Lia "Cecchina" Marangoni | 15–17 |
| Finale | Teo "Ghiaccio" Valdés | 19–21 |

## Punteggio

I punti di un canestro si ottengono moltiplicando tre valori:

- **Base:** 1 punto in Lunetta. In Tre vite e Un minuto vale 1, 2 o 3 secondo la distanza. In Cecchino vale 3 se il tiro è pulito, 1 se tocca ferro o tabellone.
- **Pallone d'oro:** raddoppia. In Lunetta sono d'oro l'ultimo pallone di ogni posizione e un intero carrello, che si sceglie prima del turno.
- **Serie:** dopo tre canestri di fila il pallone è *in fiamme* (×2), dopo sei è *incandescente* (×3). Un errore azzera tutto.

Il canestro pulito regala anche tempo: 1,5 secondi in Lunetta, 2 in Un minuto. In Lunetta, chi finisce i palloni in anticipo riceve un punto ogni 4 secondi rimasti.

In Percorso e Giro del mondo i punti non contano, conta solo il tempo.

## Difficoltà

Il gesto è sempre lo stesso. Cambia quanto il gioco corregge gli errori.

| | Facile | Normale | Realistico |
|---|---|---|---|
| Margine sulla velocità | ×4 | ×2,3 | ×1 |
| Errore di mira laterale che resta | 12% | 32% | 68% |
| Effetto di una velocità sbagliata | 15% | 40% | 100% |
| Tremolio della mano | 25% | 50% | 100% |
| Zona riconosciuta come "ferro" | ×2,6 | ×1,6 | ×1 |
| Arco troppo piatto | Viene alzato | Viene alzato un po' | Resta com'è |

I valori stanno tutti nella tabella `DIFF` di `index.html`. I record sono condivisi fra i tre livelli.

## Le tre arene

**Stadio.** Palazzetto pieno, anelli LED con pubblicità inventate e dati della partita, tabellone video.

![Arena Stadio](docs/stadio.jpg)

**Campetto.** Campo di strada al tramonto, con murale, recinzione, negozi, strade e palazzi. La retina è di catena, e anche il suono cambia.

![Arena Campetto](docs/campetto.jpg)

**Sul tetto.** Campo in cima a un palazzo, di notte, con la città illuminata attorno.

![Arena Sul tetto](docs/tetto.jpg)

## Come è fatto

Non c'è nessun passaggio di compilazione: il gioco è un solo file HTML più i suoni.

```
index.html   pagina, stile e codice del gioco
sounds/      registrazioni audio e musiche
docs/        immagini dei README (docs/en per la versione inglese)
```

### Il ciclo di gioco

Lo stato vive in un unico oggetto, `S`: schermata, modalità, punti, tempo, palloni in volo. A ogni fotogramma il gioco aggiorna, in quest'ordine:

1. telecamera e tempo;
2. regole della modalità in corso;
3. fisica dei palloni;
4. retina;
5. pubblico, pannelli LED e particelle;
6. rendering 3D ed effetti;
7. il tratto disegnato dal giocatore, sopra la scena.

### Grafica

- **Motore:** [three.js](https://threejs.org) 0.170 caricato da CDN, con ombre morbide, bagliore (bloom) e tone mapping ACES.
- **Texture:** quasi tutto è disegnato dal codice all'avvio. Parquet, asfalto, facciate, insegne e grana del pallone non sono immagini scaricate.
- **Pubblico:** 80 persone diverse, ognuna in 6 pose, dipinte in un'unica texture. Gli spettatori sono un solo `InstancedMesh`, e lo shader sceglie la posa di ciascuno, l'esultanza e la ola.
- **Città:** palazzi, strade e auto sono generati dal codice e fusi per materiale, così la scheda grafica riceve poche chiamate di disegno.
- **Telefono:** la risoluzione interna è limitata per alleggerire il lavoro, e la telecamera si adatta alla forma dello schermo.

### Fisica

- **Pallone:** passi di al massimo 1/240 di secondo. Gestisce gravità, effetto e rimbalzi su ferro, tabellone e pavimento. La rotazione influisce sul rimbalzo.
- **Retina:** 84 nodi collegati da vincoli elastici (integrazione di Verlet). Il pallone la spinge davvero, quindi ogni canestro la muove in modo diverso.
- **Canestro:** vale solo se il centro del pallone attraversa il piano del ferro dall'alto verso il basso.

### Audio

Usa la Web Audio API. Palleggi, ferro, tabellone, retina e pubblico sono registrazioni vere, tagliate in più varianti e con intonazione leggermente diversa a ogni colpo. Se una registrazione non si carica, il gioco sintetizza un suono al suo posto. Riverbero e rumori di fondo cambiano con l'arena.

### Lingue

I testi nel codice sono in italiano. La funzione `_T()` cerca ogni frase nel dizionario `EN`, all'inizio di `index.html`, e restituisce la versione inglese quando serve. Vale anche per le scritte disegnate nella scena: pannelli LED, tabellone video, campo, carrello e cartelli del pubblico. Restano in italiano le insegne dei negozi e i nomi delle pubblicità.

La lingua si decide in quest'ordine: parametro `?lang=it` o `?lang=en` nell'indirizzo, scelta salvata, lingua del browser. Se il browser non è in italiano si parte in inglese. Cambiare lingua ricarica la pagina, perché molte texture vengono disegnate all'avvio.

### Dati salvati

Record, stelle, arena, modalità, difficoltà, lingua e preferenze audio restano nel `localStorage` del browser. Il gioco non ha un server e non invia questi dati a nessuno. Servono connessioni esterne solo per scaricare three.js (jsDelivr) e i caratteri (Google Fonts).

## Avvio in locale

Serve un piccolo server web, perché aprendo direttamente il file il browser blocca il caricamento dei suoni. Con Python installato, dalla cartella del progetto:

```bash
python3 -m http.server 8765
```

Poi apri `http://localhost:8765`. Serve la connessione a internet per three.js e i caratteri.

## Crediti

Registrazioni in pubblico dominio (CC0) da [Freesound](https://freesound.org): palleggi di OBXJohn, ferro di reedhos, tabellone di PerMagnusLindborg, retina di Hann90, pubblico di kyles, SEF7, fattirewhitey e phmiller42.

Musiche da [OpenGameArt](https://opengameart.org): "Funked Up" di Joth e "Raspberry Jam".

Marchi, rivali e pubblicità che si vedono nel gioco sono inventati.
