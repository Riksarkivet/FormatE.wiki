# Inledning
Ett kommandotolksgränssnitt (CLI) är en metod för att anropa ett pro­g­ram med textkommandon genom ett programmeringsspråk, eller program, vanligtvis benämnt ett tolk­ningsprogram (Command-line Inter­preter), bear­bet­nings­pro­g­ram (command processor), eller ett "skal­program" (shell), vilket anropas genom exem­pel­vis en terminal-emulator. All inte­rak­tion rep­re­sen­t­eras som hu­vu­d­regel i form av text. Många terminal-emulatorer stödjer viss återgivning av fär­g­er.

>Brian W. Kernighan, Rob Pike, The UNIX Programming Environment, Bell Laboratories Murray Hill, New Jersey, 1984, s. 94, "The shell is actually a programming language: ...", s. 99, "The UNIX shell isn't typical of command in­ter­preters: although it lets you run commands in the usual way, because it is a programming language it can ac­com­plish much more.", s. 100, "... [The C Shell] has less of the programming convenience; it is more an inter­ac­ti­ve command interpreter than a programming language. In particular, it is not possible to pipe into or out of control flow constructs.", s. 133, "Although most users think of the shell as an interactive command interpreter, it is really a programming language in which each statement runs a command. Because it must satisfy both the interactive and pro­gramming aspects of command execution, it is a strange language, shaped as much by history as by design.".

> Hans Lunell, Datalogi – begreppen och tekniken, a. 6.2, Kommunikation med operativsystemet, Skalprogram, s. 119. Studentlitteratur 1994, Lund.

![Unix skalprogrammet "Bash" redo att tolka textkommandon i terminalemulatorn Konsole (2.13.2).](.image/konsole_2.13.2_capture_terminal.png)
> Unix skalprogrammet *Bash* redo att tolka textkommandon i terminalemulatorn *Konsole* (2.13.2).

![Unix skalprogrammet "Bash" redo att tolka textkommandon i terminalemulatorn XTerm(297).](.image/xterm_297_capture_terminal.png)
> Unix skalprogrammet *Bash* redo att tolka textkommandon i terminalemulatorn *XTerm(297)*.

All interaktion sker vanligtvis sekventiellt, det vill säga, varje anrop bearbetas innan nästa anrop, eller efter ett svar från programmet. Dessa anrop kan kombineras i mer avancerade flöden genom di­ver­se metoder, mest utmärkande i Unix/Linux är användandet av vertikalled (`pipes`), vilket är emel­l­er­tid en funktion av tolkningsprogrammet och inte programmets gränssnitt.

![Ett enkelt exempel där Firefox anropas för exekvering med ett argument att öppna Riksarkivets webbzon. Jfr anropa funktionen för att besöka en adress i ett GUI.](.image/konsole_2.13.2_capture_firefox_url.png)
> Ett enkelt exempel där programmet webbläsaren *Firefox* anropas för exekvering med ett *argument* att öppna Riksarkivets webbzon. Jfr anrop av samma funktionalitet för att besöka en adress i ett [GUI](gui).

# Interaktiv session
Det finns inget som hindrar att ett program tillämpar en mer interaktiv session, såsom alternativa val, eller en särskild "kommandotolk" för ett specifikt program.

> Mendel Cooper, Advanced Bash-Scripting Guide, a. 36.1. Interactive and non-interactive shells and scripts, 20140310, http://tldp.org/LDP/abs/html/intandnonint.html (20160830).

> Se exempelvis http://docs.python.org/3/tutorial/interpreter.html, http://dev.mysql.com/doc/refman/5.7/en/mysql.html (20160830).

![Exempel på en interaktiv session där pro­g­ram­met, GnuPG, stegvis efterfrågar infor­ma­ti­on och val av in­ställ­nin­g­ar.](.image/konsole_2.13.2_capture_gnupg_interactive_session_wizard.png)
> Exempel på en interaktiv session där pro­g­ram­met, GnuPG, stegvis efterfrågar infor­ma­ti­on och val av in­ställ­nin­g­ar.

![Exempel på en interaktiv session som "liknar en sedvanlig kommandotolk" men särskilt anpassat för prog­rammet i fråga, i det här fallet Python, vilket under­lät­t­ar interak­tio­n­en med programmet.](.image/konsole_2.13.2_capture_python_interactive_session_cli.png)
> Exempel på en interaktiv session som "liknar en sedvanlig kommandotolk" men särskilt anpassat för prog­rammet i fråga, i det här fallet Python, vilket under­lät­t­ar interak­tio­n­en med programmet.

# Kombinerade gränssnitt
En CLI kan återge grafiska symboler eller ikoner i en ter­mi­nal-emulator. Beroende på metod och omfattning kan gränssnittet angränsa eller helt övergå till att uppfattas som en [GUI](gui) eller [TUI](tui). En [interaktiv session](#interaktiv-session) kan exempelvis acceptera indata från mus eller annan pekdon, vilket kan medföra att gränssnittet betraktas mer som ett [TUI](tui).

![TermKit var ett projekt som tog fram ett pro­to­typ för en ny typ av terminal emulator. Projektet ver­kar vara nerlagt.](.image/termkit_download.png)
> Projektet [TermKit](http://github.com/unconed/TermKit) arbetade med att ta fram en pro­to­typ för en ny typ av terminal-emulator. Projektet ver­kar vara nerlagt; [projektledaren Steven Wittens berättar på reddit bakgrunden till projektets avtagande (~2012)](http://reddit.com/r/programming/comments/137kd9/18_months_ago_termkit_a_nextgeneration_terminal/c71iiec).

!["Xiki" är ett annat exempel på ett projekt som försöker ta fram en ny typ av terminal emulator.](.image/xiki_download.png)
> "Projektet [Xiki](http://xiki.org) är ett annat exempel på ett försök att ta fram en ny typ av terminal-emulator.

![Programmet "Terminology", under projektet "En­light­e­n­ment", är en terminal emulator som utnyttjar "Li­n­ux fra­me­buffer".](.image/terminology_download.png)
> Programmet [Terminology](http://www.enlightenment.org/about-terminology), framtaget under projektet [En­light­e­n­ment](https://www.enlightenment.org/), är en terminal-emulator som utnyttjar [Li­n­ux fra­me­buffer](http://en.wikipedia.org/wiki/Linux_framebuffer).