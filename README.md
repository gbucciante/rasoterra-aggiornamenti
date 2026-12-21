# Rasoterra · aggiornamenti

Qui ci sono solo il file della versione e le build da scaricare (niente sorgenti).
Il gioco legge `versione.json` (ramo `main`) una volta al giorno. Il repository deve restare **pubblico**.

Per pubblicare una versione nuova (es. 1.73):
1. Metti in `scarica/` i file `Rasoterra_1.73.apk` e `Rasoterra_PC_1.73.zip` (e togli quelli vecchi).
2. In `versione.json` cambia `ver`, i due link e `sha256` (impronta SHA-256 dell'APK).
L'APK deve essere firmato con la stessa chiave e avere un versionCode più alto.
