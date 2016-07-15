Il Gestore Eventi è un logger che riceve in ingresso due parametri (inviati dal server):

## 1. CATEGORIA del messaggio
   Scritta in UpperCamelCase e può essere:

   * Connessione: Stato di connessione o di disconnessione
   * RichiestaRaspberry: Chiamate dal server al Raspberry (MuoviPezzo, MuoviNavetta, OttieniDati, OttieniPostoNavetta, Reset)
   * RispostaRaspberry: Messaggi inviati dal Raspberry al server (ack, nack, exec, err, ready)
   * Errore: Qualsiasi errore riscontrato nel programma, eccetto quelli di incorretta sintassi

Le categorie non sono forzate, nè controllate in alcun modo ma trattate come pure stringhe, così facendo sarà possibile creare nuove categorie col crescere del progetto, senza modificare codice.
In futuro la natura del messaggio influenzerà su che file esso andrà scritto.

## 2. MESSAGGIO
 Informazioni relative ad un evento (nome dell'evento, relativo ID ed eventuali parametri).

Come per la categoria queste sono regole che chi scrive deve rispettare, senza imposizioni da parte del codice.

## 3. SCRITTURA sul file
Questi dati ricevuti, attraverso l’evento ‘Logga’, verranno scritti in un file di testo (‘registro_attività.txt’) con l'aggiunta della data e dell'orario. All’interno del file i dati sono organizzati nel seguente modo:
         Data e orario   Categoria   Messaggio
<br>I campi sono separati dal carattere tabulatore.

***

La sintassi dell’emit dell’evento è:
`ee.emit(‘Logga’, categoria, messaggio);` //laddove categoria e messaggio sono stringhe.

Se il file non è presente esso verrà creato grazie al flag ‘a+’.

***

Chi vuole modificare o creare la logica di scrittura dovrà fare riferimento al file 'GestoreEventi', per la scrittura su file multipli sarà necessario modificare la variabile 'fileName' e gestire i conseguenti rischi.

Per chiamare Gestore Eventi basta fare:
<br>`require('./GestoreEventi1.2.js');`


>Il file GestioneEventi 1.2 è stato caricato su DropBox nella cartella DB.