Il sistema da realizzare è diviso in due componenti principali, front-end (o client) e back-end.
Per la progettazione del client si è deciso di utilizzare un'architettura event-driven, in particolare adottanto una broker topology.
All'interno del client sono stati individuati tre diversi componenti: il componente Audio, il quale si occupa di registrare l'audio della
conversazione con l'ospite (componente Recorder) e di riprodurre le risposte ricevute dall'assistente virtuale (componente TTS).
Per quanto riguarda invece il back-end, si è ritenuto che il design pattern che meglio si adattasse all'applicazione fosse il pattern dell'
architettura a Microservizi. Sono stati individuati quattro microservizi da sviluppare, i quali si occupano rispettivamente di

- gestire gli utenti (amministratori) del sistema (microservizio Users)
- permettere di inviare messaggi ai membri dell'azienda (microservizio Notification)
- interrogare un'assistente virtuale (VirtualAssistant)
- gestire il comportamento del sistema (Rules)

Oltre a questi sono stati individuati altri due microservizi che verranno utilizzati dal back-end:

- Speech-to-text, facendo utilizzo del servizio di STT di IBM
- Speaker recognition, ossia riconoscimento vocale degli utenti, utilizzando le API di Microsoft

Tra client e microservizi è presente un'API Agteway, il quale si occupa di combinare i singoli microservizi e fornire un'API su misura
per il client.