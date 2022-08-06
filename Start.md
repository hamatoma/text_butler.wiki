# Zielsetzung
Textbutler ist eine GUI-Applikation, die es erlaubt, Text zu filtern oder zu manipulieren.

Die Verarbeitung erfolgt in "Puffern", die Art der Verarbeitung wird in einer "Kommandozeile" in Textform angegeben.

Die Kommandos erlauben normalerweise die Angabe eines Eingabepuffers und eines Ausgabepuffer.

Es gibt vordefinierte Puffer, es können aber weitere Puffer definiert werden.

## Beispiel
Im Puffer "input" werden drei Zeilen eingetragen: 
<pre>Joe,2,usr
Ada,3,usr
Bob,1,adm
</pre>
In der Kommandozeile wird eingetragen:
<pre>filter what="adm"
</pre>
Bedeutung: es sollen nur Zeilen, die "adm" enthalten, ausgegeben werden.

Nachdem auf "Execute" gedrückt wurde, erscheint im Puffer "output":
<pre>Bob,1,adm
</pre>
In der Komandozeile wird eingetragen (":
<pre>sort how="w3,n2" separator=","
</pre>
Das bedeutet: Sortiere wortweise, berücksichtige Spalte 3, danach Spalte 2, wobei Spalte 2 numerisch zu sortieren ist ("n"), Worte werden mit "," getrennt.

Nachdem auf "Execute" gedrückt wurde, erscheint im Puffer "output":
<pre>Bob,1,adm
Joe,2,usr
Ada,3,usr
</pre>
Weitere Beispiele sind bei der Beschreibung der einzelnen Kommandos vorhanden.
