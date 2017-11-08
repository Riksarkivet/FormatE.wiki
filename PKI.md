# Definition
PKI (Public Key Infrastructure) eller "öppna nyckelsystemet" är ett system som inte har en klar definition, men kännetecknas av vissa utmärkande drag:
* utfärdandet av certifikatet är viktigt,
* distribution av certifikatet genom antingen en öppen katalogtjänst eller individuella utskick,
* möjlighet att spärra certifikat,
* kontrollmöjligheter av certifikatets status, exempelvis, kontrollera om den är spärrad,
* bestämt certifikatformat,
* samt, användarnas tillit till certifikatutfärdaren.

> `Prop. 1999/2000:117 s. 22` <br/>
> `Digital Signatures [2002] s. 53:1`

En PKI namnges efter metoden att organisera certifikatutfärdare, exempelvis, "hierar­k­isk PKI", "kors-certifikation PKI", eller "mesh PKI".

Den grundläggande principen är att en fysisk eller juridisk person, genom ett certifikat, associeras med ett "nyckelpar" [hemlig och offentlig nyckel]. En PKI utgörs i princip av certifikaten och certifikatutfärdarna, och den tillit användarna har för dessa.

# Certifikat
Ett certifikat associerar en fysisk eller juridisk person med ett nyckelpar. Certifikatet intygar att en digital signatur har framställts av ett nyckelpar som tillhör en specifik fysiska eller juridiska person, vanligtvis samma person som är utställt i signaturen.

Varje nyckelpar är unikt men tekniskt inte sammankopplat till någon särskild identitet. En mottagare som antingen inte har ett certifikat eller ett certifikat som inte är giltigt kan inte med säkerhet bedöma att signaturen har framställts av ett nyckelpar som tillhör sändaren. Vem som helst kan generera ett nyckelpar och hävda att den tillhör någon annan. Mottagaren behöver således verifiera att signaturen tillhör rätt utställare; vems nyckelpar har använts för att framställa en digital signatur?

Det följer att lösningen inte kan vara uteslutande teknisk, och kräver administrativ, juridisk och organisatorisk stöd.

Utfärdandet av certifikat introducerar en [betrodd] tredje part eller TTP (Trusted Third Party), en så kallad "certifikatutfärdare" eller CA (Certification Authority), som understödjer trans­aktionen mellan utställaren och mottagaren. Certifikatutfärdaren har ansvar att utfärda, hant­era och upphäva certifikat.

Ett certifikat intygar att ett nyckelpar härrör från en särskild fysisk eller juridisk person. Certifikatet är ant­ing­en digitalt signerat med certifikatutfärdarens hemliga nyckel, det vill säga, "själv-signerat" (self-certification eller self-signed certificate) eller en annan certifikatutfärdares hemliga nyckel.

> `Digital Signatures [2002] s. 61:2.

Tillit till certifikat förutsätter att den hemliga nyckeln inte obehörigen kopierats eller använts av någon annan.
