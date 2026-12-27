+++
title = "Toledo/Kaltura video's downloaden"
type = "default"
+++
1. Open de Developer Tools (`CMD/CTRL+SHIFT+I` of `F12`)
2. Ga naar het `Network` tabblad
3. Filter op `Fetch/XHR` requests
4. Speel de video af
5. Zoek een request die begint met `seg-` en klik erop
6. De `Request URL` zou er als volgt moeten uitzien: `https://cfvod.kaltura.com/scf/hls...`
7. Kopiëer deze, en vervang het `scf/hls` gedeelte door `pd`: `https://cfvod.kaltura.com/pd...`
8. Plak de link in een nieuw tabblad en je kan de video downloaden!

*(Van [https://stackoverflow.com/a/65671181](https://stackoverflow.com/a/65671181))*

> \[!caution\] Waarschuwing  
> Deze methode schendt mogelijks autheursrechten, en/of de gebruiksvoorwaarden van Toledo/Kaltura. Gebruik op eigen risico!

## Tags:

*Kaltura video downloaden, Kaltura video opslaan, Kaltura HLS video downloaden, Kaltura video via Developer Tools, Kaltura Request URL aanpassen, cfvod.kaltura.com downloaden, scf/hls vervangen door pd, Kaltura XHR requests vinden, seg- requests Kaltura, video downloaden via Network tabblad, Kaltura stream opslaan als mp4, Developer Tools video downloaden, Kaltura video lokaal opslaan, HLS stream downloaden Kaltura, Kaltura video URL omzetten, browser Developer Tools video opslaan, Kaltura video downloaden zonder extensie, Kaltura progressive download pd, netwerkverkeer inspecteren video downloaden, Kaltura video bronlink ophalen*