Ho reso funzionali gli script per la glossarizzazione e il calcolo dell'indice di gulpease.
Ci sono però alcuni problemi.

Nelle prime righe degli script vengono inizializzati i vari percorsi da esplorare


## Glossarizzazione

Lo script funziona, ma non al massimo: le espressioni regolari scritte dal precedente programmatore non sono sono tutte funzionanti e non sono riuscite a sistemarle tutte. In particolare quelle sugli url: se una parola di un URL è presente nel glossario.txt, essa verrà glossarizzata invalidando il link e la compilazione del file tex, che è GRAVE.
Per fortuna le parole che creano questo interesse sono pochissime e me la sono cavate semplicvemente eliminandole dal glossario(Solo quelle scritte in un certo modo ovviamente) oppure togliendo a mano il comando `\gl{}` dal file tex.

Per evitare problemi, è meglio se la glossarizzazione la gestisco io(BottCode).
Inoltre gli script sono parecchio performanti perchè sfruttano delle funzionalità della shell linux. Morale: gli script vanno solo su sistemi unix-based.
Purtroppo pure gli altri gruppi hanno script unix-based(addirittura con estensione .sh, roba da nerdoni!).
I gruppi che non hanno gruppi script unix-based sono gruppi che hanno fatto tutto a mano(manco morto).

Se qualcuno volesse provarlo, basta dare da terminale `php glossarize2.php`. Attenti però a quanto detto prima.

## Gulpease

Questo script invece dovrebbe andare anche su windows, ma non lo garantisco. Un documento buono deve avere almeno 40 come indice di gulpease.
Per esegurilo, dare da terminale `php gulpease.php`. 

# Cosa fare e NON fare

MAI aggiungere una parola al glossario.txt .
MAI pullare/pushare file glossarizzati, se non dopo analisi (ripeto, meglio se me ne occupo io).
Se proprio volete provarli, fatelo in una cartella di prova a parte e indipendente dal lavoro.