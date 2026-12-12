# Villa Leone 2.0 — Master plan
Versione 1.0 — 12 dicembre 2026

## Obiettivo e vincoli concordati
- Rinnovare leoneholidayhouse.com per la stagione 2027: posizionamento Mediterranean Luxury, prenotazioni dirette e gestione autonoma.
- Zero nuovi abbonamenti mensili/annuali; preferire software proprietario, open source e quote gratuite. Nessun servizio a pagamento o rinnovo aggiuntivo senza approvazione esplicita. Eventuali spese una tantum solo dopo approvazione. Rinnovo del dominio esistente, commissioni di pagamento e consumi non eliminabili restano separati.
- Sviluppo progressivo senza scadenze imposte: completare e verificare una fase prima di passare alla successiva.
- Conservare ciò che funziona. Non modificare la produzione prima di test e approvazione; backup e rollback obbligatori.
- Marchio distinto da Dimore Alfieri; componenti eventualmente riutilizzabili, con dati, configurazioni e accessi separati.
- Nessun segreto, URL iCal privato, dato ospite o credenziale nel repository pubblico, neppure nei documenti. Valutare repository privato per backend e gestionale.

## Baseline verificata
Sito statico HTML/CSS/JS; FullCalendar e Worker Cloudflare esterno; preventivi e richieste WhatsApp; modulo Formspree; chatbot FAQ a parole chiave; italiano/inglese. Immagini WebP e lazy loading già presenti.
Il proprietario conferma che il sito legge Airbnb via iCal e che i blocchi privati inseriti su Airbnb e le prenotazioni Booking importate su Airbnb si propagano al sito. Non sostituire questa integrazione prima di verificare la nuova.
Il codice Worker, DNS, hosting effettivo, account e configurazione del modulo contatti non sono ancora verificati.

## Decisioni e architettura
| ID | Decisione | Stato |
| --- | --- | --- |
| D01 | Dominio esistente e brand Villa Leone; capienza commerciale prevista 6, da verificare rispetto a quella autorizzata | concordato |
| D02 | Gmail dedicato gratuito come unico indirizzo pubblico e unica casella operativa; dominio email personalizzato facoltativo e rinviato | decisione aggiornata |
| D03 | Mantenere Cloudflare Worker e calendario esistenti sino a verifica e collaudo | concordato |
| D04 | Evolvere a importazione diretta dei due feed iCal Airbnb e Booking; unire intervalli occupati | concordato |
| D05 | Esportare solo i blocchi/prenotazioni private dal gestionale, con feed riservato da importare nei portali se supportato | obiettivo da verificare |
| D06 | Nessuna prenotazione istantanea garantita via iCal; conferma manuale e verifica portali prima di impegnare date | requisito di sicurezza operativa |
| D07 | GitHub, TypeScript, Astro, Cloudflare Pages/Workers/D1, eventualmente R2; valutare quote e alternative prima dell'adozione | proposta tecnica |
| D08 | Email transazionali tramite Gmail API con autorizzazione appropriata o altro servizio gratuito compatibile con il mittente pubblico, entro quote; AI free con fallback FAQ; nessun addebito automatico | proposta tecnica |

## Fase 1 — Digital Foundation
- [x] Audit preliminare repository e definizione strategia.
- [x] Definizione flusso calendario e vincoli di costo.
- [x] Branch di sviluppo separato da main e master plan.
- [x] Creare account Google dedicato (Gmail gratuito; creazione confermata dal proprietario).
- [ ] Impostare passkey/2FA, recupero e deleghe individuali.
- [x] Verificare connessione Gmail dedicata tramite lettura del profilo.
- [x] Creare e verificare 10 etichette Gmail con colori: Prenotazioni dirette, Airbnb, Booking.com, Richieste preventivi, Comunicazioni ospiti, Pagamenti, Amministrazione, Fornitori e manutenzione, Marketing, Infrastruttura e sicurezza.
- [ ] Configurare e collaudare filtri automatici Gmail dopo verifica dei mittenti e dell'unico indirizzo pubblico; non archiviare automaticamente le richieste.
- [ ] Inventariare proprietà e accessi: registrar, DNS, hosting, Cloudflare Worker, GitHub, Formspree, Airbnb, Booking, Google Business, Search Console, analytics, social e WhatsApp Business; conservare inventario sensibile fuori da GitHub.
- [ ] Backup della produzione, tag/release e verifica di ripristino; verificare configurazione dei deploy di anteprima.
- [ ] Verificare ricezione e invio dalla casella Gmail dedicata, configurare firma professionale e delega individuale per operatore ove disponibile, senza condividere credenziali; mantenere vecchio recapito durante transizione. Usare Gmail come unico indirizzo pubblico. Aggiornare sito e servizi al rilascio concordato. Nessuna modifica MX o routing email necessaria; eventuale indirizzo con dominio personalizzato rimane opzionale, fuori dallo scope attuale.
- [ ] Organizzare Drive, calendario operativo, Google Business Profile e Search Console; accessi individuali senza password condivise.
Criterio di uscita: proprietà/accessi documentati in area privata, posta verificata in entrambe le direzioni, backup ripristinabile, nessuna interruzione del sito e nessun nuovo abbonamento.

