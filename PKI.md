# Definition
PKI (Public Key Infrastructure) eller "öppna nyckelsystemet" är ett system som inte har en klar definition, men kännetecknas av vissa utmärkande drag:
* utfärdandet av certifikatet är viktigt,
* distribution av certifikatet genom antingen en öppen katalogtjänst eller individuella utskick,
* möjlighet att spärra certifikat,
* kontrollmöjligheter av certifikatets status, exempelvis, kontrollera om den är spärrad,
* bestämt certifikatformat,
* samt, användarnas tillit till certifikatutfärdaren.

> Prop. 1999/2000:117 s. 22.

> Digital Signatures [2002] s. 53:1.

En PKI namnges efter tillitsmodellen för att organisera certifikatutfärdare, exempelvis, [hierar­k­isk PKI](#hierarkiskt), [kors-certifikation PKI](#korsvist), [mesh PKI](#mesh), [bro PKI](#bro).

Den grundläggande principen är att en fysisk eller juridisk person, genom ett certifikat, associeras med ett "nyckelpar" [hemlig och offentlig nyckel]. En PKI utgörs i princip av certifikaten och certifikatutfärdarna, och den tillit användarna har för dessa.

# Arkivering och återskapande av nycklar
Ett certifieringsorgan kan erbjuda "arkivering" av nycklar i syfte att återställa förlorade nycklar. Med "arkivering" åsyftas "lagring", och inte en arkivrättsligt innebörd. En nyckel som används för digital signering bör emellertid aldrig arkiveras.

> Digi­tal Signatures [2002] s. 74:4. 

# Attributauktoritet
En attributauktoritet (AA - Attribute Authority) utställer attributcertifikat som binder en eller flera attribut till en identitet. Attributen certifierar identitetens behörighet. Detta kan exempelvis vara den funktion eller roll som identiteten har i en organisation med den juridiska behörighet som tillåter att en juridisk hand­ling eller åtgärd kan vidtas, såsom fullmakt att binda organisation till ett avtal. Attributs­auktoriteter upprättas vanligtvis inom organisationer, vilka bäst vet varje individs behörighet inom organisationen. Attributscertifikat kan också ha korta giltighetsperioder, exempelvis vara giltig en­d­ast för en dag.

> ETSI TS 101 733 V2.2.1 (2013-04) b. C, a. C.3.4.

> ETSI TS 101 903 V1.4.2 (2010-12) a. 7.2.8.

# Certifikat
Ett certifikat kan tekniskt särskiljas som ett "digitalt certifikat" jämfört med "certifikat" i ett rättsligt certifikat; [elektroniska certifikat](eIDAS#certifikat). Ett digitalt certifikat kan användas för identifiering eller [digital signering](#digital-signatur).

## Digital signatur
Ett certifikat för en digital signatur associerar en fysisk eller juridisk person med ett nyckelpar. Certifikatet intygar att en digital signatur har framställts av ett nyckelpar som tillhör en specifik fysiska eller juridiska person, vanligtvis samma person som är utställt i signaturen.

Varje nyckelpar är unikt men tekniskt inte sammankopplat till någon särskild identitet. En mottagare som antingen inte har ett certifikat eller ett certifikat som inte är giltigt kan inte med säkerhet bedöma att signaturen har framställts av ett nyckelpar som tillhör sändaren. Vem som helst kan generera ett nyckelpar och hävda att den tillhör någon annan. Mottagaren behöver således verifiera att signaturen tillhör rätt utställare; vems nyckelpar har använts för att framställa en digital signatur?

Det följer att lösningen inte kan vara uteslutande teknisk, och kräver administrativ, juridisk och organisatorisk stöd.
## Certifikatutfärdare
Utfärdandet av certifikat introducerar en [betrodd] tredje part eller TTP (Trusted Third Party), en så kallad "certifikatutfärdare" eller CA (Certification Authority), som understödjer trans­aktionen mellan utställaren och mottagaren. Certifikatutfärdaren har ansvar att utfärda, hant­era och upphäva certifikat.

Ett certifikat intygar att ett nyckelpar härrör från en särskild fysisk eller juridisk person. Ett certifikat skyddar inte mot ett certifierat hemlig nyckeln som obehörigen kopierats och använts av någon annan.

> Digital Signatures [2002] s. 61:2.

# Certifieringsförfarande
Ett certifieringsförfarande (CPS - Certification Practice Statement) är en beskrivning av hur certifikatutfärdaren praktiskt gör för att tillämpa och uppfylla sin certifikat­­policy.

> Statskontorets rapport 2003:13 s. 21, 90.

# Certifikatpolicy
En certifikatpolicy är en omfattande och principiell beskrivning av hur [certifikatutfärdaren](#certifikatutfärdare) arbetar och de åtgärder som tas för att säkra och skapa tillit till sina certifikat.

> Statskontorets rapport 2003:13 s. 21, 90.

# Certifikatets livscykel
Ett certifikat måste ha en begränsad livstid. Följande steg är möjliga i certifi­kat­ets livscykel efter utfärdande: förnyande, förfallande eller upphävande.

> Digital Signatures [2002] s. 65:3-2.

# Certifikatsförråd
I ett certifikatsförråd (Certificate Repository) återfinns alla certifikat utfärdade av cer­ti­fikat­utfärdaren lagrade på en logiskt plats, exempelvis i en databas. Förrådet kan fungera som en central lagrings­plats för alla offentliga nycklar, och även alla upphävda certifikat.

> Digital Signatures [2002] s. 65.

# Förteckning över återkallade certifieringsutfärdare
En förteckning över återkallade certifikatutfärdare (CARL - Certifi­ca­te Authority Revocation List) används för att säkerställa att alla certifikatutfärdare för signaturen var giltiga vid tidpunkten för signerin­g­en.

> ETSI TS 101 733 V2.2.1 (2013-04) b. C, a. C.4.2.

# Förteckning över återkallade certifikat
En förteckning över återkallade certifikat (CRL - Certificate Revo­ca­tion List) innehåller information om giltigheten av certifikat. Förteckningen används för att säkerställa att certifikatet för signaturen var giltig vid tidpunkten för signering.

> ETSI TS 101 733 V2.2.1 (2013-04) b. C, a. C.4.1-C.4.1.1.

En förteckning över återkallade certifikat upprätthålls av en certifikatutfärdare efter att certi­fikatet antingen markerats som ogiltigt i eller borttagits från platsen där certifikaten för­varats. Problemet är att förteckningarna publiceras inom specifika intervaller, och ett nyckelpar som inte längre är tillförlitlig är fortfarande i "giltig" tills förteckningen uppdaterats.

> Digital Signatures [2002] s. 82:3. Protokoll har föreslagits för att möjliggöra förfrågningar om ett certifikats status: [OCSP (Online Certificate Status Protocol)](#uppkopplat-certifikatstatusprotokoll) i RFC 2560, och SCVP (Simple Certificate Validation Protocol).

> S.ä. ETSI TS 101 733 V2.2.1 (2013-04) b. C, a. C.4.1.1.

# Hemliga nycklar
En certifikatutfärdare kan utfärda hemliga nycklar, men dessa bör inte användas för signaturer, utan möjligtvis för kryptering av innehåll [kon­fi­dentialitet]; hemliga nycklar bör alltid genereras på klient-sidan och inte på server-sidan. Jämför dock [roaming certifikat](#roaming-certifikat).

> Digital Signatures [2002] s. 74:3-4.

# Hårda och mjuka certifikat
Ett "hårt certifikat" är ett certifikat utfärdat för en hemlig nyckel som är bundet till ett fy­siskt objekt, exempelvis ett "kort", vilket ska förhindra kopiering av den hemliga nyckeln. Ett "mjukt certifikat" är ett certifikat utfärdat för en hemlig nyckel som är förvarad, exempelvis, som en [datafil](datafil) på en hårddisk, vilket kan kopieras.

# Hårda och mjuka nycklar
En "hårt nyckel" är en hemlig nyckel som är bunden till ett fysiskt objekt, tillverkad enligt strikta metoder, exempelvis "smarta kort", vilket ska skydda mot olika former av attacker. En "mjuk nyckel" är en hemlig nyckel som är förvarad, exempelvis, som en [datafil](datafil) på en hårddisk.

> Prop. 1999/2000:117 s. 23.

# Registreringsauktoritet
Ett registreringsauktoritet kan definieras som ansvarig för att autentisera och validera inkom­ma­n­­de begäran om certifikat. Ett registreringsauktoritet kan uppställas som en fysisk resurs för att hant­era en logisk fördelning av arbetsuppgifter som annars sköts av certifikatutfärdaren, vilket av­last­ar certifikatutfärdarens arbetsbörda. En certifikatutfärdare kan således uppställa en eller flera registreringsauktoriteter som hanterar själva certifikatsprocessen mot allmänheten.

>  Digital Signatures [2002] s. 64.

# Roaming certifikat
Ett certifikat som är "roaming" (Roaming Credentials) lagras krypterat på en central server och hämtas säkert av användaren till den lokala klienten vid exempelvis signering eller kryptering/dekryptering av data.

> Digital Signatures [2002] s. 75:1.

# Tidstämpelsauktoritet
En tidstämpelsauktoritet är en pålitlig källa som kan förse ett givet hashvärde med en tid­stäm­p­el. En tidstämpel består av ett signerat information med det hashvärdet som signerats [stäm­plats], vem som har utfört signeringen [tidstämplingen] av hashvärdet, och tidpunkten för stämpeln. Detta bevisar att det tidstämplade informationen existerade före tidpunkten för stämpling.

> ETSI TS 101 733 V2.2.1 (2013-04) b. C, a. C.4.3.

> ETSI TS 101 903 v1.4.2 (2010-12) a. 7.1.4.

# Tillitsmodeller
Certifikat bygger på den tillit användarna har hos certifikatutfärdaren, och följaktligen för dess utfärdade certifikat. Frågan är om den tillit en certifikatutfärdare åtnjuter kan omfatta en an­nan certifikatutfärdare. Anledningen till att man vill använda flera certifikatutfärdare för att hant­era certifikat kan vara allt från de dataresurser som krävs, till de administrativa problem som upp­står, för att hantera större antal certifikat. En lösning är att sprida ut hantering av certifi­kat mel­­lan olika certifikatutfärdare.

Ett certifikat är ant­ing­en digitalt signerat med certifikatutfärdarens hemliga nyckel, det vill säga, "själv-signerat" (self-certification eller self-signed certificate) eller med en annan certifikatutfärdares hemliga nyckel.

Det finns alltid ett ursprungligt certifikat -- "rot-certifikatet" -- som antingen utgör "huvudcerti­fika­t­et" mellan certifikatutfärdaren och användarna eller utgör grunden för mer komplicerade certifi­kat-strukturer mellan flera certifikatutfärdare. Rot-certifikatet är, som andra certifikat, antingen själv-signerat eller signerat av en annan certifikatutfärdare.

I ett hierarkiskt certifikat-struktur utgör ett rot-certifikat grunden för andra certifikatutfärdare som använder rot-certifikatet, eller certifikat härledda från rot-certifikatet, för att utfärda ytter­ligare certifikat istället för att "själv-signera" certifikat. Inom denna hierarki kan användarens tillit knytas till en gemensam grund; rot-certifikatet.

Frågan är hur man kan koppla ihop flera certifikat från olika rot-certifikat. En användare kan all­tid medge tillit till varje certifikat eller rot-certifikat. Det kan emellertid bli betungande för an­v­än­d­aren att hantera alla certifikat.

Det finns tre modeller till förfogande för att utvidga tillit från en certifikatutfärdare till en annan eller andra certifikatutfärdare, och där den senare modellerna försöker hantera problemen som upp­står med de tidigare modellerna: [hierar­k­iskt](#hierarkiskt), [kors-certifikation](#korsvist), [mesh-certifikat](#mesh), [bro-certifikatutfärdare](#bro).

## Hierarkiskt
I en hierarkisk modell finns en certifikatutfärdare som utfärdar alla certifikat, vilka kan certifiera andra  certifikatutfärdare. 

## Korsvist
I en korsvis modell sker en kors-certifikation (cross-certification) där en certifikatutfärdare (X) utfärdar ett certifi­kat för en annan certifikatutfärdares (Y) certifikat eller rot-certifikat, samtidigt som den certifi­ka­t­utfärdaren (Y) utfärdar motsvarande certifikat eller rot-certifikat till den första certifikat­ut­färdaren (X).

Problemet med en korsvis modell är att det utfärdade certifikatet kan fortsätta "kors-certifieras" mellan flera certifikatutfärdare, bortom vad som ursprungligen var tänkt av den första certifi­kat­utfärdaren, samtidigt som användaren förväntas lita på att alla certifikat som inkluderats ge­n­om denna kors-certifiering är pålitliga. Det vill säga, om två certifikatutfärdare certifierar vara­n­dra kan den ena certifikatutfärdaren certifiera ytterligare en certifikatutfärdare som det and­ra certifikatutfärdares användare kommer att acceptera som en pålitlig certifikatutfärdare. Det anses inte vara praktiskt att uppställa regler mellan certifikatutfärdarna i syfte att enbart "vidare-kors-certifiera" under vissa omständigheter.

De andra två modellerna, [mesh](#mesh) och [bro](#bro), försöker hantera prob­lem­et som uppstår med den kors-certifiering.

## Mesh
I en mesh -modell måste samtliga certifikatutfärdare måste certifiera varandra; "mesh-certifiering". Om två certifikatutfärdare certifierar varandra får den ena certifikatutfärdaren inte certifiera en ny certi­fi­katutfärdare förrän den andra certifikatutfärdaren också certifierat den nya certi­fi­kat­utfärdaren, och den nya certifikatutfärdaren måste i sin tur certifiera de andra två certifi­kat­utfärdarna. Det betyder att det samtliga certifikatutfärdare måste certifiera alla andra certifikat­utfärdare innan de släpps in i certifikatsnätverket. Problemet är att dessa typer av mesh-nät­verk snabbt blir svårhanterliga eftersom certifikaten växer geometriskt när antalet certifikat­utfärdare växer linjärt.

Den tredje modellen [bro](#bro) försöker hantera problemet som uppstår vid [kors-certifiering](#korsvist) och mesh-certifikat.
## Bro
I en bro -modell finns en "bro-certifikatutfärdare" (Bridge CA) som är en central anknytningspunkt för samtliga certifikat­utfärd­are att certifiera sig mot genom att följa bro- certifikatutfärdarens regler. Bro-certifikat­ut­färd­aren är inte en certifikatutfärdare som vänder sig mot användarna utan organiserar enb­art certifikatutfärdarna.

> Digital Signatures [2002] s. 75-78.

# Uppkopplat certifikatstatusprotokoll
Ett uppkopplat certifikatstatusprotokoll (OCSP - Online Certi­ficate Status Protocol) definierar ett gränssnitt för att anropa certifikatutfärdaren efter status för ett certifikat vid validering. Gensvaret används för att säkerställa att certifikatet för signaturen var giltig vid tidpunkten för signeringen.

Protokollet möjliggör för användare att kontroller vilket status ett certifikat har för vid en given tidpunkt. Det kan jämföras med [Förteckning över återkallade certifikat](#f%C3%B6rteckning-%C3%B6ver-%C3%A5terkallade-certifikat) som endast informerar om senast kända status för ett certifikat.

Ett anrop om ett certifikats status genom protokollet ger en respons om certifikatets status. Status­meddelanden arkiveras inte av någon aktör så det faller på verifieraren av en signatur att statusmeddelanden lagras korrekt.

> ETSI TS 101 733 V2.2.1 (2013-04) b. C, a. C.4.1.2).
