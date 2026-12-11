# 📷 Laboratorio Fotocamera Digitale: Campionamento e Quantizzazione

Web app interattiva realizzata **esclusivamente per scopi didattici**, pensata per accompagnare gli studenti nella scoperta del passaggio dal segnale analogico continuo all'immagine digitale (bitmap in scala di grigi).

---

## 🎯 Obiettivi Didattici

Attraverso la metafora della **"Macchina Fotografica Umana"**, l'applicazione permette agli alunni di sperimentare in prima persona i due processi fondamentali della digitalizzazione delle immagini:

1. **Campionamento spaziale (Discretizzazione dello spazio):** suddividere una scena continua in una griglia finita di celle elementari (*pixel*) e comprenderne l'impatto sulla nitidezza e sul riconoscimento dei dettagli ($6 \times 6$ vs $8 \times 8$ fino a $64 \times 64$).
2. **Quantizzazione dell'intensità luminosa (Discretizzazione dei valori):** approssimare la luminanza media continua misurata da ciascun fotodiodo ($0 \dots 255$) a un numero finito di livelli discreti stabiliti dalla profondità di bit ($1\text{ bit} = 2$ livelli, $2\text{ bit} = 4$ livelli, fino a $8\text{ bit} = 256$ livelli).
3. **Compromesso Qualità / Memoria:** calcolare in tempo reale l'occupazione di memoria in bit e byte dell'immagine codificata.

---

## 🛠️ Come funziona l'attività in classe

L'interfaccia è strutturata in **due schede (Tab)** pensate per un'attività collaborativa a coppie (codifica su carta $\rightarrow$ trasmissione $\rightarrow$ decodifica su schermo):

### 1. Tab "Il Sensore (Codifica)"
* Lo studente seleziona in segreto una delle **4 scene integrate** (*Faro, Razzo, Robot, Tazza*) oppure carica una propria immagine (convertita automaticamente in scala di grigi).
* Imposta la dimensione della griglia ($6 \times 6$ o $8 \times 8$) e la profondità di bit ($1\text{ bit}$ o $2\text{ bit}$).
* Cliccando su ciascuna cella, legge sull'**Esposimetro Digitale** l'intensità luminosa media ($0\text{–}255$), la confronta con gli intervalli di soglia e riporta i codici numerici ottenuti su una griglia disegnata sul proprio foglio.

### 2. Tab "Lo Schermo (Decodifica)"
* Il compagno di banco riceve il foglio con la sola matrice numerica, imposta la griglia e i bit corrispondenti e inserisce i valori (cliccando sulle celle o digitando `0, 1, 2, 3` da tastiera con avanzamento automatico).
* Osserva l'immagine ricostruirsi pixel dopo pixel e può infine confrontarla con la **soluzione matematica ideale** e con la **scena originale**, esplorando tramite appositi cursori cosa accade aumentando risoluzione e profondità di bit (*Modalità Esplorazione HD*).

---

## 📄 Licenza e Utilizzo

Progetto rilasciato a **scopo esclusivamente educativo e didattico**. Liberamente utilizzabile, modificabile e condivisibile da docenti e studenti per attività di laboratorio in classe.
