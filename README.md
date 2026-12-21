# 🥽 VR Inspector Simulator: Audit Simulator

## 📝 Descrizione del Progetto

## VR Safety Inspector Simulator è un'esperienza in Realtà Virtuale sviluppata per l'addestramento alla conduzione di **Audit di conformità** e per la valutazione degli ispettori della sicurezza aziendale.

L'utente indossa il visore per essere trasportato all'interno di un impianto industriale tridimensionale. L'obiettivo principale è esplorare l'ambiente, condurre un'ispezione accurata e segnalare tutte le irregolarità relative alla sicurezza sul lavoro. Il progetto punta a fornire un livello di immersività tale da simulare le reali sfide visive, percettive e analitiche di un'ispezione sul campo.

L'intero impianto industriale è progettato con un'importante attenzione al realismo con un layout spaziale studiato appositamente per ricreare le stesse proporzioni e atmosfere di una fabbrica, garantendo un'immersione totale durante l'audit.

## 📸 Galleria e Dimostrazione Visiva

In questa sezione vengono mostrati alcuni momenti chiave dell'esperienza VR, evidenziando la cura per il dettaglio e l'atmosfera industriale.

* **Scenario Generale**
![Screenshot 1](Galleria/)
Ambientazione iniziale immersiva da cui l'ispettore seleziona il livello e si prepara per la simulazione. 
* **Scenario Logistica Livello Facile**
![Screenshot 2](Galleria/)
Panoramica del magazzino che evidenzia il layout spaziale e l'illuminazione dinamica dell'impianto industriale
* **Selezione DPI**
![Screenshot 3](Galleria/)
Simulazione della scelta dell'equipaggiamento protettivo (DPI) prima dell'accesso all'area operativa.
* **Oggetti Marchiati 1**
![Screenshot 4](Galleria/)
Fase di ispezione ravvicinata che mostra l'interazione diretta con gli oggetti della fabbrica tramite LeonardoXR SDK
* **Oggetti Marchiati 2**
![Screenshot 5](Galleria/)
Fase di ispezione ravvicinata che mostra l'interazione diretta con gli oggetti della fabbrica tramite LeonardoXR SDK
* **Oggetti Marchiati 3**
![Screenshot 6](Galleria/)
Fase di ispezione ravvicinata che mostra l'interazione diretta con gli oggetti della fabbrica tramite LeonardoXR SDK
* **Oggetti Marchiati 4**
![Screenshot 7](Galleria/)
Fase di ispezione ravvicinata che mostra l'interazione diretta con gli oggetti della fabbrica tramite LeonardoXR SDK
* **Schermata Punteggio**
![Screenshot 8](Galleria/)
Riepilogo del Tasso di Conformità raggiunto, calcolato in base all'accuratezza dell'ispezione appena conclusa.

## 💼 Valore per le Aziende (Business Value)

La nostra soluzione risponde concretamente alle esigenze di formazione e sicurezza nei contesti industriali. Implementare "VR Safety Inspector" permette alle aziende di:

* **Ridurre i Costi:** Abbattimento dei costi logistici e di fermo-macchina necessari per l'addestramento in loco.

* **Azzerare i rischi:** I neo-ispettori possono imparare a riconoscere pericoli critici in un ambiente 100% sicuro prima di operare sul campo.

* **Standardizzare la Valutazione:** Il sistema offre metriche oggettive per valutare le competenze del personale in materia di HSE (Health, Safety & Environment).

## ⚙️ Caratteristiche Principali e UX

* **Esplorazione Immersiva in VR:** Interazione naturale con l'ambiente tramite visore e controller, permettendo all'utente di guardarsi intorno e ispezionare gli oggetti da vicino.

* **Comfort e Prevenzione Cinetosi:** L'esperienza utente (UX) è stata progettata per evitare disorientamento e motion sickness, garantendo un ambiente coinvolgente ma confortevole per sessioni di training prolungate.

* **Difficoltà Dinamica:** Il livello di sfida determina il tipo di anomalie presenti. Si passa da pericoli macroscopici ben visibili a infrazioni che richiedono la lettura di etichette o la percezione di fattori ambientali.

* **Sistema di Valutazione Audit:** Non basta individuare l'errore, l'utente deve analizzarlo e classificarne la gravità. Il sistema di punteggio premia l'accuratezza e penalizza le sviste o gli errori di classificazione.

* **Asset 3D Certificati:** Utilizzo di modelli tridimensionali provenienti da librerie professionali, dotati di regolari licenze e certificazioni. Ogni elemento è ottimizzato per garantire realismo tecnico e alte prestazioni (frame rate stabile) in ambiente VR.


---

## 📋 Logica di Audit e Sistema di Valutazione

In questo simulatore, l'utente agisce come un vero auditor. Una volta individuata un'anomalia nella scena, deve notificarla e classificarla in una delle seguenti tipologie:

* **🔴 Non Conformità Maggiore:** Violazioni Critiche che rappresentano un pericolo imminente o una grave mancanza nel sistema di sicurezza (es. uscita di emergenza bloccata, cavi ad alta tensione scoperti).
* **🟡 Non Conformità Minore:** Deviazioni procedurali, documentali o difetti strutturali lievi che non costituiscono un pericolo immediato ma richiedono un'azione correttiva (es. scadenze saltate, segnaletica usurata).

**📊 Il Sistema di Punteggio:**
La valutazione finale calcola l'affidabilità dell'ispettore tramite un sistema di assegnazione e detrazione punti:
* **Assegnazione:** Punti guadagnati per ogni problematica individuata e classificata con la severità corretta.
* **Penalità (Detrazione):** Vengono sottratti punti dal risultato finale in due casi:
    1. **Mancata Assegnazione:** L'ispettore non nota un'irregolarità presente nella scena.
    2. **Mancata Classificazione:** L'ispettore individua l'irregolarità ma ne sbaglia una tipologia (es. una Non Conformità Maggiore viene classificata come Minore, o viceversa).

---

## 🔍 Categorie di Irregolarità (Difficoltà di Ricerca)

Le irregolarità sono state classificate in base alla difficoltà di individuazione visiva e cognitiva all'interno della simulazione VR:

### 🟢 Livello Base
 *Irregolarità individuabili a colpo d'occhio, relative a ingombri e macro-mancanze.*
 * 🔴**Quadro Elettrico Aperto/Danneggiato:** Rischio di Folgorazione per cablaggio esposto. (Non Conformità Maggiore)
 * 🔴**Cedimento Strutturale Scaffalatura:** Scaffale storto o deformato con rischio di crollo imminente. (Non Conformità Maggiore) 
 * 🔴**Stoccaggio Pericoloso:** Casse Pesanti posizionate in modo instabile o irregolare. (Non Conformità Maggiore)
 * 🟡**Ingombro Parziale Via di Fuga (Scatoloni):** Elementi leggeri che ostacolano parzialmente il deflusso verso l'uscita. (Non Conformità Minore)
 * 🟡**Assenza Segnaletica Estintore:** Mancanza del Cartello indicatore sopra il presidio antincendio. (Non Conformità Minore)
 * 🟡**Segnaletica Uscita di Sicurezza:** Cartellonistica d'emergenza assente, usurata o posizionata in modo errato. (Non Conformità Minore)
 * **Mancanze Generali nei Dispositivi di Protezione Individuale (DPI):** DPI Mancanti o non indossati prima dell'accesso.

### 🟡 Livello Medio
*Anomalie che richiedono maggiore attenzione ai dettagli strutturali, alle normative di stoccaggio e di comportamento.*
 * **Stoccaggio Materiali e Rischio Caduta**
 * **Inadeguatezza Strutturale delle Scaffalature**
 * **Uso improprio o Assenza di Attrezzatura Specifica da parte dei Lavoratori**
 * **Carenze o Anomalie nella segnaletica di Sicurezza**
 * **Rischi Elettrici e Cablaggio Non a Norma**

### 🔴 Livello Difficile
*Irregolarità complesse da scovare, che richiedono un'ispezione molto ravvicinata, la lettura di documenti o la percezione di anomalie ambientali*
 * **Anomalie nei Fattori Ambientali**
 * **Irregolarità Documentali e Protocolli di Manutenzione**
 * **Scadenze dei Materiali di Logistica**
 * **Carenze Igienico-Sanitarie e Infestazioni**


---

## 🛠️ Stack Tecnologico

