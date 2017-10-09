# Kodning
## Artefakter
* Se http://www.adamwilt.com/DV-FAQ-tech.html#ArtifactsDescribed
> DV artifacts [Pix: Artifacts] come in three flavors: mosquito noise, quilting, and motion blocking. Other picture defects [Pix: Defects] encountered are dropouts and banding (a sign of tape damage or head clogging). ...

För några exempel 
* http://adamwilt.com/pix-artifacts.html
* http://adamwilt.com/pix-defects.html
* S.ä. http://ece.uwaterloo.ca/~z70wang/publications/HVEI14.pdf
## DCT
DV tillämpar den förlustgivande komprimeringsformatet [DCT](../blob/master/dct.md). Det finns många algoritmer för att beräkna DCT, vilka antingen överväger precision mot beräkningshastighet eller tvärtom. Den s.k. "Blåa boken" (Blue Book) specificerar precisionen av algoritmen för DCT i syfte att maximera noggrannhet, men vid implementering av kodek är det möjligt att justera hastighet före precision; inte alla kodek som följer specifikationen.

> Den "Blåa boken" är inte längre tillgänglig, men samma information ska framgå av specifikationen för DV.

I DV tillämpas DCT på varje video-bildruta (frame). Metoden benämns I-Frame, Iframe, Intraframe, eller [Intra-frame prediction](../blob/master/intraframe.md). Är bildrutan sammanvävd ([interlaced](../blob/master/interlaced.md)) tillämpas DCT på båda två "fälten" (fields) som utgör bildrutan. Detta kan jämföras med MJPEG som liksom DV tillämpar DCT på varje bildruta, men efter att ha sammanslagit de två sammanvävda fälten. Ett problem är att fälten kan utgöras av väsentlig annorlunda data, särskild om bildrutan fångar rörelse, vilket resulterar i att tillämpningen av DCT blir ineffektivt. Skillnaden mellan fälten, även om inte sammanslagna, försvårar effektiv komprimering med DCT.

> The standard DCT will produce a lot of inflated AC coefficients (related to the spurious high-frequency vertical detail caused by the differing interleaved fields) which are very difficult to compress efficiently even with high quantization values.
`Guy Bonneau, DV vs MJPEG compression, 19980815, p. 2, http://adamwilt.com/DVvsMJPEG.html (20170228).`

För att effektivisera DCT vid variation av data mellan två fält i en bildruta inför DV en ny metod. Den ursprungliga metoden (8-8-DCT) tillämpar DCT på en 8x8 block. Den nya metoden spretar upp och lappar ihop fälten (deinterlace) som två självständiga 4x8 block. DCT tillämpas sedan på varje block (2-4-8-DCT). Specifikationen för DV beskriver hur en kodek kan gå tillväga för att identifiera om 8-8-DCT eller 2-4-8-DCT har tillämpats i syfte att tillämpa korrekt dekomprimering. Specifikationen för DV anger däremot inte hur en kodek ska gå tillväga för att välja att tillämpa 8-8-DCT eller 2-4-8-DCT. Algoritmer för att avgöra vilken metod som är mest effektivt för varje bildruta är proprietära och varierar mellan implementeringar av kodek.

> Most algorithms use a motion estimation technique to determine which DCT mode to use. It is also quite possible to use a brute force technique: computing both DCT modes and using the one that gives the less inflated AC coefficients. Discriminating between the 2 DCT modes really gives a software codec a hard time, and is in some part responsible for the longer time it takes to compress a frame than to decompress it. A good DCT mode algorithm should choose the appropriate DCT mode most of the time. This could provide an overall gain in compression space up to 10% or higher, and thus provide a better overall artifact-free picture. `Guy Bonneau, DV vs MJPEG compression, 19980815, p. 2, http://adamwilt.com/DVvsMJPEG.html (20170228).`

I DV kan varje bildruta ha 1350 kvantiseringsvärden (quantization values) jämfört med MJPEG som endast kan ha "1". Tillgängliga kvantiseringsvärden beräknas genom att bildrutan delas upp i 270 segment, vilka delas upp i 5 områden, s.k. "macroblock"; varje block kan tilldelas en egen kvantiseringsvärde. Det innebär att DV kan finjustera varje del av en bildruta jämfört med MJPEG med samma överföringshastighet.

