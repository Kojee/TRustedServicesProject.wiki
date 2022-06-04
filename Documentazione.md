# Windows   
## Installazione *Java Runtime Environment*
- Collegarsi al seguente sito di java https://www.java.com/it/download/
- Premere il pulsante **Download di Java**
- Accettare e avviare il download
- A download completato, eseguire il file `.exe` appena scaricato
- Premere `Sí`, `Installa` e infine `OK`
- Attendere finché il tutto venga installato e poi premere su `Chiudi` per chiudere la finestra

Verificare che le variabili d'ambiente siano state impostate:
1. Aprire il cmd
2. Eseguire `java -version`
3. Verificare che il comando venga riconosciuto

## Necessario solo per compilazione - Installazione *Java Development Kit*
- Premere il seguente link https://download.oracle.com/java/18/latest/jdk-18_windows-x64_bin.exe per avviare il download 
- Una volta terminato, aprire il pacchetto `.exe` appena scaricato
- Premere `Sì` in modo tale che avvenga l'installazione
- Premere `Next`
- Premere `Charge` se si vuole modificare la cartella di destinazione, altrimenti premere ancora `Next`
- Premere `Close`  

Verificare che le variabili d'ambiente siano state impostate:
1. Aprire il cmd
2. Eseguire `javac -version`
3. Verificare che il comando venga riconosciuto

## Impostare le variabili d'ambiente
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

All'interno della cartella, appena scaricata, è incluso il file `.jar` per eseguire il software. Nel caso in cui si voglia compilare il file sorgente per ricreare il file, eseguire le seguenti istruzioni:  
- posizionarsi con il CMD nella cartella della repository
- lanciare il comando `$ cd .\out\artifacts\TrustedServiceProject_jar\`
- lanciare il comando ~`$ jar cfm TrustedServiceProject.jar .\Manifest.txt *`~
verrà creato il file `TrustedServiceProject.jar`  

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
## Tramite Git
- inserire da riga di comando: `$ git clone https://github.com/Kojee/TRustedServicesProject.git`  
La cartella verrà scaricata automaticamente.  

## Tramite file ZIP
- Scaricare l'archivio zippato dal seguente link `https://github.com/Kojee/TRustedServicesProject/archive/refs/heads/main.zip`
- Estrarre la cartella  

# Compilazione
## Windows
### Maven
1. Scaricare maven da https://maven.apache.org/download.cgi (Scaricare il binary zip archive)
2. Estrarre il contenuto del file zip scaricato
3. Aggiungere la cartella bin contenuta nella cartella estratta alla variabile PATH
  - Ad esempio, se lo zip è stato estratto in C:\Program Files\, aggiungere alla variabile PATH la seguente stringa: `C:\Program Files\apache-maven-3.8.5\bin`
4. Navigare fino alla cartella principale del progetto
5. Eseguire `mvn package`
 - In caso il comando non venga riconosciuto, riavviare la shell
6. Eseguire `java -jar .\target\TrustedServiceProject-1.0.jar`

# Avvio del Software
## Esecuzione del file `.jar`
### Da CLI
- Dopo aver scaricato il sorgente del progetto, eseguire `cd .\TRustedServicesProject\`
- Eseguire `java -jar .\target\TrustedServiceProject-1.0.jar`
### Da file explorer
- Dopo aver scaricato il sorgente del progetto, navigare nella cartella `.\TrustedServicesProject\target\`
- Eseguire doppio-clic sul file `TrustedServiceProject-1.0.jar`






