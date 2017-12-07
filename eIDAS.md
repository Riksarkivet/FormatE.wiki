# Inledning
Förkortningen eIDAS refererar till *Europaparlamentets och rådets förordning (EU) nr 910/2014 av den 23 juli 2014 om elektronisk identifiering och betrodda tjänster för elektroniska transaktioner på den inre marknaden och om upphävande av direktiv 1999/93/EG* [förordning (EU) nr 910/2014]. Förordningen och till den utfärdade genomförandeakter reglerar bland annat [elektronisk stämpel](#elektronisk-stämpel), [elektronisk tidsstämpel](#elektronisk-tidsstämpel), [elektronisk underskrift](#elektronisk-underskrift).

Syftet här är inte att redogöra förordningen. På denna sida återfinns istället en överblick av relevanta definitioner för att tydliggöra och avgränsa innebörden av termer och begrepp [i jämförelse med data- och informationstekniska uttryck](digitala-signaturer-och-elektroniska-underskrifter).

# Autentisering
Förordningen definierar autentisering som *en elektronisk process som gör det möjligt att bekräfta den elektroniska identifieringen för en fysisk eller juridisk person, eller ursprunget för och integriteten hos uppgifter i elektronisk form.* (art. 3.5).
# Avancerad Elektronisk Underskrift
## CAdES
## PAdES
## XAdES
# Avancerad Underskriftsbehållare
## ASiC
# Certifikat
Ett certifikat är *ett elektroniskt intyg som kopplar valideringsuppgifter för en elektronisk underskrift till en fysisk person och bekräftar åtminstone namnet eller pseudonymen på den personen* (art. 3.14), eller för elektroniska stämplar, *till en juridisk person och bekräftar namnet på den personen* (art. 3.29).

För avancerade elektroniska underskrifter (art. 3.11) är det ett krav att un­der­skriften är *unikt knuten till undertecknaren* (art. 26.a) och att *undertecknaren ska kunna id­enti­fie­ras genom den* (art. 26.b), medan för elektroniska stämplar (art. 3.26) gäller att stämpeln är *knuten uteslutande till skaparen* (art. 36.a) och att ska­paren *ska kunna identifieras genom det* (art. 36.b).

Förordningen anger endast "certifikat", men det kan underlätta att benämna dessa för "elektroniska certifikat" i syfte att särskilja dem från tekniska implementeringar av certifikat, vilka kan möjligtvis benämnas "digitala certifikat". För [digitala signaturer](digital-signatur) är det vanligt att ett [digitalt] certifikat knyter en undertecknare till en [digital signatur](digital-signatur) och därigenom bekräftar särskilda attribut såsom namn eller pseudonym.
## Kvalificerad certifikat
Kvalificerade elektroniska underskrifter (art. 3.12) och stämplar (art. 3.27) ska vara baserade på kvalificerade certifikat (art. 28.1 respektive art. 38.1), vilka definieras i bilaga I för elektroniska underskrifter (art. 3.15) och bilaga III för elektroniska stämplar (art. 3.30).
# Elektronisk dokument
Ett elektroniskt dokument är ett *innehåll lagrat i elektronisk form, i synner­het som ljud-, bild- eller audiovisuell inspelning* (art. 3.35) med rättslig effekt i enlighet med art. 46.
# Elektronisk signatur
Det tidigare gällande *Europaparlamentets och rådets direktiv 1999/93/EG av den 13 december 1999 om ett gemenskapsramverk för elektroniska signaturer*, och den svenska implementeringen av dir­ek­tivet, *lag (2000:832) om kvalificerade elektroniska signaturer*, använde uttrycket "elektroniska sig­naturer" för den formella benämningen till motsvarigheten av "egenhändig underskrift" i en dato­riserad miljö.

En elektronisk signatur tolkades mot då gällande rätt innefatta alla förfaranden som en utställare kunde använda för att elektroniskt ange sin signatur; allt från att skriva sitt namn i anslutning till en text såsom ett e-post-meddelande eller annat dokument, till att använda kryptografiska teknologier såsom asymmetriska nycklar.

I förordning (EU) nr 910/2014 används numera uttrycket [elektroniska underskrifter](#elektronisk-underskrift) istället för elektroniska signaturer i den svenska författningstexten.

# Elektronisk stämpel
En elektronisk stämpel är definierad i förordning (EU) nr 910/2014 som en metod för att säkerställa dataintegriteten och ursprunget av en elektronisk stämplad uppgift (art. 3.26).

## Historik
Under tiden den rättsliga definitionen av [elektronisk signatur](#elektronisk-signatur) var gällande användes "elektronisk stämpel" som en motsvarighet till en [elektronisk underskrift](#historik-1), vilket under denna tid åsyftade en "avancerad elek­tronisk signatur". Skillnaden mellan en "avancerad elek­tronisk signatur" och "elektronisk stämpel" var att en elektronisk stämpel kunde använd­as av en juridisk person. En "elektronisk stämpel" var tekniskt en [elektronisk signatur](#elektronisk-signatur) men implementerad så att signaturen uppnådde samma nivå som kraven som ställdes på en "avancerad elek­tro­nisk signatur". Anledningen för denna tekniska konstruktion var att en elektronisk signatur kunde användas av en fysisk såväl som en juridisk person, medan avancerade och kvalificerade elektroniska sig­na­tu­rer enbart kunde användas av en fysisk person.

## Avancerad elektronisk stämpel
En avancerad elektronisk stämpel är en [elektronisk stämpel](#elektronisk-stämpel) (art. 3.26) som är knuten uteslutande till skaparen av stämpeln (art. 36.a) och kan identifiera skaparen av stämpeln (art. 36.b), 
*skapat på grundval av uppgifter för skapande av elektroniska stämplar som stämpelns skapare med hög grad av tillförlitlighet under sin kontroll kan använda för skapande av elektroniska stämplar* (art. 36.c) och *kopplad till de uppgifter den avser på ett sådant sätt att alla efterföljande ändringar av uppgifterna kan upptäckas* (art. 36.d). Skapare av stämpeln ska vara en juridisk person (art. 3.24).

## Kvalificerad elektronisk stämpel
En kvalificerad elektronisk stämpel är en [avancerad elektronisk stämpel](avancerad-elektronisk-stämpel) (art. 3.27, 3.32, bilaga 2) men med ytterligare krav på hur stämpeln framställs (art. 3.32, bilaga 2) samt vara baserad på en [kvalificerad certifikat](#kvalificerad -certifikat) för elektroniska stämplar (art. 3.30, 3.29, bilaga 3).

# Elektronisk tidsstämpel
En elektronisk tidsstämpling är definierad i förordning (EU) nr 910/2014 som *uppgifter i elektronisk form som binder andra uppgifter i elektronisk form till en viss tidpunkt och därmed utgör bevis för att de senare uppgifterna existerade vid den tidpunkten* (art. 3.33). 

## Kvalificerad elektronisk tidsstämpling
En kvalificerad elektronisk tidsstämpling är en [elektronisk tidsstämpel](#elektronisk-tidsstämpel) (art. 3.34, 42) som binder *datumet och tiden till uppgifter så att möjligheten att uppgifterna ändras utan att det går att upptäcka rimligtvis kan uteslutas* (art. 42.1.a), *grundad på en korrekt tidskälla som är kopplad till [samordnad universaltid](UTC)* (art. 42.1.b) och *undertecknad med hjälp av en avancerad elektronisk underskrift eller förseglad med en avancerad elektronisk stämpel från den kvalificerade tillhandahållaren av betrodda tjänster eller genom en likvärdig metod* (42.1.c).

# Elektronisk underskrift
En elektronisk underskrift är definierad i förordning (EU) nr 910/2014 som *uppgifter i elektronisk form som är fogade till eller logiskt knutna till andra uppgifter i elektronisk form och som används av undertecknaren för att skriva under.* (art. 3.10).

Det bör noteras att elektronisk identifiering har definierats i förordningen som *"en process inom vilken personidentifieringsuppgifter i elektronisk form, som unikt avser en fysisk eller juridisk person eller en fysisk person som företräder en juridisk person, används."* (art. 3.1).
## Historik
Under tiden den rättsliga definitionen av [elektronisk signatur](#elektronisk-signatur) var gällande användes "elektronisk underskrift" som en motsvarighet till en "avan­cer­a­d elektronisk signa­tur". Syftet var att undvika förväxlingen mellan el­ek­troniska signaturer och kvalificerade elek­tro­niska signaturer vid tolkningen av lag­stift­ningen.

I RSV M 2003:24 (Grundläggande riktlinjer för myndigheternas användning av e-legitima­tion­er och elek­troniska underskrifter) var "elektronisk underskrift" definierad som en [synonym till] "avan­­cerad elek­tronisk signatur", medan "kvalificerad elektronisk signatur" tillämpades i sin ur­spr­­ungliga be­mär­kelse. Detta kan jämföras med hur riktlinjen definierade en elektronisk signatur: "En digital namn­teckning som inte behöver uppfylla myndigheternas krav på elektronisk under­­skrift".

I E-legitimationsnämndens modellbeskrivning av **Svensk e-legitimation** (20120409) användes "elektronisk underskrift" istället för "elektroni­ska signatur" i enlighet med SAMSET-projektets slutsatser om förväxlings­risken med andra typer av signaturer.
> Svensk e-legitimation s. 5:2

> Jfr SOU 2010:104 b. 10 a. 7, i för­arbe­t­en och lagkommentarer framkom en liknande uppfattning, *"att en underskrift ska vara elek­tron­isk"* hade tolkats [felaktigt] som om att det *måste* ha varit en kvali­fi­ce­r­ad elektronisk signatur.

## Avancerad elektronisk underskrift
En avancerad elektronisk underskrift är en [elektronisk underskrift](#elektronisk-underskrift) (art. 3.11) som är unikt knuten till en undertecknare (art. 26.a) och kan identifiera undertecknaren (art. 26.b), samt *skapad på grundval av uppgifter för skapande av elektroniska underskrifter som undertecknaren med hög grad av tillförlitlighet kan använda uteslutande under sin egen kontroll* och *kopplad till de uppgifter som den används för att underteckna på ett sådant sätt att alla efterföljande ändringar av uppgifterna kan upptäckas* (art. 26.d).

## Kvalificerad elektronisk underskrift
En kvalificerad underskrift är en [avancerad elek­tro­nisk underskrift](#avancerad-elektronisk-underskrift) (art. 3.12) men med ytterligare krav på hur underskriften framställs (art. 3.23, bilaga 2) samt ska vara baserad på en [kvalificerad certifikat](#kvalificerad-certifikat) för elektroniska underskrifter (art. 3.15, 3.14).
