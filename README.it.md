# SamSho Reader

[English](README.md) · [Español](README.es.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · **Italiano** ·
[Português (Brasil)](README.pt-BR.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

Un mod per screen reader per **SAMURAI SHODOWN** (2019; Steam, PC). Legge i menu, la storia, le liste di comandi, le tabelle e il testo a schermo con lo screen reader che già usi (NVDA, JAWS), nella lingua in cui gira il gioco.

Di Bruno Broiero, con l'aiuto di Claude.

## Cosa fa

- Il menu principale e tutti i sottomenu, con la descrizione di ogni voce.
- Opzioni: gioco, schermo, audio (volumi in %), lingua e sottotitoli, configurazione dei pulsanti (ogni azione con il suo tasto o pulsante).
- Selezione del personaggio, compresi casuale, costumi e colori; selezione dello stage; assegnazione dei lati in Versus.
- Descrizioni: con il cursore su un personaggio o su uno scenario, F1 o la levetta destra di lato dicono che aspetto ha.
- Storia: sottotitoli e dialoghi, sblocchi, epilogo e titoli di coda.
- Tutorial: istruzione, compito e messaggio finale, con i tasti in parole.
- Lista dei comandi: ogni mossa con il suo comando nella notazione scelta; scorsa con lo stick o F2 / F3.
- Pausa e impostazioni dell'Allenamento.
- Database: profilo, classifiche personali, registri generali.
- Galleria: filmati, illustrazioni, voci e musica, con le loro schede e pagine.
- Online: classifiche, schermate di battaglia classificata e casual, liste dei fantasmi della Battaglia fantasma.
- Risultati: la frase del vincitore viene letta da sola; il punteggio resta trattenuto e si chiede con lo stick o F1.
- Avvisi di sblocco e notifiche.

Non viene letto:

- La schermata di congratulazioni alla fine della storia è un'immagine senza testo.
- Le stanze e la chat online non sono state provate con avversari.

## Installazione

Servono la versione Steam per PC di SAMURAI SHODOWN, Windows x64 e uno screen reader in esecuzione (NVDA o JAWS). UE4SS, il caricatore di mod per i giochi Unreal, è incluso nello zip, nella versione che funziona con questo gioco.

**Sono supportate solo le copie ufficiali.** Il mod è fatto per la versione ufficiale attuale del gioco. Su una copia craccata, modificata o non aggiornata può funzionare male, e i problemi che si verificano solo lì non verranno corretti.

Estrai tutto il contenuto dello zip in `SamuraiShodown\Binaries\Win64` (su Steam: `steamapps\common\SamuraiShodown\SamuraiShodown\Binaries\Win64`): `dwmapi.dll`, la cartella `ue4ss` e la cartella `docs`.

Avvia il gioco da Steam, non dal .exe: senza Steam parte in inglese e offline. Il mod dice "SamSho Reader" appena è in funzione; se non lo senti, F8 dice il nome dello screen reader trovato. Nessun file del gioco viene modificato.

Per disinstallare, elimina `dwmapi.dll`, la cartella `ue4ss` e la cartella `docs`. UE4SS e PRISM, la libreria che parla con lo screen reader, hanno le proprie licenze: vedi `THIRD-PARTY.md`.

## Tasti

Fuori da un incontro:

| Tasto | Gamepad | Cosa fa |
|---|---|---|
| F1 | Stick destro sinistra o destra | Dice tutto ciò che è trattenuto (una lista di comandi, una tabella, un risultato) |
| F2 / F3 | Stick destro su / giù | Elemento precedente / successivo di ciò che è trattenuto |
| F10 | Clic dello stick destro | Cambia la notazione dei comandi (Normal, Arcade, Arcade semplificato, FGC, FGC semplificato). La scelta viene salvata |
| F4 | Clic dello stick destro, quando non c'è nulla trattenuto | Legge la legenda dei pulsanti della schermata ("9 o A Conferma, 0 o B Indietro") |

In un incontro:

Nulla parla da solo: il combattimento si sente già. Con lo stick destro chiedi il dato che ti serve:

| Stick destro | Dice |
|---|---|
| Sinistra | Vita di entrambi i lati: "vita 71%, 80%" (prima il tuo lato) |
| Su | Furia: "furia 41%, massima" |
| Giù | Round vinti: "ROUND 1, 0". In Sopravvivenza, Prova a tempo e Ironman, le tue vittorie consecutive |
| Destra | Il tempo del round |
| Clic | Tutto insieme |

Tastiera: F2 vita, F3 furia, F10 round, F1 tutto.

In Sopravvivenza, Prova a tempo e Ironman viene detto solo il tuo lato.

Sempre:

| Tasto | Gamepad | Cosa fa |
|---|---|---|
| F6 | L3 + R3 (le due levette premute insieme) | Spegne il mod e lo riaccende; lo conferma con le parole del gioco per attivato e disattivato. Non viene salvato: parte sempre acceso |
| F8 | | Dice quale screen reader usa il mod |

## Cosa leggono F1, F2, F3 e lo stick destro

Molte schermate mostrano più di ciò che sta sotto il cursore: una lista di comandi, i punteggi di un risultato, una tabella di record, una lezione. Il mod non legge tutto all'arrivo: lo conserva e lo consegna con questi tasti: F3 passa al pezzo successivo, F2 torna al precedente e F1 dice tutto in una volta. Alla fine F3 non dice nulla: così si sa che non c'è altro. Sul pad, la levetta destra fa lo stesso: giù è F3, su è F2, sinistra o destra è F1.

Cosa sia un pezzo dipende dalla schermata:

- **Lista di comandi**: ogni mossa con il suo comando, nella notazione scelta con F10 o il clic della levetta; cambiandola, la mossa viene ripetuta nella nuova. Entrando si dicono il personaggio e la categoria.
- **Tutorial**: ogni frase della spiegazione e del compito, con gli input messi in parole; il clic ne cambia anche la notazione.
- **Risultato**, a fine incontro: la frase del vincitore viene detta da sola; i punteggi aspettano nei tasti, apposta, perché la frase non resti sepolta sotto le cifre.
- **Risultato del versus**: vittorie, sconfitte, pareggi, percentuale e punti di ciascun lato.
- **Dati giocatore**: le tabelle di record e classifiche, una riga per pezzo; all'arrivo si dicono il titolo e la prima riga.
- **Legenda dei pulsanti**: senza nulla di conservato, il clic della levetta (o F4) legge la legenda dei pulsanti della schermata stessa.

## I cinque modi di dire un comando

Nel gioco un comando è una fila di immagini: frecce, tasti, un più. La mod la trasforma in
parole e, poiché i giocatori arrivano da posti diversi (la sala giochi, i forum, o nessuno
dei due), offre cinque modi di sentire la stessa cosa. F10, o un clic dello stick destro,
passa da uno all'altro, e quello scelto resta per la volta successiva.

Lo stesso comando, un quarto di cerchio avanti e taglio forte, in tutti e cinque:

| Notazione | Come suona |
|---|---|
| Normal | giù, diagonale giù avanti, avanti più Taglio forte |
| Arcade | quarto di cerchio avanti, Taglio forte |
| Arcade semplificato | QCF, C |
| FGC | 2 3 6, Taglio forte |
| FGC semplificato | 2 3 6, C |

- **Normal** nomina ogni freccia e non dà nulla per scontato. Il più lungo da sentire e
  quello da cui partire: una diagonale si chiama diagonale, così un input non viene mai
  preso per due.
- **Arcade** nomina la forma che disegna la mano invece delle frecce che attraversa:
  quarto di cerchio, mezzo cerchio, dragon punch e i loro inversi. È come i giocatori si
  dicono un comando a voce.
- **FGC** usa le cifre del tastierino numerico, quelle che scrive la comunità: 2 è giù, 6
  è avanti, 3 la diagonale tra le due. Avanti è dove guarda il tuo lottatore, quindi le
  cifre non cambiano quando cambi lato.
- **Semplificato** non aggiunge nulla di suo, accorcia i due di sopra: la forma diventa
  quello che un giocatore scrive (QCF, HCB, DP) e i tasti diventano le lettere del
  cabinato, A, B e C i tagli leggero, medio e forte, e D il calcio. Il più rapido da
  sentire, una volta che l'abbreviazione è tua.

Due tasti disegnati attaccati si premono insieme, e sono uniti da un più in ogni
notazione. Una serie di frecce che nessuna forma spiega viene letta freccia per freccia:
più lunga, ma mai sbagliata.

## Segnalare un problema

Chiudi il gioco normalmente e invia `SamuraiShodown\Binaries\Win64\ue4ss\UE4SS.log`: registra ciò che il gioco ha mostrato e ciò che il mod ne ha detto, parola per parola, quindi non serve annotare ciò che hai sentito. Indica la schermata e cosa ti aspettavi di sentire.

## Compilazione

Il mod è in Lua, caricato da UE4SS; non si compila nulla tranne `prism_bridge.dll`, il piccolo modulo nativo che passa la voce a PRISM e legge il pad (`native\prism_bridge\build.ps1`, richiede MSVC). `python tools\package.py` costruisce lo zip della release dalla cartella del gioco.

## Traduzioni

Questo README esce in tutte le lingue supportate dal gioco. Solo le versioni inglese e spagnola sono state riviste da un parlante; le correzioni alle altre sono benvenute. Il mod stesso parla la lingua del gioco: quasi tutto ciò che dice è testo del gioco, e le sue poche parole proprie (direzioni, nomi dei tasti, "vita", "rabbia") sono state verificate a orecchio solo in spagnolo.
