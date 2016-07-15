Questo **_Automa_** si basa sulla Macchina di Mealy, la sua realizzazione fisica consiste in una rete per il calcolo delle uscite e dello stato futuro a partire da ingressi (I) e stato presente (S). Per ogni stato si descrivono le
_TRANSIZIONI_ da e per esso, si indicano gli _INGRESSI_ del circuito e si indicano le _USCITE_ del circuito.

Il nostro automa può trovarsi in 5 differenti _**stati**_:
* **S0** = Ready
* **S1** = Wait Ack
* **S2** = Wait Exec
* **S3** = Wait Ready
* **S4** = Error

I possibili _**input**_ che può ricevere sono 7:
* **I0** = Request
* **I1** = Ack
* **I2** = Nack
* **I3** = Exec
* **I4** = Error
* **I5** = Ready
* **I6** = Tout

Gli _**output**_ possiblili sono solo 2:
* **PubblicaStato**
* **RN** = Richiesta negata


>Il Diagramma vs1.5 e le versioni precedenti spiegano il funzionamento di questo automa, sono state create su draw.io e caricate su DropBox.