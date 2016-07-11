Questo automa si basa sulla Macchina di Mealy, la sua realizzazione fisica consiste in una rete per il calcolo delle uscite e dello stato futuro a partire da ingressi (I) e stato presente (S). Per ogni stato si descrivono le
TRANSIZIONI da e per esso, si indicano gli INGRESSI del circuito e si indicano le USCITE del circuito.

Il nostro automa può trovarsi in 5 differenti stati:
* **S0** = Ready
* **S1** = Wait Ack
* **S2** = Wait Exec
* **S3** = Wait Ready
* **S4** = Error

I possibili ingressi che può ricevere sono 7:
* **I0** = Request
* **I1** = Ack
* **I2** = Nack
* **I3** = Exec
* **I4** = Error
* **I5** = Ready
* **I6** = Tout

Gli output possiblili sono solo 2:
* **PubblicaStato**
* **RN** = Richiesta negata


Il Diagramma vs1.5 è stato creato su draw.io e spiega il funzionamento di questo automa.