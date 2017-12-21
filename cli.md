# Inledning
Ett kommandotolksgränssnitt är en metod för att anropa ett pro­g­ram med textkommandon genom ett programmeringsspråk, eller program, vanligtvis benämnt ett tolk­ningsprogram (Command-line Inter­preter), bear­bet­nings­pro­g­ram (command processor), eller ett "skal­program" (shell), vilket anropas genom exem­pel­vis en terminal-emulator. All inte­rak­tion rep­re­sen­t­eras som hu­vu­d­regel i form av text. Många terminal-emulatorer stödjer viss återgivning av fär­g­er.

>Brian W. Kernighan, Rob Pike, The UNIX Programming Environment, Bell Laboratories Murray Hill, New Jersey, 1984, s. 94, "The shell is actually a programming language: ...", s. 99, "The UNIX shell isn't typical of command in­ter­preters: although it lets you run commands in the usual way, because it is a programming language it can ac­com­plish much more.", s. 100, "... [The C Shell] has less of the programming convenience; it is more an inter­ac­ti­ve command interpreter than a programming language. In particular, it is not possible to pipe into or out of control flow constructs.", s. 133, "Although most users think of the shell as an interactive command interpreter, it is really a programming language in which each statement runs a command. Because it must satisfy both the interactive and pro­gramming aspects of command execution, it is a strange language, shaped as much by history as by design.".

> Hans Lunell, Datalogi – begreppen och tekniken, a. 6.2, Kommunikation med operativsystemet, Skalprogram, s. 119. Studentlitteratur 1994, Lund.

<figure>
<img title="example"
     alt='Unix skalprogrammet "Bash" redo att tolka textkommandon i terminalemulatorn Konsole (2.13.2).'
     src="../blob/master/.wiki/konsole_2.13.2_capture_terminal.png" align="center" width="100%" height="100%" />
    <figcaption>Unix skalprogrammet <i>Bash</i> redo att tolka textkommandon i terminalemulatorn <i>Konsole</i> (2.13.2).</figcaption>
</figure>
<figure>
<img title="example"
     alt='Unix skalprogrammet "Bash" redo att tolka textkommandon i terminalemulatorn XTerm(297).'
     src="../blob/master/.wiki/xterm_297_capture_terminal.png" align="center" width="100%" height="100%" />
    <figcaption>Unix skalprogrammet <i>Bash</i> redo att tolka textkommandon i terminalemulatorn <i>XTerm(297)</i>.</figcaption>
</figure>
All interaktion sker vanligtvis sekventiellt, det vill säga, varje anrop bearbetas innan nästa anrop, eller efter ett svar från programmet. Dessa anrop kan kombineras i mer avancerade flöden genom di­ver­se metoder, mest utmärkande i Unix/Linux är användandet av vertikalled (`pipes`), vilket är emel­l­er­tid en funktion av tolkningsprogrammet och inte programmets gränssnitt.
<figure>
<img title="example"
     alt='Ett enkelt exempel där Firefox anropas för exekvering med argumentet att öppna Riksarkivets webbzon. Jfr anropa funktionen för att besöka en adress i ett GUI.'
     src=".image/konsole_2.13.2_capture_firefox_url.png" align="center" width="100%" height="100%" />
    <figcaption>Ett enkelt exempel där programmet webbläsaren <i>Firefox<i> anropas för exekvering med argumentet att öppna Riksarkivets webbzon. Jfr anrop av samma funktionalitet för att besöka en adress i ett [GUI](gui).</figcaption>
</figure>