## Fase 2 — Engineering
- [ ] Recuperare codice Worker e configurazione runtime in modo sicuro; analizzare anche i componenti riutilizzabili di Alfieri.
- [ ] Consolidare configurazione della struttura (nome, capienza, camere, timezone Europe/Rome, EUR, servizi, condizioni).
- [ ] Correggere tariffe per singola notte e soggiorni interstagionali, validazione ospiti/date, limiti e gestione checkout esclusivo; verificare cambi ora legale e date passate. Tariffe esistenti da preservare fino a conferma commerciale.
- [ ] Rendere sicuro il rendering degli input e la validazione server-side; rimuovere duplicazioni JS e sistemare gestione errori.
- [ ] Correggere traduzioni e accessibilità, preload immagini, pulizia asset e .gitignore.
- [ ] Struttura modulare, documentazione API, migrazioni database, test unitari/integrati/e2e, preview separata, CI e rollback. Tenere segreti nelle variabili protette.
Criterio di uscita: test regressione verdi; preventivi corretti anche tra mesi; interfaccia mobile e gestione errori verificate.

## Fase 3 — Luxury Website
- [ ] Design Mediterranean Luxury: monogramma V | L, avorio/sabbia/oliva/oro tenue/antracite; titoli serif, testo sans-serif; foto autentiche e video drone/piscina/interni se disponibili; animazioni discrete, reduced motion.
- [ ] Homepage con CTA prenotazione, villa e dotazioni, piscina/giardino, camere/interni, galleria, esperienze (solo servizi reali), guida Puglia, vino e olio, FAQ, contatti, condizioni.
- [ ] IT/EN con URL dedicati, hreflang, canonical, sitemap, robots, Open Graph, dati strutturati pertinenti. Recensioni autentiche e verificabili; CIN e informazioni legali.
- [ ] Eliminare popup invasivo, semplificare pulsanti flottanti, selezione date mobile a intervallo; ottimizzare immagini AVIF/WebP e performance.
- [ ] Analytics rispettosi privacy, Search Console, conversioni; target Lighthouse 95+ performance/accessibilità, 100 SEO/best practices (obiettivi, non misure).
Criterio di uscita: navigazione mobile/desktop e IT/EN testate; contenuti e fotografie approvati.

## Fase 4 — Leone Sync + Leone Booking
- [ ] Importare direttamente feed Airbnb e Booking lato server usando secret manager. Conservare snapshot separati per origine, normalizzare date e intervalli [check-in, check-out), unire occupazione senza contare due volte.
- [ ] Gestire annullamenti, duplicati, feed vuoti/malformati, indisponibilità e timeout; ultimo snapshot valido e timestamp per sorgente; se dati obsoleti sospendere conferma automatica e richiedere verifica.
- [ ] Cron con intervallo iniziale 5–15 minuti solo entro quote e limiti del provider; verificare ritardi di esportazione/importazione dei portali.
- [ ] Registrare blocchi privati e generare feed proprietario autenticato con token riservato; esportare solo blocchi locali, mai ripubblicare quelli importati. Verificare circoli e blocchi persistenti: i portali possono riesportare eventi importati e iCal non identifica sempre origine reale.
- [ ] Testare prima in ambiente controllato, confrontare con calendario attuale, verificare prenotazione/cancellazione/blocco privato su ogni canale; mantenere attuale flusso manuale finché nuovo sistema non supera i test.
- [ ] Preventivo server-side per ogni notte, extra ospiti, soggiorno minimo, stagioni, promozioni e servizi approvati; scadenza preventivo, validazione e richiesta WhatsApp/email.
- [ ] Conferma manuale dopo verifica incrociata; eventuale acconto tramite bonifico o pagamento esterno opzionale, solo con approvazione dei costi. Blocchi locali atomici non garantiscono blocchi immediati sulle OTA.
Criterio di uscita: nessuna falsa disponibilità nei test; aggiornamenti, cancellazioni, duplicati e ritardi gestiti; conferma manuale documentata.

