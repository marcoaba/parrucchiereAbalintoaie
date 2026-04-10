# Documentazione del Sistema Informativo

> Documentazione Tecnica  
> Versione: 1.0.0  
> Stato: Bozza  
> Ultimo aggiornamento: YYYY-MM-DD  
> Autore/i:  

---

# Indice

1. [Abstract](#1-abstract)
2. [Introduzione](#2-introduzione)
3. [Panoramica del Sistema](#3-panoramica-del-sistema)
4. [Data Flow Diagram (DFD)](#4-data-flow-diagram-dfd)
5. [Requisiti di Sistema](#5-requisiti-di-sistema)
6. [Schema Entità-Relazione (E/R)](#6-schema-entità-relazione-er)
7. [Struttura dell’Interfaccia (Markup)](#7-struttura-dellinterfaccia-markup)
8. [Strategia di Test](#8-strategia-di-test)
9. [Evoluzioni Future](#9-evoluzioni-future)
10. [Glossario](#10-glossario)

---

# 1. Abstract

  
Il progetto consiste nello sviluppo di una Web-App full-stack dedicata alla gestione delle prenotazioni e alla promozione di un salone di parrucchieri professionale.
 
 
---

# 2. Introduzione

Il progetto consiste nella realizzazione di un sito web destinato a fare in prima pagina da vetrina per il parrucchiere con funzionalità aggiuntive destinate alla gestione delle prenotazione dei vari servizi offerti, in seguito sarà implementata anche la possibilità di inviare candidature con cv per andare a lavorare la. 

# 3. Panoramica del Sistema

## 3.1 Architettura Generale
Il sistema adotta un'architettura di tipo Client-Server basata sul pattern Decoupled (Disaccoppiato). Questa struttura separa nettamente l'interfaccia utente dalla logica di business e dalla persistenza dei dati, garantendo scalabilità e facilità di manutenzione.

Tipo di Sistema: Si tratta di una Web Application composta da un Frontend sviluppato come SPA (Single Page Application). Questo approccio permette una navigazione fluida e veloce, caricando dinamicamente i contenuti senza ricaricare l'intera pagina ad ogni interazione dell'utente.

Gestione del Server: Il Backend funge da API Gateway. Riceve le richieste dal client, gestisce la logica di validazione (disponibilità orari, verifica formati CV) e interagisce con il Database. La comunicazione avviene tramite protocollo HTTP/HTTPS utilizzando lo standard JSON per lo scambio dei dati.

API (Application Programming Interface): Il sistema espone un set di API REST (Representational State Transfer). Ogni risorsa (appuntamenti, servizi, candidature) è raggiungibile tramite endpoint specifici (es. GET /api/servizi, POST /api/prenotazioni).

---

## 3.2 Stack Tecnologico

| Livello | Tecnologia |
|----------|-----------|
| Frontend | React.js, css/bootstrap|
| Backend |node.js, express |
| Database |mysql |
| Autenticazione | JWT|
| Infrastruttura | localhost|

---

# 4. Data Flow Diagram (DFD)

## 4.1 Diagramma di Contesto (Livello 0)

Descrivere:

- Entità esterne:
Cliente: L'utente che visita il sito per informarsi sui servizi, verificare le disponibilità e prenotare appuntamenti.

Candidato: L'utente interessato a lavorare nel salone, che utilizza il sito per inviare la propria candidatura e il proprio cv.

Staff/Admin: Il personale del parrucchiere (o il titolare) che gestisce l'agenda, visualizza le prenotazioni, gestisce i contenuti della vetrina e valuta le candidature ricevute.


- Processo principale del sistema:

Sistema Gestione Parrucchiere: processo principale che rappresenta l'intero backend 
piu il db che gestiscono insieme le prenotazioni e le candidature a livello di codice.


- Flussi di dati primari  

Flussi da/per Cliente:

-Richiesta Info Servizi: Il Cliente naviga per vedere cosa offre il salone.

-Dati Vetrina/Catalogo: Il sistema risponde mostrando immagini, descrizioni e prezzi -dei servizi (Taglio, Colore, ecc.).

-Richiesta Disponibilità: Il Cliente seleziona una data/ora per verificare se è libera.

-Slot Liberi/Occupati: Il sistema conferma la disponibilità per quel momento.

-Dati Prenotazione: Il Cliente invia i propri dati (Nome, Telefono) e conferma la prenotazione.

-Conferma Prenotazione: Il sistema invia una notifica di successo dell'operazione.



Flussi da/per Candidato:

-Invio Candidatura + CV: Il Candidato compila il form e carica il file del proprio CV.

-Esito Invio: Il sistema conferma la ricezione corretta dei documenti.


Flussi da/per Staff/Admin:

-Credenziali Accesso: L'Admin effettua il login per entrare nell'area riservata.

-Richiesta Agenda/CV: L'Admin chiede di visualizzare gli appuntamenti del giorno o la lista dei candidati.

-Dati Agenda/Candidature: Il sistema mostra l'elenco degli appuntamenti confermati e i CV ricevuti.

-Gestione Contenuti/Orari: L'Admin aggiorna i prezzi, aggiunge nuovi servizi o modifica la disponibilità oraria del salone.

Inserire il diagramma qui:



---

## 4.2 DFD Livello 1

Elencare i processi principali:

//da fare piu specifici

| ID Processo | Nome Processo | Descrizione |
|------------|--------------|------------|
| P1 | Gestione Vetrina e Servizi| Permette la visualizzazione dei servizi e delle info del salone. |
| P2 |Gestione Prenotazioni |   Riceve la richiesta del cliente, verifica la disponibilità sul DB e salva l'appuntamento. |
|P3| Gestione Candidature |Riceve il file del CV e i dati del candidato, salvandoli per la consultazione dello staff. |
|P4| Autenticazione & Admin |Gestisce l'accesso dello staff per visualizzare l'agenda e i CV ricevuti. |


---

# 5. Requisiti di Sistema

## 5.1 Requisiti Funzionali

I requisiti funzionali descrivono ciò che il sistema deve fare.

| ID | Descrizione del Requisito | Priorità |
|----|--------------------------|----------|
| RF-01 |Visualizzazione del catalogo servizi  | Alta |
| RF-02 | Scelta di data, ora e tipo di servizio per la prenotazione| Alta |
| RF-03 | Invio del form di prenotazione con validazione dei dati cliente| Alta |
| RF-04 |Caricamento di file (PDF/Docx) per la sezione "Lavora con noi" | Media |
| RF-05 |Login amministratore per la gestione dell'agenda | Alta |
| RF-06 |Visualizzazione e cancellazione degli appuntamenti da parte dell'admin | Alta |
| RF-07 |Download e visualizzazione dei CV ricevuti dall'area admin | Alta |



---

## 5.2 Requisiti Non Funzionali

I requisiti non funzionali definiscono attributi di qualità.

### Prestazioni
- Tempo massimo di risposta:  le API devono rispondere entro 500ms per garantire fluidità.
- Numero di utenti concorrenti supportati: la SPA  deve caricare la shell principale in meno di 2 secondi.


### Sicurezza
- Metodo di autenticazione:  utilizzo di JWT per proteggere le rotte dell'amministratore.
- Modello di autorizzazione: validazione degli input lato server per prevenire SQL Injection.
- Crittografia dei dati:  utilizzo di algortimo bcrypt in node.js per la gestione delle password.


### Affidabilità
- Strategia di backup:  backup giornaliero automatizzato del database SQL dove i dati vengono salvati su una memoria esterna
- RTO (Recovery Time Objective):  max. 4 ore.
- RPO (Recovery Point Objective):  max 24 ore.

### Scalabilità
- Scalabilità orizzontale: è possibile avviare più istanze dell'applicazione su diversi nodi grazie al backend basatpo su api stateless
- Scalabilità verticale: consente l'aumento delle risorse hardware del server senza modifiche al codice sorgente.

### Usabilità
- Browser supportati: supporto garantito per browser popolari e moderni come: Google Chrome, Mozilla Firefox.
- Responsive design: implementazione di desgin sia mobile che pc view atttraverso strategie css e bootstrap.

---

## 5.3 Requisiti Hardware

| Componente | Requisito Minimo |
|------------|-----------------|
| CPU | 1 CPU|
| RAM | 512 MB - 1 GB|
| Storage |500 MB |

---

## 5.4 Requisiti Software

| Componente | Versione |
|------------|---------|
| Sistema Operativo |zorin os |
| Database |MySQL 8.0 |
| Runtime | Node.js 18.x|
| Browser | Chrome (v100+),Firefox (v100+)|

---

# 6. Schema Entità-Relazione (E/R)

*(Da completare nelle versioni future)*

## 6.1 Entità

| Entità | Descrizione | Attributi principali |
|--------|------------|----------------------|
| Cliente | L'utente che fruisce dei servizi e prenota. | ID, Nome, Cognome, Email, Telefono |
| Staff | Il personale del salone (parrucchieri) che esegue i servizi. | ID, Nome, Specializzazione, Ruolo |
| Servizio | Le prestazioni offerte dal salone. | ID, Nome Servizio, Prezzo, Durata |
| Prenotazione | Il fulcro del sistema: l'appuntamento fissato. | ID, Data, Ora, Stato |
| Candidato | L'utente che invia la propria candidatura per lavorare. | ID, Nome, Email, Messaggio, Data Invio |
| CV | Il file fisico del curriculum associato al candidato. | ID, Nome File, Percorso, Formato |

## 6.2 Relazioni

| Relazione | Entità Coinvolte | Cardinalità | Descrizione |
|-----------|-----------------|-------------|-------------|
| Prenota | Cliente - Prenotazione | 1:N | Un Cliente può effettuare molte prenotazioni; una prenotazione è di un solo cliente. |
| Esegue | Staff - Prenotazione | 1:N | Un membro dello Staff gestisce molte prenotazioni; ogni prenotazione ha un solo parrucchiere assegnato. |
| Include | Prenotazione - Servizio | 1:N | Una prenotazione si riferisce a un servizio specifico. |
| Invia | Candidato - CV | 1:N | Un Candidato può inviare uno o più CV. |


![Schema E-R](schemaE-R.png)
















# 7. Struttura dell’Interfaccia (Markup)

*(Da completare nelle versioni future)*

## 7.1 Struttura delle Pagine

| Pagina | Descrizione | Livello di Accesso |
|--------|------------|-------------------|
| | | |

## 7.2 Componenti Principali

- Navigazione  
- Form  
- Tabelle dati  
- Dashboard  
- Notifiche  

---

# 8. Strategia di Test

## 8.1 Approccio ai Test

- Test Unitari  
- Test di Integrazione  
- Test di Sistema  
- Test di Accettazione Utente (UAT)  

---

## 8.2 Casi di Test

| ID Test | Descrizione | Input | Output Atteso | Stato |
|---------|------------|-------|--------------|--------|
| TC-01 | | | | |

---

## 8.3 Tracciamento Difetti

| ID Issue | Descrizione | Gravità | Stato |
|----------|------------|----------|--------|
| | | | |

---

# 9. Evoluzioni Future

- Miglioramenti pianificati  
- Refactoring architetturale  
- Ottimizzazione delle performance  
- Estensione funzionalità  

---

# 10. Glossario

| Termine | Definizione |
|----------|------------|
| | |

---
