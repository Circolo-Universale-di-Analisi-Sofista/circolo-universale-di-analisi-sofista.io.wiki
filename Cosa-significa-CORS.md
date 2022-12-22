CORS è l'acronimo di Cross-Origin Resource Sharing. È una funzione di sicurezza implementata dai browser web che impedisce alle pagine web di effettuare richieste a un dominio diverso da quello che ha servito la pagina web.

Immaginate di visitare un sito web (A) nel vostro browser. Questo sito web fa una richiesta a un altro sito web (B) per recuperare alcuni dati. Se il sito web B è impostato per consentire le richieste dal sito web A, la richiesta avrà successo e i dati saranno restituiti. Se invece il sito B non è impostato per consentire le richieste dal sito A, la richiesta verrà bloccata dal browser e i dati non verranno restituiti.

Questa funzione di sicurezza serve a evitare che siti web dannosi facciano richieste ad altri siti web per conto dell'utente e possano rubare dati sensibili.

Può essere configurato dal server che ospita il sito web B. Il server può specificare quali domini sono autorizzati a fargli richiesta, oppure può consentire le richieste da qualsiasi dominio. Ciò avviene tramite le intestazioni HTTP, che vengono inviate insieme alla risposta del server a una richiesta.