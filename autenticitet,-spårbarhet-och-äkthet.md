# Inledning
En fundamental datateknisk utgångspunkt är att inga spår uppstår vid skrivning eller läsning av data för att fixera, redigera, radera eller återge information. Det finns vissa undantag där skrivning eller läsning kan lämna fysiska spår på hårdvara, såsom det tidigare binära tillståndet på en mag­netisk eller elektronisk lagringsenhet. Dessa undantag är emellertid svåra att observera utan särskild hårdvara eller mjuk­va­ra, samt förutsätter särskilda omständigheter.

Resultatet av skrivning eller läsning av data kan observer­as, men det uppstår ingen [kompletterande] data om
* _vad_ som har fixerats, redigerats, raderats eller återgivits,
* och _när_, _hur_ och av _vem_.

Understödjande mekanismer kan komplettera med information om _vad_, _när_, _hur_ och _vem_. Sådan information utgörs emellertid av data, och liksom annan data så framgår det inte 
* _vad_ som har fixerats, redigerats, raderats eller återgivits,
* och _när_, _hur_ och av _vem_.

Problemet är alltså rekursivt. Det följer att utan ett externt referenssystem är det in­te möjligt att bedöma _vad_ för information i ett digitalt format som hade fixerats, redigerats, ra­de­ra­ts eller återgivits, och _när_, _hur_ och av _vem_. 

Det finns ett antal metoder för att intyga tillför­litlig­heten av data eller information i helhet eller delar. Dessa me­toder kan förenklat beskrivas etablera externa referens­system genom särskilda tekniska kontrollmekanismer, vanligtvis kryptografiska me­ka­nis­mer. Metoderna utgår från modeller som konceptualiserar tillit i datorbaserade system, vanligtvis centrala eller distribuerade system, så kallade, [tillitsmodeller](tillitsmodell).

# Sammanhang
Det är viktigt att skilja mellan äkthet och autenticitet från ett allmänt rättsligt, arkivrättsligt, arkivteoretisk, och datatekniskt perspektiv.

| perspektiv          | fokus
| :------------------ | :-------------
| _allmänt rättsligt_ | Äktheten eller autenticiteten i ett rättsligt sammanhang värderas generellt efter sär­skilda rättsliga formkrav. En handling blir rättsligt relevant, det vill säga får en rättsverkan, när den exempelvis får en egenhändig underteckning. I detta sammanhang är handlingen "äkta", det vill säga att handlingen är autentiskt, om hand­ling­en omanipulerat härrör från den som framstår som utställare av handlingen. En handling som är undertecknad i falskt namn, vars innehåll har redigerats otillåtet eller är helt förfalskat kan inte vara "autentisk" eller "äkta".
| _arkivrättsligt_ | Arkivering inom den offentliga sektorn sker med stöd av gällande rätt. Handlingar som är allmänna, oavsett om de är "äkta" eller inte, ska bevaras i ursprungligt skick. I detta sammanhang är en allmän handling "äkta" eller "autentisk" när den är i ursprungligt skick.
| _arkivteoretiskt_ | Äktheten eller autenticiteten ur ett arkivteoretiskt perspektiv värderar kvarlevor från en särskild tid och plats, det vill säga att något faktisk fanns vid en tid­punkt, och är i den meningen är "äkta". En historisk förfalskad handling kan fortfaran­de vara en äkta histo­r­isk handling och av intresse rent forskningspolitiskt. I detta sammanhang kan däre­mot en handling från nutid förklädd till en histo­risk handling ses som "falsk".
| _datatekniskt_ | Från ett datateknisk perspektiv är "äkthet" eller "autenticitet" en fråga om tillför­litlig­heten av data eller information i helhet eller delar inom ramen för en [tillitsmodell](tillitsmodell).


