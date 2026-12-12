# Datalogger 9 – app Android (CoreS3 + WT1/WT2/WT3)

## Contenuto
- index.html, src/main.js: l'app
- firmware/datalogger_cores3.ino: firmware da caricare sul CoreS3 (serve per i comandi nuovi)
- .github/workflows/apk.yml: GitHub crea l'APK da solo

## Come ottenere l'APK
1. Carica tutti i file (anche la cartella .github) nel repository GitHub, sostituendo i vecchi.
2. Scheda Actions → attendi la spunta verde → scarica "Datalogger9-apk" → installa app-debug.apk.

## Connessione
Come la tua vecchia app: si connette solo quando premi il pulsante, nessuna riconnessione automatica.
L'ora viene inviata da sola alla prima connessione se il sensore non ce l'ha.

## Connessione persa
Compare "Riconnetti a ...": si ricollega all'ultimo sensore senza la finestra di scelta.
La microSD del sensore continua a registrare anche senza telefono.

## Comandi verso il sensore
12 QNH · 13 calibrazione WT (maschera WT1=1, WT2=2, WT3=4) · 14 aggiorna batterie · 15 modalità (0 completo, 1 solo WT)
16 segna evento (colonna "evento" = 2 nel CSV) · 17 pacchetto unico da 205 byte (se il telefono ha MTU grande)

## Dati al telefono, 10 volte al secondo
- MTU grande (Android di solito sì): un'unica notifica 0x30 = pacchetto principale 148 byte + aggiuntivo 56 byte
- altrimenti blocchi da 19 byte: 0x20-0x22 (WT3, quota assoluta, QNH, batterie, eventi, spazio SD) e poi 0-7
La tua app vecchia continua a funzionare: ignora i blocchi 0x20-0x22 e non chiede il pacchetto unico.

## Icona
assets/icon-only.png (icona classica), assets/icon-foreground.png + icon-background.png (icona adattiva Android).
Per cambiarla sostituisci questi file (1024x1024) e rifai la build.
