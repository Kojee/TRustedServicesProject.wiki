TODO:
1. Come installare e lanciare il software
    - Spiegare passo passo come installare il Java Runtime Environment https://www.java.com/it/download/manual.jsp
    - Spiegare come scaricare il codice sorgente dalla repo => `git clone https://github.com/Kojee/sweng_exam_project.git` o scaricando lo zip https://github.com/Kojee/sweng_exam_project/archive/refs/heads/main.zip
    - Passo opzionale se l'utilizzatore vuole compilare il sorgente:
        - Come caricare il JDK: https://www.oracle.com/java/technologies/downloads/
        - Come compilare il sorgente per creare un file jar. I file sorgente si troveranno nella cartella /src/main/java. Quindi dopo aver scaricato il sorgente ed essersi posizionati con il CMD nella cartella della repository, lanciando il comando ` cd .\out\production\TrustedService\ && jar cfm TrustedService.jar .\Manifest.txt *`, dovrebbe venir creato un file `TrustedService.jar`
    - Come eseguire il .jar: da cmd `java -jar .\out\artifacts\TrustedServiceProject_jar\TrustedServiceProject.jar`
2. Panoramica realizzazione
    1. Puoi prendere un po' le note presenti nei vari diagrammi e fare un riassunto. Se ci sono dubbi chiedi pure. Aggiungiamo poi una parte relativa alla realizzazione concreta del programma e alla stesura di test.
3. Riutilizzazione librerie esistenti:
    - GSON per parsing risultato richieste HTTP
    - JUnit per unit test
    - Swing per composizione GUI