## Fase 5 — Leone Manager, Mail, Analytics, Monitor
- [ ] Dashboard privata: calendario, prenotazioni, CRM minimo, tariffe, richieste, ricavi/commissioni, occupazione, housekeeping, manutenzione, inventario, servizi, CMS.
- [ ] Modello dati: properties, rates, guests, reservations, payments (solo riferimenti), availability, messages, audit logs. Controllo accessi per struttura, MFA, backup e test restore, esportazione dati, retention, privacy e audit.
- [ ] Email IT/EN con logo: ricezione richiesta, conferma, pre-arrivo, check-in, durante soggiorno, check-out, ringraziamento e recensione. Invio idempotente, log, retry e fallback manuale.
- [ ] Monitoraggio sito/API/feed, ultimo sync e alert gratuiti verso account dedicato; quote e soglie, fallback in caso di esaurimento.
- [ ] Turnstile/rate limiting, validazione, segreti, protezione admin, informative, condizioni, cancellazioni, consenso tracciamento dove necessario.
Criterio di uscita: operazioni essenziali gestibili senza cambiare codice; nessun accesso non autorizzato; backup verificato; email e alert testati.

## Fase 6 — Leone AI + Leone Guest
- [ ] Concierge IT/EN, eventualmente altre lingue; informazioni verificate, strumenti di disponibilità e preventivo, richieste servizi e contatto umano. AI free solo entro quota con fallback FAQ; nessun prezzo inventato, nessuna conferma autonoma, nessuna divulgazione dati ospite. Voce solo se realmente gratuita e approvata.
- [ ] Portale ospiti mobile/PWA: guide villa/piscina, Wi-Fi, accesso sicuro con link a scadenza, check-in/out, guida territorio, esperienze, contatto host; QR per contenuti non riservati.
- [ ] Test integrati e rilascio dopo approvazione; misurare conversioni e affidabilità. Valutare riuso per Alfieri senza accoppiare dati o calendari.

## Regola di lavoro
Prima di ogni fase: definire scope, costi e criteri di verifica. Dopo ogni modifica: commit piccolo, test, aggiornamento di questo documento e log delle decisioni. Non segnare completato senza evidenza. Le proposte non approvate restano opzionali. Controllare i piani gratuiti e le integrazioni ufficiali prima dell'attivazione; iCal non è un channel manager con API in tempo reale.

## Registro
- 2026-12-12: audit preliminare, vincolo zero nuovi abbonamenti, mantenimento produzione, scelta import diretto Airbnb + Booking ed esportazione dei soli blocchi privati come evoluzione. Avvio fase Digital Foundation.

- 2026-12-12: creazione Gmail dedicato confermata dal proprietario. Sicurezza e collegamento del nuovo account ancora da verificare; indirizzo operativo non pubblicato nel repository.

- 2026-12-12: collegamento Gmail dedicato verificato tramite profilo dell'account; configurazione di sicurezza ancora da confermare.

- 2026-12-12: create e verificate 10 etichette Gmail e relativi colori. Filtri automatici e sicurezza account ancora da configurare.

- 2026-12-12: il proprietario richiede un solo indirizzo email pubblico e una sola casella operativa, per semplificare l'esperienza ospiti e il lavoro dell'operatore. Proposto info@leoneholidayhouse.com; gli altri alias sono esclusi. Attivazione e invio autenticato da verificare prima della pubblicazione.

- 2026-12-12: accettato Gmail dedicato come unico indirizzo pubblico e operativo; il dominio personalizzato per la posta viene rinviato, senza modifiche DNS/MX. Restano da verificare firma, delega, sicurezza, invio/ricezione e integrazione applicativa.
