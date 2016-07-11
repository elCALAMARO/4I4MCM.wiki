Questo automa si basa sulla Macchina di Mealy, la sua realizzazione fisica consiste in una rete per il calcolo delle uscite e dello stato futuro a partire da ingressi (I) e stato presente (S).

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

Quando si trova in S0 significa che è pronto per l'esecuzione di un comando e invia una Request allo stato successivo S1, qui attende di ricevere un Ack, altrimenti entra in S4. Ricevuto l'ack si sposta in S2 dove attende Exec per passare in S3, altrimenti entra in S4. In S3 aspetta come input Ready per terminare l'operazione e tornare in S0. Lo stato S4 Torna in S0. 
Tutti gli stati, tranne S0, se ricevono in input Request nego la richiesta, invece se ricevono Ready tornano in S0. 

Il Diagramma vs1.5 è stato creato su draw.io