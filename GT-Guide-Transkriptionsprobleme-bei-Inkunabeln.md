# Transkriptionsprobleme bei Inkunabeln

## Unterscheidung Macron/Tilde

### Unterscheidung Macron/Tilde -> wichtig, oft ist im Originaltext kaum zu erkennen, was von beiden verwendet wurde.

![image](https://user-images.githubusercontent.com/26142921/153892788-bd02cdc6-7ef6-4b24-9eb3-93fef64c5b6a.png "Beispiel Tilde Macron?").


### Lösung:

Es empfiehlt sich, die Transkription im Level zwei zu erstellen. Aus diesem Grund wird in der Regel keine Unterscheidung vorgenommen, wenn das Zeichen mit der gleichen Bedeutung verwendet wird. Es wird eine Zeichenkombination aus dem Graphem und in der Regel aus einer übergestellte Tilde gebildet. Wenn eine Unterscheidung nicht möglich ist sowie es sich in allen Fällen um ein Kürzungsstrich handelt, ist die **übergestellte Tilde** zu verwenden. Dazu wird der Unicode `U+0303, COMBINING TILDE` genutzt

### Guidelines: 

* [allgemein Anmerkungen](https://ocr-d.de/de/gt-guidelines/trans/trNasalstrich.html)
* [general Note](https://ocr-d.de/en/gt-guidelines/trans/trNasalstrich.html)



## Handschriftliche Anmerkungen

### Sollen nachträglich angebrachte handschriftliche Anmerkungen (z. B. Seitenzahlen) aufgenommen werden?

Sollen handschriftliche Eintragungen/ neuzeitliche Seitenangaben mit aufgenommen werden?

### Lösung:

Bei Druckwerken werden handschriftliche Anmerkungen als `GraphicRegion type="handwritten-annotation` gekennzeichnet.

### Guidelines: 

* [allgemein Handschriftliche Anmerkungen](https://ocr-d.de/de/gt-guidelines/trans/trHandschrift.html)
* [general handwritten annotation](https://ocr-d.de/en/gt-guidelines/trans/trHandschrift.html)



##  Handschriftliche Textkorrekturen

### Handschriftliche Textkorrekturen mit transkribieren? 
  
### Lösung: 

Bei Druckwerken werden handschriftliche Textkorrketuren in der Regel nicht transkribiert.


## Zusammengesetzte Buchstaben im deutschen Text

### Zusammengesetzte Buchstaben im deutschen Text (w: i+v, k: l+r-rotunda) wie transkribieren.

### Lösung:


## Transkription in unterschiedlichen Bedeutungszusammenhängen

### Transkription, wenn ein Zeichen in unterschiedlichen Bedeutungszusammenhängen verwendet wird (z.B. z)

### Lösung:
Bei der Erstellung von GT wird weitestgehend von Bedeutungszusammenhängen unabhängig transkribiert. Jedoch kann davon abgewichen werden, wenn das Trainingsmaterial:

* für einen sehr spezielle Nutzung,
* für eine sehr homogene Sammlung von Dokumenten/Vorlagen vorgesehen ist.

Für die Nutzung solch eines GT sollten Metadaten darauf hinweisen, dass Zeichen in unterschiedlichen Zusammenhängen transkribiert wurden.


## Initiale

### Initiale mit transkribieren?

Wenn Initiale Teil des ersten Wortes ist, ohne Spatium anschließen aber dennoch Großbuchstabe?

### Lösung

Eine Initiale ist ein Anfangsbuchstabe, der am Beginn eines Kapitels oder Abschnitts steht. Dieser Buchstaben zeichnet sich durch seinen Schmuck, Verzierung oder durch seine vollständige andersartige Gestaltung gegenüber der verwendeten Schriftart aus.

![image](https://upload.wikimedia.org/wikipedia/commons/5/5a/Initialen.png "Beispiele")


Die Initiale sollte in der Regel immer Teil des ersten Wortes sein, (Anfangsbuchstabe). Die Transkription der Initiale ist ohne Spatium anzuschließen.

Die Initiale ist mit einer spezifizierten TextRegion auszuzeichnen.<br/>
`<TextRegion type="drop-capita>`

Bei diesem Beispiel handelt es sich nicht um eine Initiale.

![image](https://user-images.githubusercontent.com/26142921/154097805-dfcead43-a1a3-44a0-a7be-6098e0a99da3.png)

### Guidelines:
* [Initiale \(drop-capital\)](https://ocr-d.de/de/gt-guidelines/trans/lyInitiale.html)
* [Initial \(drop-capital\)](https://ocr-d.de/en/gt-guidelines/trans/lyInitiale.html)



## Beschädigungen

### Wie ist mit Wörtern umzugehen, die durch Beschädigungen der Vorlage (Löcher, Risse) unvollständig sind? 
Wenn das Wort dadurch gar nicht mehr identifizierbar ist?

### Lösung:

Beschädigungen der Vorlage (Löcher, Risse...) sind nicht die Regel, sondern eine Ausnahme. Damit mit dem Trainingsmaterial (GT) stabile und robust neuronale Netze trainiert werden können, ist dieses geringe Vorkommen zu beachten.<br/>
Wenn Schäden transkribiert werden sollten diese wenn möglich als &lt;NoiseRegion&gt; ausgezeichnet werden.<br/><br/>

### Guidelines:
* [Schäden, Schmutz, Verfärbungen, Rauschen](https://ocr-d.de/de/gt-guidelines/trans/lyRauschen.html)
* [Damage, Dirt, Stains, Noise](https://ocr-d.de/en/gt-guidelines/trans/lyRauschen.html)