Det framgår inte av DV hur själva kvantiseringsvärdet ska beräknas. Algoritmer för att välja kvantiseringsvärde är komplexa, proprietära och varierar mellan implementerade kodek. Hur en kodek väljer kvantiseringsvärde kan bidra eller motverka uppkomsten av artefakter.

> `Guy Bonneau, DV vs MJPEG compression, 19980815, http://adamwilt.com/DVvsMJPEG.html (20170228).`

## Låst och olåst ljud
Samplingsklockan för såväl låst som olåst digital ljud ska vara synkroniserad med samplingsklockan för video.

För låst ljud måste frekvensen av ljudsamplingar vara exakt samma för varje bildruta eller antal bildrutor. För PAL (625/50) sammanfaller frekvensen av låsta ljudsamplingar i 32 eller 48 kHz med varje bildruta. För NTSC (525/59.94) sammanfaller frekvensen av låsta ljudsamplingar i 48 kHz med var 5:e bildruta. Andelen ljudsamplingar  över de 5 bildrutorna är nödvändigtvis inte jämnt fördelat. Frekvensen av låsta ljudsamplingar i 32 kHz sammanfaller med varje 15:e bildruta. En "ljudruta" motsvarar alltså 1, 5 respektive 15 bildrutor. Ljudsamplingar i 44.1 kHz kan inte låsas eftersom samplingarna varken sammanfaller med PAL (625/50) eller med NTSC (525/59.54).

> Uttrycket ljudruta används av Adam Wilt för att koordinera ljudsamplingar med bildrutor eftersom inte alla TV-format och samplingsfrekvenser sammanfaller i heltal.

Att låsa samplingsklockan för ljud till samplingsklockan för video är emellertid dyrt. Alternativet är att låta ljudet vara "olåst". Det innebär att frekvensen av ljudsamplingar kan variera mellan +/- 25 per bildruta. Frekvensen av ljudsamplingarna kan bli snabbare eller långsammare för varje bildruta eller antal bildrutor men förblir synkroniserad med bildrutorna i överlag. Totalt tillåten förskjutning i olåst ljud är +/- 1/3 före eller efter en bildruta.

Vissa tillverkare har emellertid tolkat "olåst" som att samplingsklockan för ljud är fristående från samplingsklockan för video. Frekvensen av ljudsamplingar är alltså oberoende från bildrutor. Detta medför att frekvensen för ljudsamplingar blir regelbunden, eftersom ljudsamplingarna inte behöver justeras efter en bildruta eller ett antal bildrutor, men gör det samtidigt möjligt att en förskjutning av ljud kan i längden inträffa – särskilt om video och ljud bearbetas separat eller om samplingsfrekvensen inte är exakt, exempelvis, 48.009, 48.001 or 48.0005 kHz, vilket ackumuleras över tid och ger upphov till en förskjutning. Dessa fel kan emellertid endast inträffa vid inspelning, redigering eller framställning, såsom konvertering från exempelvis AVI Typ 1 till AVI Typ 2 eller QuickTime; ljudet i en korrekt framställd video kan annars inte förskjutas vid uppspelning.

> `Admin J. Wilt, the DV, "DVCAM & DVCPRO Formats,  Standards Documents", http://adamwilt.com/DV-FAQ-tech.html#Locked_vs_unlocked_audio (20170228).`

## YUV
DV tillämpar färgrymden YUV med kroma subsampling 4:1:1 för NTSC (525/59.94) och 4:2:0 för PAL (625/50). Komprimering eller dekomprimering av data med en annan färgrymd kräver en konvertering.

En konvertering från RGB till YUV medför dataförlust. En orsak till dataförlust är begränsningen av 8-bit precision vid exempelvis avrundningar. En annan orsak är nedsamplingen från 4:4:4 till 4:1:1 eller 4:2:0. En nedsampling kan resultera i artefakter, såsom, färgkanter (color edging) eller färgkladd vid flertal komprimering/dekomprimeringar. Beroende på metoden för konvertering kan artefakten vara mer eller mindre påtaglig.

> `Guy Bonneau, "DV vs MJPEG compression", 19980815, p. 1, http://adamwilt.com/DVvsMJPEG.html (20170228).`
