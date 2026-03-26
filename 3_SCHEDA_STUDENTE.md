# SCHEDA DI LAVORO STUDENTE
## Analisi Requisiti - Ospedale San Leonardo

**Nome e Cognome:**abalintoaie marco **Data:**06/02/2026

---

## ISTRUZIONI

Durante l'intervista simulata tra il Dr. Martinelli (Direttore Sanitario) dovrai:

1. **ASCOLTARE ATTENTAMENTE** e prendere appunti
2. **IDENTIFICARE I REQUISITI** del sistema informatico richiesto
3. **RICONOSCERE LE CRITICITÀ** emerse durante la conversazione
4. **PROPORRE SOLUZIONI** ai problemi identificati

---

## PARTE 1: REQUISITI IDENTIFICATI

### A) REQUISITI FUNZIONALI
> Cosa deve FARE il sistema? Quali funzionalità deve avere?

| # | Requisito Funzionale | Priorità (Alta/Media/Bassa) | Note |
|---|---------------------|---------------------------|------|
| 1 | Gestione Anagrafica Paziente: Inserimento e modifica dei dati personali di base. | Alta | Fondamentale per qualsiasi operazione. |
| 2 | Cartella Clinica Elettorica - Visita Corrente: Registrazione dei dati medici relativi alla visita in corso (sintomi, diagnosi, terapia). | Alta | "Cuore del sistema", specificato come MVP. |
| 3 | Sincronizzazione Dati in Tempo Reale: Aggiornamento istantaneo della EHR visibile a tutto il personale medico autorizzato. | Alta | Requisito critico esplicitamente richiesto. |
| 4 | Gestione Referti: Visualizzazione e consultazione dei referti medici. | Alta | Limitata a 24 ore dall'emissione per la fase iniziale. |
| 5 | Sistema di Booking: Modulo per prenotare le visite mediche. | Alta | Necessario per l'operatività dei 20 medici. |
| 6 | Gestione Urgenze: Prioritizzazione dei pazienti basata sul codice di gravità/urgenza. | Alta | Cruciale per il funzionamento del pronto soccorso/reparti. |
| 7 | Login Multilivello: Controllo accessi basato sul ruolo. | Alta | Indispensabile per la sicurezza dei dati sensibili. |
| 8 | Anagrafica e Turni Medici: Gestione dei profili e dei calendari lavorativi per i 20 medici. | Media | Importante per l'ottimizzazione, ma meno critico dell'EHR per l'apertura. |
| 9 | Algoritmi di Ottimizzazione Appuntamenti: Software per ridurre i tempi d'attesa nel booking. | Media | "Ottimizzazione" suggerisce un'implementazione post-MVP. |
| 10 | Integrazione AI per Supporto Diagnostico: Moduli di Intelligenza Artificiale per aiutare i medici nelle diagnosi. | Bassa | Esplicitamente indicato come "Evoluzione Futura". |

### B) REQUISITI NON FUNZIONALI
> COME deve funzionare? (prestazioni, sicurezza, usabilità, ecc.)

| # | Tipo | Requisito Non Funzionale | Note |
|---|------|-------------------------|------|
| 1 | Sicurezza | Accesso basato sui ruoli (RBAC): Solo i medici possono vedere i dati sanitari; gli amministrativi vedono solo i dati anagrafici. | Fondamentale per la conformità GDPR e privacy pazienti. |
| 2 | Prestazioni | Sincronizzazione Real-Time: Ogni modifica alla cartella clinica deve essere visibile agli altri medici entro 1 secondo. | Evita errori medici dovuti a dati non aggiornati tra reparti. |
| 3 | Usabilità | Interfaccia Mobile-Responsive: Il sistema deve essere perfettamente usabile su tablet per i medici che si spostano tra i 150 posti letto. | Aumenta l'efficienza durante i giri di visita nei reparti. |
| 4 | Prestazioni | Disponibilità del sistema (Uptime): Il sistema deve essere garantito al 99.9% (High Availability). | Un crash del sistema in un ospedale può bloccare le emergenze. |
| 5 | Altro | Persistenza dei referti (24h): Sistema di pulizia automatica o oscuramento dei referti dopo 24 ore dall'emissione. | Vincolo specifico richiesto per la fase di apertura. |
| 6 | Sicurezza | Crittografia dei dati: Tutti i dati sensibili devono essere criptati sia in transit che at rest. | Protezione contro attacchi hacker e furto di identità sanitarie. |

### C) VINCOLI DEL PROGETTO

**Budget disponibile:** 80k

**Tempistica:**6 mesi

**Altri vincoli identificati:**
-Capacità fisica: Gestione di 150 posti letto e almeno 4 reparti iniziali.
- Personale: Sistema dimensionato per 20 medici in fase di lancio.

---

## PARTE 2: CRITICITÀ RILEVATE

