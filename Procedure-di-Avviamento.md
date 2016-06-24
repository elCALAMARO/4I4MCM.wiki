## Raspberry

* Andare in rete ed eseguire //stage3/Software/putty/putty.exe

* Accedere con
user: pi
pass: pippo4520

* Eseguire i comadi
cd RPIServer
sudo java -jar RPIServer.jar -debug

## Server FMS

* Andare nella cartella del file Server js l'ultima versione
* Creare se necessario il file ipporta.txt e riempirlo opportunamente oppure controllare la sua veridicità
* Riportare il file server dell'ultima versione in locale
* Eseguire tramite cmd spostandosi nella sua directory e digitare nodemon[server]
* Seguire istruzioni del prompt

## Database

* Il Database si trova su un server fornitoci da MCM per questo scopo. 
* Per connettersi ad esso l'IP è 128.1.164.7 e la porta è la 27017. 
* Dovrebbe essere sempre attivo. Se così non fosse chiedere a chi di dovere di accenderlo.


