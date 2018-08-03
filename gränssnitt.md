# Data
# Format
# Hårdvara
# Operativsystem
# Program
Ett gränssnitt till ett program representerar anrop och dess argument som kan kallas i ett program. Ett program kan ha stöd men inget gränssnitt för ett anrop. Ett anrop i ett program förutsätter därför ett gränssnitt.

Syftet med ett programgränssnitt är att bereda tillgång till programmets funktioner för en människa eller annat program för ett visst ändamål. Ett program kan ha ett generellt eller specifikt tillämpningsområde, en generell eller specifik användargrupp, eller en generell eller specifik utenhet. Gränssnittet kan vare mer eller mindre preciserat eller genomtänkt, och avse att uppfylla praktiska behov men även att exempelvis pröva nya idéer, experimentera, bedriva satir, skapa konst, eller utforska andra esoteriska användningsområden.

Ett program kan ha ett eller flera gränssnitt. Vanligt förekommande är exempelvis [CLI](cli), [GUI](gui), [HLI](hli), [TUI](tui), [VUI](vui), [WUI](wui). Dessa kan ses ur olika perspektiv. Ett programgränssnitt kan vara ämnad för vanliga eller professionella användare och kan ses som ett *användargränssnitt* ([UI](ui)). I detta syfte är exempelvis [CLI](cli) och [GUI](gui) mer eller mindre lämpliga eller bekväma gränssnitt för att kontrollera programmet. Ett gränssnitt kan i jämförelse bereda tillgång till användare men för utvecklingssyften och därmed ses det som ett *utvecklargränssnitt* ([API](api)). För detta syfte är [CLI](cli), länkanrop och funktionsanrop mer eller mindre lämpliga gränssnitt för att använda programmet som en modul eller beståndsdel i ett annat program, medan mindre, om inte alls, användbara är [GUI](gui), [TUI](tui), och [VUI](vui).

En användare kan använda gränssnittet för avsett syfte eller helt andra syften. Användarens *kunskaper och kreativa förutsättningar* sätter alltså den yttersta gränsen för vad som kan åstadkommas med programmets gränssnitt.

Gränssnittet till ett program är *andra program*, och ytterst de program som tillsammans utgör [operativsystemet](#operativsystem). Ett program kan exempelvis definiera ett [CLI](cli) men åtkomst till det gränssnittet sker vanligtvis genom ett annat gränssnitt, såsom en terminalemulator tillsammans med ett kommandotolksspråk, men kan även anropas direkt i en egen process från ett annat programmeringsspråk. För program som definierar ett [GUI](gui) är renderingen av gränssnittet beroende av exempelvis ett "fönstersystem".
