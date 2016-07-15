
I database sono collezioni di dati, tra loro correlati, utilizzati per rappresentare una porzione del mondo reale. 
<br>Sono strutturati in modo tale da consentire la gestione dei dati stessi in termini di inserimento, aggiornamento e della ricerca delle informazioni. <br>
Il database ci è stato fornito da MCM in modo che noi potessimo modificarlo a piacimento.
<br>I dati sono stati creati secondo le specifiche. 
Il database fornirà al banco tutte le informazioni necessarie per portarlo a conoscenza dei vari pezzi.

### Creazione del database 

* Il database è stato creato secondo le specifiche utilizzando RoboMongo come test.
  Le Query al database sono state create in modo tale da aiutare alla costruzione della web app; sono state utilizzate     post, put , get, delete.
* Le chiamate sono state testate sia per ogni collezione che per ogni documento.

### Connessione all'API

* Per creare l'API per la web app sono stati utilizzati il pacchetto [express.js](http://expressjs.com/it/) per le route di connessione e il pacchetto [mongoose.js](http://mongoosejs.com/) per le Query al Database.
* Le connessioni interne alla API sono state effettuate con [requestify.js](http://ranm8.github.io/requestify/)
* Per connettersi è necessario indicare IP_DB, PORTA_DB, PORTA_API nel file config.txt

>_V è un campo che il DB crea in automatico, ma non viene utilizzato

>Il Database è stato caricato su DropBox nella cartella DB.


 