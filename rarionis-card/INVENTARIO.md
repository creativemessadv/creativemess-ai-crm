# Rarionis Card — tutto quello che c'è oggi

Inventario del 7/12/2026, fatto leggendo il codice e gli appunti delle chat RARIONIS e REGIA. Non ho toccato niente.

Questa è la lista del "deve esserci tutto": ogni voce va nel nuovo programma, a meno che tu non decida di toglierla.

Come leggerla:

- ✅ funziona oggi
- ⏸ c'è il codice ma è spento o nascosto
- ⚠️ rotto, doppio o da decidere

Accanto a ogni voce puoi scrivere: **tenere**, **migliorare** o **togliere**.

---

## 1. Negozio online (quello che vedono i clienti)

Oggi: www.rarionis.it. L'ingresso, i pagamenti Stripe e il vecchio sito sono su Vercel; il negozio vero gira su Cloudflare.

- ✅ Home con le carte in vetrina, le categorie e i link a Instagram e Tilt
- ✅ Catalogo con ricerca e filtri (categoria, lingua, espansione, ordinamento); le copie della stessa carta sono raggruppate
- ✅ Scheda carta: foto HD, condizioni, carte simili, "chiedi info su questa carta"
- ✅ Carrello e pagamento con Stripe
  - spedizione BRT: 5,99 € Italia, 7,99 € isole
  - oppure "giacenza" a 0 €
  - le copie restano bloccate per 35 minuti durante il pagamento
- ✅ Account cliente:
  - registrazione e accesso
  - recupero password con codice (non arriva nessuna email)
  - profilo
  - fino a 10 indirizzi
  - "I miei ordini"
  - notifiche
- ✅ Giacenza 90 giorni: le carte pagate restano da voi, gli acquisti successivi vanno nello stesso pacco e il cliente chiede e paga la spedizione a parte (tracking BRT)
- ✅ Pagine di assistenza: FAQ, spedizioni, resi, privacy, cookie, termini, Chi siamo
- ✅ Banner cookie con consenso per Google Analytics e Meta Pixel
- ⚠️ "Preferiti": restano solo nel browser del cliente, voi non li vedete
- ⚠️ "Vendi la tua collezione" e "Contatti": aprono solo una bozza di email, non si salva niente
- ⚠️ Il vecchio modulo "vendi collezione" con la valutazione dalle foto è rotto
- ⏸ Bustine Rarionis, sbusto online e Pokédex: costruiti ma spenti
- ⚠️ Pagina "duplicati eBay" del 15/10: è ancora raggiungibile da chiunque
- ⚠️ Vecchio pannello admin dentro il negozio (`#gestione`), doppione del gestionale
- ⚠️ Vecchio sito (sotto /legacy):
  - vecchie pagine di carte e box
  - editor Studio
  - blog Pokenews
  - vecchie giacenze con link e vecchi ordini (database Neon)
- ⚠️ Nei testi legali mancano i dati del venditore

## 2. Gestionale (/control, entra solo il titolare)

- ✅ **Panoramica**: contatori, "Magazzino da controllare", "+ Nuova carta"
- ✅ **Magazzino**:
  - filtri: foto, costo o posizione mancanti, lingua, origine
  - export CSV
  - modifica di costo e posizione su più carte insieme
  - scheda carta:
    - dati privati: SKU, posizione, costo, note
    - copie
    - foto
    - pubblica o nascondi sul sito
    - pubblica su eBay
    - ritira la carta esaurita
    - storico
- ✅ **Acquisti e lotti**:
  - lotti per socio (Jin & Rob, Marco, Rarionis SNC)
  - sottolotti, unione di lotti, divisione del costo
  - vendite manuali
  - canale per ogni carta (CardTrader o eBay)
  - collegamento agli annunci CardTrader
  - "Versioni da confermare"
  - pannelli: vendite, carte senza annuncio, giacenze da verificare, multicanale
- ✅ **Scatta e riconosci** (caricamento carte da foto):
  - foto fronte e retro
  - lettura del testo dalla foto
  - riconoscimento con OpenAI, facoltativo, fino a 200 al giorno
  - immagine HD da TCGdex
  - bozze salvate
- ✅ **Scheda di vendita**:
  - condizione e stampa
  - confronto prezzi (Cardmarket, CardTrader Zero, eBay)
  - testi in italiano e inglese
  - pubblicazione sul sito, su eBay, su CardTrader o su tutti
  - "Aggiungi alla giacenza" per una carta già caricata
