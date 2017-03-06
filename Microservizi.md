# Descrizione microservizi
  non descrivere webhook, sono ad un livello diverso rispetto agli altri microservizi e non abbiamo progettato noi
  la loro interfaccia, ci siamo adattati a quella richiesta da api.ai
  
## Rules

### Descrizione

Il microservizio Rules si occupa della gestione delle direttive del sistema. Una direttiva è un'istruzione che
viene data da un amministratore al sistema, la quale permette di modificare il comportamento del sistema stesso
al verificarsi di certe condizioni. Tali condizioni possono essere legate alla persona che interagisce col sistema,
la sua azienda di provenienza, oppure alla persona dell'azienda che viene richiesta. Il sistema fornisce una serie 
di funzioni per modificare il suo comportamento, le quali indicano il modo in cui esso debba essere cambiato.
Una direttiva è costituita da:
una lista di target, che indica gli obbiettivi ai quali deve essere applicata la direttiva;
una istanza di funzione, la quale indica quale delle funzioni disponibili deve essere applicata e, nel caso
in cui tale funzione abbia dei parametri modificabili, con quali valori deve essere chiamata;
un nome, il quale permette agli amministratori di identificare le diverse direttive;
un id, il quale identifica univocamente la funzione all'interno del sistema;
una flag di abilitazione, la quale mi permette di abilitare e disabilitare l'applicazione della direttiva da parte del sistema.

### Endpoints 

ecco una lista degli endpoint forniti dal microservizio:

...

## Notifications

Il microservizio Notifications si occupa di mandare messaggi nei canali adeguati per notificare gli interessati
dell'arrivo di un'ospite in azienda. Fornisce le API per richiedere la lista dei possibili destinatari, e per 
mandare un messaggio un un determinato canale. La lista dei canali viene restituita come un'array di stringhe, 
ognuna delle quali rappresenta un canale. Il microservizio si occupa di interrogare le diverse liste fornite dalla 
piataforma di messaggistica scelta (nel caso di slack tali liste sono utenti, canali e gruppi privati) e di 
combinarle in un'unica lista.
Quando si vuole mandare un messaggio, il campo send_to di NotificationMessageEvent indica chi è il destinatario di
tale messaggio. msg invece contiene il messaggio vero e proprio, nel formato definito dalla piattaforma di messaggistica
su cui si appoggia il microservizio (nel caso di slack consultare la pagina https://api.slack.com/docs/message-buttons per
avere una descrizione di tale formato).

### Endpoints

...


## Virtual Assistant
Il microservizio Virtual Assistant fornisce le funzionalità di un assistente virtuale. Fa affidamento ad api.ai, e si occupa
di inoltrare le richieste ricevute a tale infrastruttura. Avvalendosi di un database, permette di utilizzare diversi 
agenti durante la stessa interazione, consentendo quindi di definire diverse "applicazioni". Le richieste fatte all'unico
endpoint di questo microservizio richiedono infatti di comunicare anche il nome dell'applicazione a cui è legata la 
richiesta. Questo permette di separare in diversi agenti di api.ai dialoghi legati a diverse funzionalità,  consentendo lo
sviluppo di diverse funzionalità da parte di sviluppatori diversi, e l'integrazione di eventuali funzionalità già
esistenti senza dover modificare direttamente gli agenti di api.ai. (utilizziamo database e non passiamo direttamente 
token agente per limitare le chiamate all'agente(sicurezza) e per avere completo controllo sul flusso del discorso, in modo
che non si possa interrogare un agente arbitrario ma solo quelli che noi abbiamo registrato nel database.).
Il microservizio si occupa anche di notificare, tramite l'utilizzo di aws sns, dell'avvenuta interazione da parte dell'utente,
permettendo così il salvataggio delle conversazioni in un database di supporto, il quale potrebbe essere utilizzato magari
per fini di apprendimento macchina.

(magari inserire flusso, che è:
  arriva richiesta -> interrogo database con nome applicazione e ottengo token agente -> interrogo api.ai
  utilizzando suddetto token e testo presente nella richiesta -> ottengo risposta -> la filtro per renderla 
  più facile da gestire (si deve adattare ad VAResponse, se ne occupa il metodo query di ApiAiVAAdapter) ->  pubblico sul topic sns adeguato (forse da spostare in api
  gateway, non so se è compito del microservizio mandare la notifica) -> mando risposta
  
)

### Endpoints

...


## Users (non è più auth, perchè si è visto che non sarebbe più stato un miscroservizio)
Il microservizio Users si occupa della gestione degli utenti del nostro sistema. Fornisce semplicemente delle API REST per 
modificare i dati relativi agli utenti del nostro sistema presenti in un DB (nel nostro caso gli utenti sono gli amministratori).
Viene integrato col servizio di speaker recognition dall'api gateway, per fornire la possibilità di effettuare il login
vocale nel sistema. 
