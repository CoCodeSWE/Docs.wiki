Qui vengono scritti i pattern che utilizziamo e le classi che li compongono.


# Client

La classe _Client::Audio::Player_  è un Façade sulla libreria esterna Howler.

## Logic - AM

Il pattern utilizzato 


## Servizio impostazioni

IDirettive
	
constructor senza parametri, si connette al DB e prende i dati delle direttive

	list() -> restituisce un array di direttive (Direttiva[])

	add(Direttiva d) -> inserisce una direttiva nel DB

	delete -> elimina una direttiva.

IDirettiva
	
constructor con ID facoltativo, in caso di mancanza di ID creo una nuova direttiva (per inserirla nel DB aspetto che questa venga passata al metodo add di Direttive)

	vari getter/setter per i campi della direttiva

var dir = new DirettivaImpl(id);