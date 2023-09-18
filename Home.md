# Beschreibung

Mit dem Plugin ist es möglich, via SVDRP eine Statusanzeige an das OSD zu senden.

# Bilder
![image](https://github.com/vdr-projects/vdr-plugin-bgprocess/assets/3519517/22282043-f9bc-496a-a576-fb8ad70a0182)
![image](https://github.com/vdr-projects/vdr-plugin-bgprocess/assets/3519517/d67da76b-eee4-49f3-ae82-525c8ad2a3e0)

# SVDRP Befehle

Syntax wie folgt.

<pre>
<NAME> <STARTTIME> <PROZENTZAHL> <BESCHREIBUNG>
</pre>

* '''NAME''' = Anzeige im [[OSD]] (links)
* '''STARTTIME''' = Identifier, für jeden weiteren Aufruf
* '''PROZENTZAHL''' = Wert für den Statusbalken
* '''BESCHREIBUNG''' = Anzeige im [[OSD]] (rechts)

Einfaches Beispiel:

<pre>
shell> TIMESTAMP=$(date +%s)
shell> svdrpsend.pl plug bgprocess process test $TIMESTAMP 1 test
shell> svdrpsend.pl plug bgprocess process test $TIMESTAMP 10 test
shell> svdrpsend.pl plug bgprocess process test $TIMESTAMP 101 test
</pre>

Letzte Zeile beendet den entsprechenden Status.
