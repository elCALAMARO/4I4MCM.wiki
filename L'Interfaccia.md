##L'Interfaccia

* Visto che la console di comando del serverFMS verrà tenuta per tutta la durata del progetto si è preferito creare un'interfaccia più user-friendly.
* L'interfaccia sfrutta il pacchetto [inquirer](https://github.com/SBoudrias/Inquirer.js/) e permette di suddividere i diversi test da console.
* Essa è suddivisa in vari punti che rappresentano il menù: 
 1. Test Comandi; 
 2. Test DB; 
 3. Test Cicli;
 4. Default;
 5. Esci

* In Test Comandi si possono inserire i comandi che desideri effettuare per poi tornare al menù principale o all'inserimento di un altro comando.
* Nel Test DB si può selezionare una collezione a scelta dentro le quali ci saranno le operazioni da eseguire, contente ognuna la possibilità di lavorare su un pezzo o più pezzi, o su un posto o più posti, in base alla scelta effettuata precedentemente.
* Nel Test Cicli si può selezionare un ciclo (per ora) ed eseguirlo oppure tornare al menù principale.
* Nel Test Exit si può uscire dalla console selezionando semplicemente 'Exit'. 


###I Test

Grazie all'interfaccia è possibile effettuare diversi test:

* Test sui comandi
* Test sulle Query
* Test sui cicli nominali
* Default (ciclo di controllo)