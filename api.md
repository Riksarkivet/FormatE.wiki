# Inledning
<img align="right" src="https://imgs.xkcd.com/comics/api.png" alt="Comic, 'API Documentation'">

Ett applikationsprogrammeringsgränssnitt (API) är ett abstrakt uttryck för att integrera med ett program genom ett konkret gränssnitt. En omkastad bokstavlig beskrivning är att ett API är ett *gränssnitt* för att underlätta anrop, särskilt *programmatiskt*, till ett program – *applikationen*.

> Randall Munroe, [xkcd](https://xkcd.com/), [API](https://xkcd.com/1481/), ([Creative Commons Attribution-NonCommercial 2.5 License](https://creativecommons.org/licenses/by-nc/2.5/)).

| Avseende | Beskrivning
| --- | -----------
| Program | Kärnan är programmet, eller applikationen, som kan utföra en eller flera funktioner. För att aktivera dessa funktioner måste ett anrop skickas till programmet. Ett program kan exempelvis ha en funktion för att framställa ett format, vilket i ett grafiskt gränssnitt kan representeras genom ikonen för ”Spara som ...”, medan ett API kan definiera tillgång till funktionen genom anrop av funktionen `save_as()`.
| Gränssnitt | Det kan finnas en eller flera metoder för att anropa funktionen eller funktionerna. Dessa metoder är det konkreta gränssnittet till funktionen eller funktionerna, det vill säga, hur anropet kommuniceras till programmet, eller vad programmet "lyssnar efter". Gränssnittet kan exempelvis vara [CLI](cli), [HTTP(S)](http), JNI, IPC, SO.
| Programmatiskt | Anrop till gränssnittet sker vanligtvis programmatiskt, det vill säga, i kod vid programmeringen i ett programmeringsspråk. Ett API kan emellertid ta form genom olika teknologier, vilket innebär att ett anrop inte nödvändigtvis behöver vara programmatiskt avseende kod och programmeringsspråk, ett exempel är [HLI](hli) där anrop sker genom URI, det vill säga, ”länkar”.

Som huvudregel är ett API en teknisk konstruktion, men eftersom det kan innefatta [HLI](hli), vilka kan användas för att navigera en webbsida, är en mer användarorienterad användning möjligt. Detta kan jämföras med [CLI](cli) som är i princip ett användargränssnitt, men som kan användas som ett [API](api).
