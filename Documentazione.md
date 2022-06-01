# Windows   
## Installazione *Java Runtime Environment*
- collegarsi al seguente sito di java https://www.java.com/it/download/
- premere su `download di java`  
- accettare e avviare il download
>
- a download completato, aprire il pacchetto `.exe` appena scaricato
- premere `Sí`, `Installa` e infine `OK`
- attendere finché il tutto venga installato e poi premere su `Chiudi` per chiudere la finestra  

## Installazione *Java Development Kit*
- premere il seguente link https://download.oracle.com/java/18/latest/jdk-18_windows-x64_bin.exe per avviare il download 
- una volta terminato, aprire il pacchetto `.exe` appena scaricato
- premere `Sì` in modo tale che avvenga l'installazione
- premere `Next`
- premere `Charge` se si vuole modificare la cartella di destinazione, altrimenti premere ancora `Next`
- premere `Close`  

### Impostare le variabili d'ambiente
Per eseguire i file .jar conviene impostare le variabili d'ambiente di Windows
1. Aprire il menu `Start` di Windows
2. Aprire le `Impostazioni` e premere su `Sistema`
3. Andare in fondo alla pagina e premere su `Informazioni` nella colonna a sinistra
4. Andare in fondo alla pagina e premere su `Impostazioni di sistema avanzate`
5. Premere su `Variabili d'ambiente...`
6. Sotto `Variabili di sistema` premere due volte su `path` 
7. Premere su `Nuovo` 
8. Inserire l'indirizzo della cartella in cui è stato collocato il JDK
   1. Se non è stato modificata la cartella di destinazione durante l'installazione del JDK basta inserire `C:\Program Files\Java\jdk-18.0.1.1\bin`
   2. Altrimenti cercare la cartella in cui è stato collocato il JDK e copiare l'indirizzo della cartella
9. Premere su `OK`, ancora su `OK` e riavviare il sistema.  

# Mac
## Installazione *Java Runtime Environment*
- collegarsi al seguente link https://www.java.com/it/
- premere su `Download di Java`
- premere su `Accettate e avviate il download gratuito` in modo da ottenere il pacchetto d'installazione
- aprire il file `.dmg`
- premere due volte sul programma d’installazione contenuto al suo interno (ad es. `Java X update Y`) 
- premere sul pulsante `Apri`
- premere sul bottone `Installa` 
- concludere l’installazione del software inserendo, quando richiesto, la password del Mac e premendo il tasto `Invio` della tastiera
  
- aprire le `Preferenze di sistema`
- verificare che al suo interno ci sia l'icona di `Java`  

## Installazione *Java Development Kit* 
- collegarsi alla seguente pagina https://www.oracle.com/java/technologies/downloads/#jdk18-mac
   1. se si possiede un Mac dotato di processore **Intel**, premere sul link di download corrispondente alla voce `x64 DMG Installer`
   2. se si possiede un Mac dotato di chip della famiglia **Apple**, premere sul link di download corrispondente alla voce `Arm 64 DMG Installer`
- una volta scaricato il pacchetto d'installazione JDK, aprire con doppio click e premere sul file `.pkg` al suo interno
- premere su `Continua`
- premere su `Installa`
- immettere la `password di amministrazione` del Mac quando richiesta
- premere `Installa software` e premere `Chiudi`

# Linux 
## Installazione *Java Runtime Environment*
- verifica che JRE non sia già installato impartendo il comando da terminale `$ java -version`
   1. se viene visualizzato il messaggio `Command 'java' not found` allora java non è installato sul sistema  
- aggiornare i repository della distribuzione, per scaricare la versione più aggiornata dei pacchetti con il comando `$ sudo apt update`
- avviare l'installazione della JRE con il comando `$ sudo apt install default-jre`
- a questo punto riprovare il comando `$ java - versione` per verificare la corretta installazione e la versione del JRE

## Installazione *Java Development Kit*
- impartire il comando da terminale `$ sudo apt install default-jdk` 
- verificare la corretta installazione e la versione con il comando `$ javac - version`

# Download codice sorgente
## Tramite Git Bash
- inserire da riga di comando su Git Bash il seguente codice: `$ git clone https://github.com/Kojee/sweng_exam_project.git`  
La cartella verrà scaricata automaticamente.  

## Tramite file ZIP
- scaricare dal seguente link `https://github.com/Kojee/sweng_exam_project/archive/refs/heads/main.zip` ed estrarre la cartella  

### Compilazione 
All'interno della cartella, appena scaricata, è incluso il file `.jar` per eseguire il software. Nel caso in cui si voglia compilare il file sorgente per ricreare il file, eseguire le seguenti istruzioni:  
- posizionarsi con il CMD nella cartella della repository
- lanciare il comando `$ cd .\out\artifacts\TrustedServiceProject_jar\`
- lanciare il comando ~`$ jar cfm TrustedServiceProject.jar .\Manifest.txt *`~
verrà creato il file `TrustedServiceProject.jar`  

# Avvio del Software
## Esecuzione del file `.jar`
- tramite riga di comando lanciare `$ java -jar TrustedServiceProject.jar` per avviare il software 
- oppure avviare il file `.jar` solo cliccandoci sopra    

# Realizzazione del Software
## Use Cases