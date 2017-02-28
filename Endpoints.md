# ENDPOINT ESTERNI
## ----autenticazione-----

### zero12.it/auth/users
* GET per lista degli utenti
* POST per registrazione, nel corpo username, ?frase scelta?, vari dati che servono per salvare utente

### zero12.it/auth/users/:username
+ PUT per modifica, nel corpo json con nuovi dati
(tutti dati, nel caso ripetere dati esistenti perchè deve sovrascrivere)
+ DELETE per eliminare un utente
+ GET per ricevere dati relativi all'utente

### zero12.it/auth/web/:username
* POST per login, nel corpo json con dati necessari al login (pw?)

### zero12.it/auth/vocal/:username
* POST per login, nel corpo audio della frase

### zero12.it/auth/vocal/:username/enrollments
* POST per aggiungere enrollment della frase decisa, nel corpo file audio
* DELETE per resettare gli enrollements

## ----assistente virtuale----

### zero12.it/av
* POST con audio per interrogare assistente virtuale

### zero12.it/webhook
* POST per webhook

## ----direttive----

### zero12.it/impostazioni
* GET per ricevere la lista delle direttive
* POST per creare una nuova direttiva

### zero.it/impostazioni/:id
* PUT per modificare (vedi PUT sopra)
* GET per ricevere i dati relativi alla singola direttiva
* DELETE per eliminare la direttiva

### /zero12.it/impostazioni/query/nome/cognome/nome-azienda/persona-desiderata
* GET per ricevere le direttive che si applicano ad una determinata interazione/

### zero.it/impostazioni/functions/
* GET per ricevere la lista dei tipi di funzione
* POST per aggiungere un tipo di funzione

### zero.it/impostazioni/functions/:type
* GET per ricevere la "descrizione" della funzione
* PUT per modificare una funzione

# ENDPOINT INTERNI
## impostazioni

vedi endpoint esterni, sono tutti proxy

## notifiche

* GET per ricevere la lista dei possibili destinatari, nessun parametro in ingresso

* POST per notificare una determinata persona, in ingresso direttive, mittente, destinatario, messaggio da inviare

* forse GET per dati necessari alla connessione con websocket per messaggi da destinatario a ospite

## auth
 vedi endpoint esterni
