# Rasoterra · aggiornamenti

Il gioco legge `versione.json` da qui (raw.githubusercontent.com, ramo `main`) una volta al giorno.
Il repository deve essere **pubblico**, altrimenti il gioco non riesce a leggerlo.

Per pubblicare una versione nuova (es. 1.72):
1. Crea una release con tag `v1.72` e allega `Rasoterra_1.72.apk` e `Rasoterra_PC_1.72.zip`.
2. In `versione.json` cambia `ver`, i due link (v1.72) e `sha256` (impronta SHA-256 dell'APK).
L'APK deve essere firmato con la stessa chiave (rasoterra-release.jks) e avere un versionCode più alto.
