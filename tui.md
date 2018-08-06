# Inledning
Ett text-baserat användargränssnitt (TUI) är en metod för att anropa ett program, och dess funktioner, genom tangentbord, med stöd för kortkommandon, och/eller någon form av pekdon såsom mus, penna eller finger. Programmets funktioner och parametrar representeras och struktureras genom text eller tecken i en terminal-emulator, som kan kompletteras med en kommandotolk. Förenklat, ett TUI är i princip ett [GUI](gui), men vars grafiska representationer är uppbyggt av text och tecken, som kan ha stöd för ett [CLI](cli), men interaktionen behöver nödvändigtvis inte vara sekventiell.

>[Wikipedia](http://en.wikipedia.org/wiki/Text-based_user_interface) (20160816) använder _Text-based user interface_, _Textual User Interface_ och _Terminal User Interface_, men saknar källhänvisning. Av diskussionen (Terminology problem in introductory sentence) till artikeln framgår det att _Text User Interface_ kan tekniskt åsyfta något annat än _Text-based User interface_. Tills en mer tydligare källa påträffas bör den nuvarande definitionen och använda terminologin vara praktiskt adekvat med hänvisning till faktiska exempel.

![AlsaMixer (1.0.27.2), en volymkontroll/ljudmixer i terminalemulatorn Konsole (2.13.2).](.image/alsamixer_1.0.27.2_playback_capture.png)
> AlsaMixer (1.0.27.2), en volymkontroll/ljudmixer i terminalemulatorn Konsole (2.13.2). Gränssnittet är uppbyggt av text och tecken och accepterar indata från pekdon såsom rullning från mushjul för att ändra volymnivå.

![nano (2.2.6), en texteditor, i terminalemulatorn Konsole (2.13.2).](.image/nano_2.2.6_example.png)
> Texteditorn "nano" (2.2.6) i terminalemulatorn Konsole (2.13.2). Gränssnittet består av en nedre meny, samt ett antal andra funktioner, vilka aktiveras uteslutande genom kortkommandon. Rullning från mushjul flyttar in­mat­nings­markören upp och ner.

![Resultatet av en konvertering av en rasterbild till text med libcaca (2.13.2) i terminalemulatorn Konsole (2.13.2).](.image/libcaca_riksarkivets_logo_png2utf8.png)
> Samma teknik kan användas för att återge bilder och filmer i en terminalemu­lator. Riks­arki­v­ets logotyp konverterat fr­ån PNG till UTF-8 -teck­en med libcaca. Notera storleken på logotypen, genom att jäm­föra med terminalemulatorns övre meny, för att logotypen ska återges i en acceptabel kvalité.