**Goal sprint #2:**

L’obiettivo del secondo sprint è quello di migliorare alcuni degli aspetti sviluppati durante lo Sprint #1 e successivamente implementare le restanti funzionalità presenti nelle 6 user story che non erano state prese in considerazione precedentemente.

***

**Sprint Backlog:**
[Link](https://docs.google.com/spreadsheets/d/1C4gAXbcMorKohCLBiXbCFZO2RHBuDJIJByVSfcOn_FI/edit#gid=2140256948)

***

**Sprint Planning:**

Durante questo meeting, una volta stabilito il goal per questo sprint, ci siamo concentrati nel suddividere le restanti user story nelle corrispettive task, andando così a creare il nuovo documento di sprint backlog; anche in questo caso abbiamo calcolato la velocity, mantenendo il criterio utilizzato nello sprint #1, ovvero considerare il 70% della capacità del team. 

***

**Test cases:** [Link](https://docs.google.com/spreadsheets/d/1YGt8UuzOejXrN_dS-sR9TNcs0vMK2zey8K6UtlPz_Vs/edit#gid=534811958)

***

**Sprint review:**

Durante questo meeting, dopo aver fatto il merge di tutti i branch e corretto le ultime criticità, ci siamo occupati di istanziare il prodotto software sulla piattaforma heroku; abbiamo inoltre rivisto il contenuto del DB utilizzato dal software inserendo dati più realistici e adeguati ad una demo (quelli presenti precedentemente erano solo a scopo di test da parte nostra).
Dalla demo del software abbiamo constatato alcuni bug che ci erano sfuggiti: per quanto riguarda la parte delle notifiche del software, non arrivava la mail di notifica del ritardo di un volo (l’errore era causato da una errata gestione del codice del volo), e per una motivazione simile non arrivava la mail di notifica in caso di rifiuto dell’autorizzazione check-in; in breve abbiamo risolto questi problemi.
Abbiamo dunque istanziato nuovamente il prodotto su Heroku e attuato un’ ulteriore demo, in cui non abbiamo riscontrato nessun altro disservizio.

***

**Product backlog refinement:**

Durante questo meeting, siamo andati a rivedere passo per passo quello che avevamo scritto nel product backlog, anche al fine di assicurarci che il tutto corrispondesse a quanto effettivamente implementato.
Ragionando in ottica di un ipotetico sprint #3 abbiamo pensato ad alcune user stories da aggiungere, come ad esempio la possibilità di registrarsi come aeroporto, questo permetterebbe di estendere l’utilizzo della piattaforma che al momento è vincolata a poter essere usata solamente da un unico aeroporto; la conseguenza è un miglioramento di altre funzionalità come la visualizzazione della mappa aeroporto, permettendo all’utente di selezionare la mappa dell’aeroporto in cui si trova o la lista dei voli (dipendente dall’aeroporto in cui ci si trova).
Abbiamo inoltre pensato che in un ipotetico sprint #3 si potrebbe aggiungere l’utilizzo di api esterne alle nostre per l’ottenimento di informazioni relative allo stato dei voli di alcune compagnie, in modo da avere delle informazioni realistiche sulla partenza e arrivo dei voli.

Link al product backlog aggiornato:
[link](https://docs.google.com/document/d/1UyDXMHQsrSV21rPP4Gp8VD6-XOom2CA6Arie3wjiaZQ/edit)

***

**Sprint Retrospective:**

In questo meeting, come abbiamo fatto per lo sprint #1, abbiamo discusso e stilato una lista degli aspetti più rilevanti emersi durante lo sprint, in relazione al modus operandi “Scrum”.

Cosa ha funzionato:

* Testing della user story svolta da una persona differente rispetto a chi l’ha sviluppata.
* Strategia di branching scelta e utilizzo della repository GitHub.
* Documentazione delle API con Apiary.
* Divisione del lavoro senza conflitti all’interno del team.
* Utilizzo della piattaforma heroku per la demo del software
* Utilizzo di Database unico anche durante lo sviluppo del software.
* Capire al meglio il contenuto delle lezioni (in particolare quelle pratiche) prima di procedere con l’implementazione.

Cosa non ha funzionato:

* Daily scrum con aggiornamento giornaliero delle ore di lavoro stimate rimanenti.
* Mancanza di un foglio comune di stile comune per il frontend.