### 1. REQUISITI VAGHI O AMBIGUI

Elenca almeno 3 affermazioni del cliente che erano troppo vaghe o poco chiare:

**Esempio #1:**
- **Cosa ha detto il cliente:** I referti medici saranno visibili e consultabili per un arco temporale di 24 ore.
- **Perché è problematico:** perchè non ha specificato cosa bisogna farci dopo 24 ore
- **Domanda che il consulente avrebbe dovuto fare:** dopo 24 cosa succede ai referti?

**Esempio #2:**
- **Cosa ha detto il cliente:** Aggiornamento dei dati in tempo reale.
- **Perché è problematico:** perchè ci sono tantissime casistiche di tempo reale
- **Domanda che il consulente avrebbe dovuto fare:** qual'è la latenza massima possibile?

**Esempio #3:**
- **Cosa ha detto il cliente:** ottimizzazione degli appuntamenti per ridurre i tempi d'attesa
- **Perché è problematico:**È un concetto astratto. Si basa sull'ordine di arrivo, sulla bravura del medico o sulla durata media storica della visita?
- **Domanda che il consulente avrebbe dovuto fare:** uali sono i parametri matematici per definire un appuntamento 'ottimizzato'?

---

### 2. CONFLITTO TRA RICHIESTE E RISORSE

Hai notato contraddizioni tra ciò che il cliente vuole e le risorse disponibili (tempo, budget, ecc.)?

⬜ SÌ 

**Se SÌ, descrivi le contraddizioni:**

| Ciò che vuole il cliente | Vincolo che lo rende difficile | Possibile compromesso |
|--------------------------|-------------------------------|---------------------|
| Operatività completa in 6 mesi | Sistema critico (ospedaliero) ad alta complessità | Rilascio immediato solo del modulo EHR e Booking, rimandando l'AI a una fase successiva. |
| Budget "Illimitato" | Diffidenza del programmatore (rischio di richieste infinite) | Definire un costo per ogni modulo aggiuntivo (Change Request) nonostante il budget ampio. |
| Integrazione AI | Mancanza di dati storici (il sistema parte da zero) | |

---

### 3. ASPETTATIVE NON REALISTICHE

Elenca richieste del cliente che ti sono sembrate irrealistiche o troppo ambiziose:

1.Nessun dato storico gestito: Perché è irrealistico
   **Perché è irrealistico:** in un ospedale d'avanguardia, un paziente che arriva potrebbe avere allergie o patologie croniche salvavita. Ignorare lo storico pregresso è un rischio clinico enorme.
2. Sistema completo e sicuro in soli 6 mesi: Perché è irrealistico
   **Perché è irrealistico:** I test di sicurezza per dati sanitari e i collaudi per 150 posti letto richiedono solitamente molto più tempo per garantire il "zero errori".
ù

---

### 4. PROBLEMI DI COMUNICAZIONE

Ci sono stati momenti in cui cliente e consulente non si capivano?

⬜ SÌ ⬜ NO

**Se SÌ, fornisci esempi:**

| Termine tecnico usato | Il cliente ha capito? | Come spiegarlo meglio |
|----------------------|---------------------|----------------------|
| | ⬜ SÌ ⬜ NO | |
| | ⬜ SÌ ⬜ NO | |
| | ⬜ SÌ ⬜ NO | |

---

### 5. SCOPE CREEP (requisiti che crescono)

Hai notato nuovi requisiti aggiunti durante la conversazione o cambiamenti nelle priorità?

⬜ SÌ ⬜ NO

**Se SÌ, elenca almeno 2 esempi:**

1. _________________________________________________________________
2. _________________________________________________________________

**Come gestiresti questi cambiamenti continui?**
___________________________________________________________________
___________________________________________________________________

---

## PARTE 3: ANALISI E RIFLESSIONE

### Tu come consulente

**1. Cosa ha fatto BENE il consulente nell'intervista?**
- ____________________________________________________________
- ____________________________________________________________
- ____________________________________________________________

**2. Cosa avresti fatto DIVERSAMENTE se fossi stato il consulente?**
- ____________________________________________________________
- ____________________________________________________________
- ____________________________________________________________

**3. Quali domande importanti NON sono state fatte?**
- ____________________________________________________________
- ____________________________________________________________
- ____________________________________________________________

### Il cliente

**4. Come descriveresti l'atteggiamento del Dr. Martinelli?**

⬜ Collaborativo ⬜ Difficile ⬜ Impreparato ⬜ Realista ⬜ Altro: __________

**Perché?** _______________________________________________________

**5. Cosa avrebbe dovuto preparare PRIMA dell'intervista?**
- ____________________________________________________________
- ____________________________________________________________
- ____________________________________________________________

---

## PARTE 4: PROPOSTA DI SOLUZIONE

