## Raspberry

* Andare in rete ed eseguire \\\stage3\Software\putty\putty.exe

* Accedere con  
user: pi  
pass: pippo4520

* Eseguire il comando:  
cd RPiServer 
_(premere TAB per l'autocompletamento)_


* Eseguire il comando:  
sudo java -jar RPiServer.jar -debug

## Server FMS

* Andare nella cartella dell'ultima versione del file Server.js 
* Creare se necessario il file ipporta.txt e riempirlo opportunamente oppure controllare la sua veridicità
* Riportare il file server dell'ultima versione in locale
* Eseguire tramite cmd spostandosi nella sua directory e digitare [nodemon](http://nodemon.io/), uno spazio e app.js
* Selezionare le operazioni desiderate dall'interfaccia

## Database

Una copia dello stato del DB aggiornata al 24/06/2016  
Per caricarla sul proprio Database di MongoDB è necessario utilizzare mongorestore, comando cmd già integrato in MongoDB
Una guida molto utile a riguardo la si può trovare a [questo link](http://www.thegeekstuff.com/2013/09/mongodump-mongorestore/?utm_source=feedburner&utm_medium=feed&utm_campaign=Feed%3A+TheGeekStuff+(The+Geek+Stuff)),  
mentre per saperne di più riguardo mongorestore cliccare [qui](https://docs.mongodb.com/manual/reference/program/mongorestore/)


