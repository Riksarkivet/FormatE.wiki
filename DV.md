# Kodning
## Låst och olåst ljud
Samplingsklockan för såväl låst som olåst digital ljud ska vara synkroniserad med samplingsklockan för video.

För låst ljud måste frekvensen av ljudsamplingar vara exakt samma för varje bildruta eller antal bildrutor. För PAL (625/50) sammanfaller frekvensen av låsta ljudsamplingar i 32 eller 48 kHz med varje bildruta. För NTSC (525/59.94) sammanfaller frekvensen av låsta ljudsamplingar i 48 kHz med var 5:e bildruta. Andelen ljudsamplingar  över de 5 bildrutorna är nödvändigtvis inte jämnt fördelat. Frekvensen av låsta ljudsamplingar i 32 kHz sammanfaller med varje 15:e bildruta. En "ljudruta" motsvarar alltså 1, 5 respektive 15 bildrutor.[2] Ljudsamplingar i 44.1 kHz kan inte låsas eftersom samplingarna varken sammanfaller med PAL (625/50) eller med NTSC (525/59.54).
* Uttrycket ljudruta används av Adam Wilt för att koordinera ljudsamplingar med bildrutor eftersom inte alla TV-format och samplingsfrekvenser sammanfaller i heltal.

Att låsa samplingsklockan för ljud till samplingsklockan för video är emellertid dyrt. Alternativet är att låta ljudet vara "olåst". Det innebär att frekvensen av ljudsamplingar kan variera mellan +/- 25 per bildruta. Frekvensen av ljudsamplingarna kan bli snabbare eller långsammare för varje bildruta eller antal bildrutor men förblir synkroniserad med bildrutorna i överlag. Totalt tillåten förskjutning i olåst ljud är +/- 1/3 före eller efter en bildruta.

Vissa tillverkare har emellertid tolkat "olåst" som att samplingsklockan för ljud är fristående från samplingsklockan för video. Frekvensen av ljudsamplingar är alltså oberoende från bildrutor. Detta medför att frekvensen för ljudsamplingar blir regelbunden, eftersom ljudsamplingarna inte behöver justeras efter en bildruta eller ett antal bildrutor, men gör det samtidigt möjligt att en förskjutning av ljud kan i längden inträffa – särskilt om video och ljud bearbetas separat eller om samplingsfrekvensen inte är exakt, exempelvis, 48.009, 48.001 or 48.0005 kHz, vilket ackumuleras över tid och ger upphov till en förskjutning. Dessa fel kan emellertid endast inträffa vid inspelning, redigering eller framställning, såsom konvertering från exempelvis AVI Typ 1 till AVI Typ 2 eller QuickTime; ljudet i en korrekt framställd video kan annars inte förskjutas vid uppspelning.
* `Admin J. Wilt, the DV, "DVCAM & DVCPRO Formats,  Standards Documents", http://adamwilt.com/DV-FAQ-tech.html#Locked_vs_unlocked_audio (20170228).`

## YUV
DV tillämpar färgrymden YUV med kroma subsampling 4:1:1 för NTSC (525/59.94) och 4:2:0 för PAL (625/50). Komprimering eller dekomprimering av data med en annan färgrymd kräver en konvertering.

En konvertering från RGB till YUV medför dataförlust. En orsak till dataförlust är begränsningen av 8-bit precision vid exempelvis avrundningar. En annan orsak är nedsamplingen från 4:4:4 till 4:1:1 eller 4:2:0. En nedsampling kan resultera i artefakter, såsom, färgkanter (color edging) eller färgkladd vid flertal komprimering/dekomprimeringar. Beroende på metoden för konvertering kan artefakten vara mer eller mindre påtaglig.
* `Guy Bonneau, "DV vs MJPEG compression", 19980815, p. 1, http://adamwilt.com/DVvsMJPEG.html (20170228).`