Alla luce di tutto ciò che hai osservato, come struttureresti il progetto?

### APPROCCIO CONSIGLIATO

⬜ Sviluppare tutto insieme (approccio tradizionale)
⬜ Sviluppo per fasi (sviluppo incrementale)
⬜ Approccio agile con rilasci frequenti
⬜ Altro: ________________________

**Motivazione della scelta:**
___________________________________________________________________
___________________________________________________________________

### FASE 1 (cosa implementeresti subito)

Scegli max 3-4 funzionalità critiche per l'apertura dell'ospedale:

1. ______________________________________________________________
2. ______________________________________________________________
3. ______________________________________________________________
4. ______________________________________________________________

**Budget stimato per Fase 1:** _____________________________

**Tempo necessario:** _____________________________________

### FASI SUCCESSIVE

Cosa rimanderesti a dopo l'apertura?

- _______________________________________________________________
- _______________________________________________________________
- _______________________________________________________________
- _______________________________________________________________

---

## PARTE 5: DOMANDE DI COMPRENSIONE

**1. Qual è la differenza tra un requisito funzionale e uno non funzionale? Fai un esempio di ciascuno tratto dall'intervista.**

___________________________________________________________________
___________________________________________________________________
___________________________________________________________________

**2. Perché è importante gestire le aspettative del cliente fin dall'inizio?**

___________________________________________________________________
___________________________________________________________________

**3. Cosa significa "scope creep" e perché è pericoloso per un progetto?**

___________________________________________________________________
___________________________________________________________________

**4. Perché il consulente ha insistito per coinvolgere altri stakeholder (primari, responsabile IT, ecc.)?**

___________________________________________________________________
___________________________________________________________________

**5. Quali competenze oltre a quelle tecniche deve avere un bravo analista di requisiti?**

- _______________________________________________________________
- _______________________________________________________________
- _______________________________________________________________

---

## PARTE 6: AUTOVALUTAZIONE

**Quanto ti sei sentito sicuro nell'identificare:**

| Attività | Per niente | Poco | Abbastanza | Molto |
|----------|-----------|------|-----------|-------|
| Requisiti funzionali | ⬜ | ⬜ | ⬜ | ⬜ |
| Requisiti non funzionali | ⬜ | ⬜ | ⬜ | ⬜ |
| Criticità nell'intervista | ⬜ | ⬜ | ⬜ | ⬜ |
| Proporre soluzioni | ⬜ | ⬜ | ⬜ | ⬜ |

**Cosa hai trovato più difficile?**
___________________________________________________________________

**Cosa hai imparato di più importante?**
___________________________________________________________________
___________________________________________________________________

---

## NOTE AGGIUNTIVE / OSSERVAZIONI LIBERE

Usa questo spazio per qualsiasi altra considerazione, domanda o osservazione:

___________________________________________________________________
___________________________________________________________________
___________________________________________________________________
___________________________________________________________________
___________________________________________________________________

---

## PARTE 7: COSTRUZIONE DEL DFD (Data Flow Diagram)

Durante la seconda parte dell'intervista, costruirete insieme il diagramma dei flussi di dati.

### LEGENDA DFD

Prima di iniziare, ricorda i simboli standard:

- **🔲 RETTANGOLO** = Entità esterna (attori: Paziente, Medico, CUP)
- **⭕ CERCHIO/OVALE** = Processo (P1, P2, P3... = azioni che il sistema compie)
- **📦 RETTANGOLO CON DUE LATI** = Archivio dati (D1, D2, D3... = dove si salvano i dati)
- **➡️ FRECCIA** = Flusso di dati (quali informazioni vengono scambiate)

---

### A) DFD - SISTEMA PRENOTAZIONE VISITE

Disegna qui sotto il diagramma del sistema di prenotazione:

**ENTITÀ ESTERNE identificate:**
1. _________________________________________________________________
2. _________________________________________________________________
3. _________________________________________________________________

**PROCESSI identificati:**
| Codice | Nome processo | Cosa fa |
|--------|--------------|---------|
| P1 | | |
| P2 | | |
| | | |

**ARCHIVI DATI identificati:**
| Codice | Nome archivio | Cosa contiene |
|--------|--------------|---------------|
| D1 | | |
| D2 | | |
| D3 | | |

**DISEGNA IL DFD QUI:**

```
[Usa linee, frecce e forme per disegnare il tuo diagramma]
[Se preferisci, disegna sul retro o su un foglio allegato]































```

**FLUSSI DI DATI principali:**
1. Da _____________ a _____________ : Dati trasferiti: _____________________
2. Da _____________ a _____________ : Dati trasferiti: _____________________
3. Da _____________ a _____________ : Dati trasferiti: _____________________

---

**CONSEGNA:** Al termine della discussione in classe, consegna questa scheda compilata al docente (con i diagrammi disegnati).

---