Questo progetto è sviluppato per rispettare i requisiti tecnici previsti per la distribuzione su piattaforma target:

 * **Game Engine:** [Unity3D](https://unity.com/) (Ottimizzato per pipeline VR/XR)
 * **SDK Obbligatorio: LeonardoXRSDK** (e relative dipendenze) integrato nativamente per garantire la piena compatibilità hardware e software.
 * **Modellazione & Ottimizzazione:**[Blender](https://www.blender.org/)
 * **Hardware Target:** I Visori VR compatibili (Leonardo XR) 

 ## 🎮 Istruzioni di Esecuzione (Build "Store-Ready")
 Il software è stato sottoposto a test rigorosi per garantirne la stabilità: **l'app assicura un frame rate stabile** (fondamentale per il comfort in VR) e **non presenta bug bloccanti**, risultando pienamente matura per la pubblicazione e la distribuzione immediata nello Youbiquo App Store.
 * **Per eseguire la demo (Setup APK):**
   L'applicativo è fornito pre-compilato in formato '.apk'. Per installarlo sul visore LeonardoXR, collegare il dispositivo al PC e utilizzare **Sidequest** (selezionando l'opzione "install APK file from folder") oppure procedere tramite riga di comando ADB digitando 'adb install InspectorSimulator.apk'.
 * **Controlli:**
   I controlli sono mappati nativamente per garantire un'interazione intuitiva:
   * **Analogico Sinistro:** Movimento del Player nella scena
   * **Pulsante A:** Esci dell'applicazione
   * **Pulsante B:** Attiva/Disattiva la modalità di segnalazione
   * **Trigger Destro:** Posiziona area di segnalazione
   * **Grip Destro:** Cambio di area di segnalazione 
   * **Pulsante X:** Termina Ispezione
---

 ## 📦 Asset 3D, Riconoscimenti e Licenze

Per garantire un alto livello di realismo, questo progetto fa uso dei seguenti modelli 3D provenienti da [Sketchfab](https://sketchfab.com/), ottimizzati in Blender per l'utilizzo in Realtà Virtuale nel pieno rispetto delle relative licenze:

* [Conveyor Belt](https://sketchfab.com/3d-models/conveyor-belt-aff254fbadce40dc82810fdec907eb36)
* [Fork Lift](https://sketchfab.com/3d-models/fork-lift-61d4ce4884fe4fa5bbaf1a0587385671)
* [Scissor Lift](https://sketchfab.com/3d-models/scissor-lift-2438e8f5612e43fca46747b0f50a56f6)
* [Fire Extinguisher Pack](https://sketchfab.com/3d-models/poppy-playtime-3-fire-extinguisher-pack-bb5e9b4e60854010b4fdd643041ccd83)
* [Transpallet Low Poly](https://sketchfab.com/3d-models/transpallet-low-poly-f62f0dd5b40c4eb7b0afec51475fabdf)
* [Emergency Exit](https://sketchfab.com/3d-models/emergency-exit-0182105e0cbf4588abfe479d808bb610)
* [Cardboard Boxes](https://sketchfab.com/3d-models/cardboard-boxes-202f5810f36248f39bf3abb71b5b6597)
* [Bag of Flour](https://sketchfab.com/3d-models/bag-of-flour-5e46fd4f8f9e44ff84e7a7eb9108ee3a)
* [3-Tier Shelf](https://sketchfab.com/3d-models/654230030-3-tier-shelf-model-14126e16a6e64028a7ccdd715434e559)
* [Man Work (Lavoratore)](https://sketchfab.com/3d-models/man-work-2cb8c41795ee493aad7dcb92a9b72ba1)
* [Warehouse and Tools](https://sketchfab.com/3d-models/warehouse-9872e067f06b4c4d88dc3bc36deac6c8)
* [Pallet](https://sketchfab.com/3d-models/pallet-3d1c1ce50a2e49d0a8ea80146cc651c3)


**🔌 Add-on Software**
Le specifiche relative a plugin, librerie di terze parti e pacchetti software (esclusi gli asset 2D/3D) integrati nel progetto sono elencati all'interno dell'apposito file "addons.txt" localizzato nella cartella root del progetto.


**🎧 Immersività Sonora e Sound Design**

Per garantire un'immersione reale all'interno dell'ambiente industriale, il simulatore sfrutta pienamente le potenzialità dell'**Audio Spaziale 3D direzionale**. Ogni effetto sonoro è reattivo in tempo reale alla posizione e all'orientamento del visore dell'utente. Questa implementazione tecnica permette all'ispettore di percepire acusticamente l'ambiente circostante e individuare spazialmente potenziali pericoli (come macchinari in funzione o allerte) anche quando si trovano al di fuori del proprio campo visivo, garantendo un'interattività multisensoriale esattamente come avverrebbe in una vera ispezione sul campo.
Il progetto fa uso dei seguenti file audio provenienti da [FreeSound](https://freesound.org/), ottimizzati e ricalibrati per l'audio 3D in Unity tramite l'utilizzo di Audacity, selezionati rigorosamente con licenze compatibili con l'eventuale pubblicazione commerciale sullo Youbiquo App Store:

* ⚡**Electric Sparks** by *mikiko850*
   * 🔗 [Link al File Originale](https://freesound.org/s/849772/)
   * 📜 **Licenza** Creative Commons Attribution 4.0
* 🔊**Rumore di Sottofondo** by *theplax*
   * 🔗 [Link al File Originale](https://freesound.org/people/theplax/sounds/618185/)
   * 📜 **Licenza** Creative Commons Attribution 4.0
* 🔊**Nastro Trasportatore** by *tosha73*
   * 🔗 [Link al File Originale](https://freesound.org/s/584593/)
   * 📜 **Licenza** Creative Commons Attribution 4.0
* 🔊**Muletto** by *soundman9826*
   * 🔗 [Link al File Originale](https://freesound.org/s/571002/)
   * 📜 **Licenza** Creative Commons 0

## 🛡️ Dichiarazione di Sicurezza e Originalità

A completamento dei requisiti di ammissione per la categoria Youbiquo, il **team TheWatchDogs dichiara ufficialmente che:**

1. L'applicazione presentata è una creazione originale del team e la percentuale di codice pre-esistente **non supera il limite del 30%** del totale (esclusi gli asset 2D/3D).

2. Il software (inclusa la build e la repository) è totalmente privo di malware, backdoor, funzionalità occulte o comportamenti dannosi.