- ✅ **Ordini sito**: ultimi 200, filtri, dettaglio, export, stampa
- ✅ **Giacenze clienti**: clienti con carte in custodia, scadenze, filtro "entro 14 giorni", export. Oggi è l'unica lista clienti nel gestionale.
- ✅ **Collegamenti**:
  - eBay: sincronizzazione e correzioni
  - CardTrader: token, notifiche, vendite, controllo giacenze, migrazione da eBay, catalogo
  - Cardmarket, chiave OpenAI, archivio foto
- ✅ Pagine nascoste, raggiungibili solo da link:
  - **Importa carte** da Excel o CSV, con anteprima e conferma
  - **Schede e testi** in italiano e inglese, 25 carte alla volta
  - **Regole prezzi**: ricarico, commissioni, margine e prezzo minimo
  - **Verifica carte**
  - **Catalogo CardTrader**
- ⏸ Sezioni spente (c'è il codice, ma riportano alla Panoramica):
  - **Spedizioni**: lista di prelievo e tracking per sito ed eBay
  - **Analisi** incassi e margini
  - **Bustine**: composizione delle bustine
  - **Bustine CardTrader**: 231 Pikachu 30th
  - **Registro attività**
  - **Foto in blocco**: fino a 200
  - **Categorie eBay**
- ⚠️ Il cambio dei ruoli utenti è impossibile dal gestionale (dopo il trasloco da Sites)
- ⚠️ Gli ordini eBay non si importano né si spediscono dal gestionale
- ⚠️ Il vecchio "Confronto CardTrader Zero" interno non trova concorrenti (CardTrader non manda più il dato "in vacanza")
- ⚠️ Riepilogo lotti per email alle 6:00 e alle 18:00: è pronto ma non lo manda più nessuno

## 3. Lavori automatici del negozio

- ✅ Ogni 2 ore (ai :40 delle ore UTC dispari):
  - vendite CardTrader → giacenze di sito ed eBay (fino a 60 carte)
  - controllo dei pagamenti Stripe
  - pulizia delle prenotazioni non pagate
  - avvisi di scadenza della giacenza 7 giorni prima
  - un passo della sincronizzazione eBay
  - regola "CardTrader comanda"
  - vendite e prezzi dei lotti
- ✅ Ogni mattina alle 7 (Vercel): recupero dei vecchi pagamenti, promemoria delle vecchie giacenze, email in coda, completamento della sincronizzazione eBay
- ✅ Notifiche in tempo reale da CardTrader, eBay e Stripe
- ✅ Elenco delle carte per le stories del mattino (15–500 €) e delle vendite per le serali, letto dalla Regia
- ⚠️ La sincronizzazione eBay legge solo 4 annunci per giro: è lenta

## 4. Report CardTrader Zero

Oggi lo fa girare Claude nella chat RARIONIS, non il programma.

- ✅ 4 volte al giorno: alle 5:30, 11:30, 16:30 e 21:00
- ✅ Confronta il tuo prezzo con gli altri venditori Zero, sulla stessa versione esatta della carta
- ✅ Colori:
  - 🔴 rosso: più caro
  - 🟢 verde: primo, di 0,02 € al massimo
  - 🔵 blu: primo di più di 0,02 €, e c'è "quanto puoi alzare"
  - 🟡 giallo: pari
  - ⚪ grigio: nessun altro venditore Zero
  - rosso scuro: Cardmarket più basso, per le carte da 1 € in su
- ✅ Excel, PDF ed email alla casella del negozio
- ✅ "Metti tutto in verde": oggi lo chiedi in chat, Claude cambia i prezzi e li verifica uno per uno, con lo storico per tornare indietro (24 file dal 26/11)
- ⚠️ Chi cambia i prezzi fuori dagli script? 277 il 3/12, 339 il 5/12: ancora da chiarire

## 5. CardRadar (cosa pubblicano i concorrenti)

- ✅ Segue 32 profili Instagram: negozi italiani, creator, account ufficiali Pokémon, PSA, TCGplayer e Cardmarket
- ✅ Controlla da solo alle 12 e alle 20 (in estate alle 13 e alle 21) e archivia foto e video: 6.029 file, 16,5 GB
- ✅ Bacheca "Cosa stanno pubblicando": filtri, "Interessante", "Scarta"
- ✅ "Crea la tua versione": prepara un'immagine o un carosello da scaricare, non pubblica niente
- ✅ Avvisi Telegram se qualcosa non va
- ⚠️ Usa un servizio a pagamento, FlashAPI (piano da 9,90 $/mese nel codice: da verificare se è attivo)
- ⚠️ C'è ancora un vecchio controllo su GitHub da spegnere

## 6. Social Rarionis (oggi dentro la Regia di Creative Mess)

- ✅ **Stories del mattino**:
  - 10 carte da 15 a 500 €, prese da CardTrader
  - avviso alle 7, tu approvi, escono alle 10
  - le carte vendute o cambiate vengono escluse, le altre escono
- ✅ **Stories della sera**:
  - le 7 vendite migliori del giorno più 3 carte da 150 a 400 €
  - avviso alle 19, escono alle 20
- ✅ **Stories ritiro carte** alle 16: approvi 7 immagini una volta al mese
- ✅ **Stories live Tilt**, su richiesta
- ⚠️ **Stories sbusto** (30th Anniversary): non è chiaro se girano ancora
- ✅ **Post del feed**:
  - 3 a settimana: mercoledì, venerdì e domenica
  - bozze settimanali dello Studio Rarionis (Claude): grafiche in stile "pop energie", notizie da PokeBeach e da fonti ufficiali
  - tu approvi, escono da soli
- ✅ Approvazione per versione esatta, richiesta di modifica per singola slide, tasti "Cancella" ed "Elimina" nel calendario
- ✅ Statistiche di @rarionis
- ✅ Osservatorio Pokémon: un report ogni 3 giorni su Telegram, e puoi fargli domande
- ✅ Promemoria Telegram delle 12 ("valuta storia con link")
- ✅ News Pokémon ogni giorno alle 12:41 sul Telegram di Rarionis (Claude)
- ⏸ Campagne Meta a pagamento: 2 bozze mai partite, 100 € in tutto
- ⏸ Reel Rarionis: mai prodotto un video
- ⚠️ La storia settimanale Pokumon è ferma dal 3/12: il loro sito è bloccato dalla rete cloud
- ⚠️ Tutto questo usa connessioni condivise con gli altri clienti dell'agenzia:
  - Canva: tutti i modelli Rarionis sono nell'account di Creative Mess
  - l'app Meta e l'account pubblicitario di Creative Mess
  - il bot Telegram
  - il budget per l'intelligenza artificiale
  - i limiti giornalieri del database della Regia: il 26/11 le serali si sono perse per questo
- ⚠️ La Regia usa gli account del negozio Rarionis per il proprio accesso: se si sposta Rarionis, va sistemato anche questo

## 7. Automazioni fuori dai programmi

- ✅ **Follow/unfollow Instagram**: gira sul tuo Mac (50 al giorno); il codice non è nei repository
- ✅ **Bot "News Pokémon"** alle 9:03 e alle 19:03: è un sistema esterno; il codice non è nei repository
- ✅ **Studio Rarionis**: Claude prepara le bozze dei post il lunedì, con recuperi da lunedì a giovedì

## 8. Servizi collegati

- CardTrader
- eBay
- Cardmarket (solo il listino pubblico: l'accesso completo non è collegato)
- TCGdex
- Stripe
- OpenAI
- Gmail (per le email)
- Google Analytics e Meta Pixel
- FlashAPI (CardRadar)
- Canva
- Instagram/Meta
- Telegram
- Cloudflare
- Vercel
- Neon (database del vecchio sito)
- BRT: il tracking si scrive a mano

## 9. Clienti: cosa c'è e cosa manca

C'è:

- account con nome, email e telefono
- indirizzi
- ordini del sito
- giacenze con scadenze
- richieste di spedizione
- notifiche
- nome e indirizzo degli acquirenti eBay (senza email)
- i vecchi dati di Stripe, giacenze e coupon (Neon)

Manca:

- una scheda unica del cliente (sito + eBay + CardTrader; gli acquirenti CardTrader oggi non sono salvati)
- lista dei desideri salvata, e avviso "è tornata disponibile"
- note, etichette e gruppi di clienti
- consenso newsletter ed email ai clienti (oggi il negozio non ne manda)
- messaggi ricevuti salvati (contatti, "vendi la tua collezione")
- pre-ordini e liste d'attesa
- coupon e fedeltà nel negozio nuovo
- statistiche sul valore dei clienti
- cancellazione ed export dei dati del cliente (privacy)

## 10. Cose nuove da valutare (le proposte di prima)

Da decidere una per una, dopo la copia:

- scheda cliente unica, con lo storico di tutti i canali
- lista dei desideri con avviso automatico quando la carta entra in magazzino
- gruppi di clienti: VIP, inattivi, nuovi
- messaggi e promozioni
- pre-ordini
- coupon e fedeltà
- "Metti tutto in verde" come tasto nel programma, con conferma, invece che in chat
- report CardTrader dentro il programma, senza Claude
- CardRadar come sezione del programma
- spedizioni, analisi e registro riaccesi e sistemati
- un solo pannello di gestione (via il doppione `#gestione`)
