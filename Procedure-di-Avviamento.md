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
* Eseguire tramite cmd spostandosi nella sua directory e digitare nodemon
* Seguire istruzioni del prompt

## Database

* Il Database si trova su un server fornitoci da MCM per questo scopo. 
* Per connettersi ad esso l'IP è 128.1.164.7 e la porta è la 27017. 
* Dovrebbe essere sempre attivo. Se così non fosse chiedere a chi di dovere di accenderlo.


