Il severFMS al giorno 15/07 sono quattro moduli JS, di cui uno si occupa di gestire gli stati della macchina, uno i comandi della navetta ed uno contiene il ciclo di controllo, che al lancio si connettono ad un ip e porta inseriti da file di config che rappresentano il server Raspberry;
Dopo di che prosegue ad attendere l'avvio del ciclo presente sotto la voce "Default" dell'interfaccia oppure i comandi da console inviati dall'utente secondo la sintassi abbreviata, con i parametri separati da virgole come da specifica (es. "MP,5,7"), i comandi sono CASE UNSENSITIVE.
All'invio di una richiesta il server attende una risposta da PI per diversi intervalli di tempo basati sullo stato del pacchetto: se non arriva niente il server considera la richiesta fallita e scaturisce un errore non bloccante;
se invece il pacchetto risposta arriva il severFMS lo analizza e lo stampa a console.

**InterpretaComandi** serverFMS ne analizza la correttezza e procede a tradurlo in un comando conforme al pacchetto Raspberry, in caso di errore il serverFMS non invia il pacchetto e invita a riprovare.

**[Gestore Eventi](https://github.com/elCALAMARO/4I4MCM/wiki/Gestore-Eventi)** un logger che attende l'occorrenza di eventi segnalati dal programmatore e scrive su file data, categoria e informazioni dell'evento registrato, VEDI DOC GESTIONEEVENTI.

**File di configurazione** un file di testo chiamato "config.txt" organizzato su più linee dall'ordine irrilevante, su cui:
* La linea che indica l'indirizzo ip sarà uguale a: "IP_SERVER=[ip]" laddove [ip] è lo standard ipv4 separato da punti;
* la linea che indica la porta sarà uguale a: "PORTA_SERVER=[porta]" laddove [porta] è un Integer;
* La linea che indica l'indirizzo ip del DB sarà uguale a: "IP_DB=[ip]" laddove [ip] è lo standard ipv4 separato da punti;
* la linea che indica la porta del DB sarà uguale a: "PORTA_DB=[porta]" laddove [porta] è un Integer;
* la linea che indica la porta dell'API sarà uguale a: "PORTA_API=[porta]" laddove [porta] è un Integer;
* I Commenti saranno inziati da '#' e non considerati, per scopi di documentazione;
* Le linee dalla sintassi sbagliata non saranno considerate dal sistema;

le linee non di commento NON CONTENGONO SPAZI.
***


## Changelog
* 1.0 --> Il server si interfaccia a raspberry, manda una stringa grezza, stampa le risposte.
* 1.1 --> Il server interpreta i comandi ricevuti e gestisce gli errori.
* 1.2 --> Il server logga ogni sua attività in un file separato.
* 1.2.1 --> Ip e porta inseriti manualmente.
* 1.2.2 --> La connessione con raspberry viene ristabilita automaticamente in caso di crash del secondo.
* 1.2.3 --> Ip e porta inseriti da file config.
* 1.2.4 --> Il client considera timeout su ogni fase di ritorno del pacchetto(ACK,EXEC,READY).
* 1.2.5 --> Il file di configurazione ora supporta il multilinea e ignora i commenti con il carattere '#' ad inizio linea.
* 1.3 --> L'interfaccia è stata migliorata, è stata aggiunta l'API al database ed è stato implementato un ciclo minimo di prova
* 1.3.1 --> Ulteriori migliorie all'interfaccia, modifiche al logger e al file di configurazione. Ora il client non permette più di una connessione dallo stesso client e i comandi restituiscono dei valori.
* 1.3.4 --> 
 * Pulizia interfaccia (rimozione console.log() inutili).  
 * Il menu dell'interfaccia è ora utilizzabile solo dopo l'arrivo di un pacchetto READY.  
 * Modifica funzione modifica_database in modo che accetti i parametri url e put, in modo che sia richiamabile                                     per fare aggiornamenti di pezzi o posti.  
 * Il database ora viene aggiornato soltanto dopo l'arrivo del relativo exec.  
 * Il cicloNominale1 è ora completamente funzionante, la gestione degli errori dipende tuttavia dalle implementazioni  iniziali delle API e dei comandi.  
 * Corretto orario scritto nel file di log (adesso mostra l'ora locale).  
 * Aggiunte alcune voci nel menu per tornare indietro da diverse sottosezioni.  
* 1.3.5 --> Integrato codice macchina a stati con modulo separato (Automa_Modulo). 
* 1.3.6 --> 
 * Separati comandi navetta in un modulo separato (Modulo_Comandi)                                 
 * L'automa è ora gestito e richiamato solo da Modulo_Comandi
* 1.3.7 --> 
 * Implementato il comando OttieniDati nel Modulo_Comandi                                 
 * Ora salva i dati ricevuti dal codice QR nel database. 
* 1.3.8 --> 
 * Implementato il modulo Ciclo_Controllo contenente il ciclo con il comportamento finale della macchina; sono presenti ancora alcuni problemi descritti nel file con i risultati dei test di ServerFMS v 1.3.8
 

