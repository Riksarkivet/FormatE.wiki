# Digital Video
# Kodning
## YUV
DV tillämpar färgrymden YUV med kroma subsampling 4:1:1 för NTSC (525/59.94) och 4:2:0 för PAL (625/50). Komprimering eller dekomprimering av data med en annan färgrymd kräver en konvertering.

En konvertering från RGB till YUV medför dataförlust. En orsak till dataförlust är begränsningen av 8-bit precision vid exempelvis avrundningar. En annan orsak är nedsamplingen från 4:4:4 till 4:1:1 eller 4:2:0. En nedsampling kan resultera i artefakter, såsom, färgkanter (color edging) eller färgkladd vid flertal komprimering/dekomprimeringar. Beroende på metoden för konvertering kan artefakten vara mer eller mindre påtaglig.[1]

# Källa
[1] `Guy Bonneau, "DV vs MJPEG compression", 19980815, p. 1, http://adamwilt.com/DVvsMJPEG.html (20170228).`