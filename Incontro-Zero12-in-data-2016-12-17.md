1)	Alexa o Siri?

	Alexa
	
	
2)	Come distinguere l'ospite?

	Non c'è bisogno di distinguere l'ospite, vengono trattati tutti allo stesso modo.
	
	
3)	Nessun accesso al database e al calendario di Zero12


4)	Accoglienza

	O) L'ospite arriva: preme il pulsante per attivare l'assistente.
	A) "Benvenuto in Zero12, con chi sto parlando?"
	O) "Sono x dell'azienda y per incontrare z" [in caso di risposta parziale l'assistente pone le domande rimanenti]
	A) "Avviso z. Desidera un caffè?"
	
	Tenere traccia degli utenti e delle loro abitudini.
Ad esempio, se aveva già preso un caffè allora l'assistente potrebbe dire: "Desidera un caffè come la scorsa volta?"; oppure se di solito viene ad incontrare Tizio l'assistente non chiede chi vuole incontrare ma se è qui di nuovo per incontrare Tizio. 
	
	Far dire cose intelligenti all'assistente per intrattenere il cliente.
	("Sa quante ossa ha un essere umano?" cit.)
	(ha menzionato swarm)
	

5)	Gestione delle notifiche

	Le notifiche potrebbero variare da azienda ad azienda.
	Siano a e b due aziende tale che a>b, allora:
	- per b si potrebbe inviare un semplice messaggio;
	- per a si potrebbe inviare un messaggio e una notifica.
	

6)	Messaggio su Slack

	Mittente: Assistente virtuale
	Chi è in visita?
	Chi sta cercando?
	A quale azienda appartiene il cliente?
	Vuole un caffè? (Così da sapere se l'interlocutore deve prendere o meno la chiavetta della macchinetta del caffè)
	In generale usare la fantasia per le funzioni aggiuntive (tipo quella del caffè)
	Se un cliente non sta cercando una particolare persona allora il messaggio finisce nel "generale".

	
	
7)	E se l'interlocutore è impegnato?

	Nulla di particolare.
	Se il cliente richiama l'assistente virtuale allora potrebbe rispondere, dopo che il cliente stesso si è ripresentato, con un "Risollecito la richiesta.". In seguito potrebbe provare a mandare il messaggio nel canale generale di slack chiedendo se qualcun'altro è disponibile per fare l'accoglienza
	
	
8)	Come ordinare i clienti?

	Il primo che arriva meglio alloggia.
	

9)	Come concludere la conversazione?

	- Bottone di chiusura sull'interfaccia
	- Dopo un tot di tempo
	
	
10)	Se più clienti richiedono la stessa persona

	- O sono della stessa azienda e quindi meglio presentarsi con un frase del tipo "siamo x,y,z dell'azienda w".
	- Se due aziende cercano Francesco, allora Francesco chiede a Caio se può accogliere uno dei due.
	- In generale gestire come caso normale, mandare la notifica in modo che nel caso ci siano altre persone l'interessato possa finire in fretta e andare ad accogliere oppure mandare qualcun'altro
	
	
11)	Disabilità

	Non ne teniamo conto al momento.
	
	
12)	Dispositivi

	Applicazione web che giri su PC, Mac o tablet.

	(Ci si potrebbe organizzare con gli altri gruppi affinchè uno sviluppi su PC, un altro su Mac e così via).
	
	
13)	Qualche GIF per animare l'assistente.
	Per fare in modo che si veda che sta lavorando e non sembri che si sia bloccato


14)	Ci vengono forniti degli account Amazon in base alle nostre esigenze.


15)	Obblighi/requisiti minimi:

	a) Interfaccia web
	b) Interazione cliente-assistente
	c) Un minimo di apprendimento da parte dell'assistente
	d) possibilità per admin di definire comandi (se l'ospite è dell'azienda x allora fai questo, se è nuovo fai quest'altro, ecc.)
	
	
16)	Database da usare

	Qual è meglio? Dipende dalle tecnologie usate. In genere l'unico motivo per usare MongoDB potrebbe essere la scelta dell'architettura con server, ma anche in quel caso si può utilizzare DynamoDB. In ogni caso è consigliato l'utilizzo della lambda function per architettura serverless.

17) Altri gruppi

	Non forzato ma consigliato il confronto con altri gruppi.

18) Apprendimento

	Sarebbe carino salvare le intere conversazioni. In ogni caso le informazioni che volgiamo assolutamente sono:
	* chi è l'interlocutore
	* da che azienda viene
	* con chi parla e quanto spesso lo fa