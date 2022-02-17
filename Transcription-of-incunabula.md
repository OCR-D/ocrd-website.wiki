<p>Questions about transcriptions are usually answered with rules in level 2. Also a reference to GT-Guideline is given.</p>
<p>Solutions to problems in transcription for GT are given below. These are generally usable, but in special cases (such as the creation of a very specific ground truth), individual solutions must be made when creating the transcription for GT. It is recommended that solutions always be consistent, uniform, and understandable.</p>
<table>
  <tr>
    <th>Question</th>
    <th>Answer</th>

  </tr>
  <tr>
    <td>Unterscheidung Macron/Tilde -> wichtig, oft ist im Originaltext kaum zu erkennen, was von beiden verwendet wurde<br/>
<img src="https://user-images.githubusercontent.com/26142921/153892788-bd02cdc6-7ef6-4b24-9eb3-93fef64c5b6a.png"/>
</td>
<td>
Level 2: Es wird eine Zeichenkombination aus dem Graphem und in der Regel aus einer übergestellte Tilde gebildet. Wenn eine Unterscheidung nicht möglich ist sowie es sich in allen Fällen um ein Kürzungsstrich handelt, ist die <b>übergestellte Tilde</b> zu verwenden. Dazu wird der Unicode <tt>U+0303, COMBINING TILDE</tt> genutzt
<br/><br/>
Guidelines: 
<ul><li>
<a href="https://ocr-d.de/de/gt-guidelines/trans/trNasalstrich.html">allgemein Anmerkungen</a></li>
<li><a href="https://ocr-d.de/en/gt-guidelines/trans/trNasalstrich.html">general Note</a></li></ul>
</td>
</tr>
<tr>
<td>
<ul>
<li>Nachträglich angebrachte handschriftliche Seitenzahlen aufnehmen?</li>
<li>Sollen handschriftliche Eintragungen/ neuzeitliche Seitenangaben mit aufgenommen werden?</li>
</ul>
</td>
<td>
Bei Druckwerken werden handschriftliche Anmerkungen als <tt>GraphicRegion type="handwritten-annotation</tt> gekennzeichnet.
<br/><br/>
Guidelines: 
<ul><li>
<a href="https://ocr-d.de/de/gt-guidelines/trans/trHandschrift.html">allgemein Handschriftliche Anmerkungen</a></li>
<li><a href="https://ocr-d.de/en/gt-guidelines/trans/trHandschrift.html">general handwritten annotation</a></li></ul></td>
</tr>
<tr>
<td>Handschriftliche Textkorrekturen mit transkribieren?</td>
<td>Bei Druckwerken werden handschriftliche Textkorrketuren in der Regel nicht transkribiert.</td>
</tr>
<tr>
<td>Zusammengesetzte Buchstaben im deutschen Text (w: i+v, k: l+r-rotunda) wie transkribieren.</td>
<td></td>
</tr>
<tr>
<td>Transkription, wenn ein Zeichen in unterschiedlichen Bedeutungszusammenhängen verwendet wird (z.B. z)</td>
<td>Bei der Erstellung von GT wird weitestgehend von Bedeutungszusammenhängen unabhängig transkribiert. Jedoch kann davon abgewichen werden, wenn das Trainingsmaterial:
<ul>
<li>für einen sehr spezielle Nutzung,</li>
<li>für eine sehr homogene Sammlung von Dokumenten/Vorlagen vorgesehen ist.</li>
</ul>
<p>Für die Nutzung solch eines GT sollten Metadaten darauf hinweisen, dass Zeichen in unterschiedlichen Zusammenhängen transkribiert wurden.</p>
</td>
</tr>
<tr>
<td>Initiale mit transkribieren? Wenn Initiale Teil des ersten Wortes ist, ohne Spatium anschließen aber dennoch Großbuchstabe?</td>
<td>
Eine Initiale ist ein Anfangsbuchstabe, der am Beginn eines Kapitels oder Abschnitts steht. Dieser Buchstaben zeichnet sich durch seinen Schmuck, Verzierung oder durch seine vollständige andersartige Gestaltung gegenüber der verwendeten Schriftart aus.<br/>
<br/>
<b>Beispiel:</b><br/>
<img src="https://upload.wikimedia.org/wikipedia/commons/5/5a/Initialen.png"/><br/>
Die Initiale sollte in der Regel immer Teil des ersten Wortes sein, (Anfangsbuchstabe). Die Transkription der Initiale ist ohne Spatium anzuschließen.<br/>
Die Initiale ist mit einer spezifizierten TextRegion auszuzeichnen.<br/>
<tt>&lt;TextRegion type="drop-capital"&gt;</tt><br/><br/>
Bei diesem Beispiel handelt es sich nicht um eine Initiale.<br/>
<img src="https://user-images.githubusercontent.com/26142921/154097805-dfcead43-a1a3-44a0-a7be-6098e0a99da3.png"/>
<br/><br/>
Guidelines:
<ul>
<li><a href="https://ocr-d.de/de/gt-guidelines/trans/lyInitiale.html">Initiale (drop-capital)</a>
</li>
<li>
<a href="https://ocr-d.de/en/gt-guidelines/trans/lyInitiale.html">Initial (drop-capital)</a>
</li>
</ul>
</td>
</tr>
<tr>
<td>Wie ist mit Wörtern umzugehen, die durch Beschädigungen der Vorlage (Löcher, Risse) unvollständig sind, insbesondere, wenn das Wort dadurch gar nicht mehr identifizierbar ist?</td>
<td>
Beschädigungen der Vorlage (Löcher, Risse...) sind nicht die Regel, sondern eine Ausnahme. Damit mit dem Trainingsmaterial (GT) stabile und robust neuronale Netze trainiert werden können, ist dieses geringe Vorkommen zu beachten.<br/>
Wenn Schäden transkribiert werden sollten diese wenn möglich als &lt;NoiseRegion&gt; ausgezeichnet werden.<br/><br/>
Guidelines:
<ul>
<li><a href="https://ocr-d.de/de/gt-guidelines/trans/lyRauschen.html">Schäden, Schmutz, Verfärbungen, Rauschen</a></li>
<li><a href="https://ocr-d.de/en/gt-guidelines/trans/lyRauschen.html">Damage, Dirt, Stains, Noise</a></li>
</ul>
</td>
</tr>
<tr>
<td>
<img src="https://user-images.githubusercontent.com/26142921/153895672-7ac71814-2b2c-4706-9132-033fedda9d53.png"/>
</td>
<td>nob̉</td>
</tr>
<tr>
<td>
<img scr="https://user-images.githubusercontent.com/26142921/153895695-0396f7ed-2c65-4aed-aef8-4f6b9d6efcc1.png"/>
</td>
<td>ↄ (U+2184)</td>
</tr>
<tr>
<td>
<img src="https://user-images.githubusercontent.com/26142921/153895720-d71eb5bc-36b6-4c97-9652-35fec07bccd8.png"/>
</td>
<td>ᶗ (U+1D97)</td>
</tr>
<tr>
<td>
<img src="https://user-images.githubusercontent.com/26142921/153895745-54e36c28-fbd0-4879-bb77-47dbd40476dd.png"/>
</td>
<td>ct</td>
</tr>
<tr>
<td>
<img src="https://user-images.githubusercontent.com/26142921/153895776-657f6e7e-eed3-4573-9a88-3efac15a3af4.png"/>
</td>
<td>ď<br/><br/>
Guideline:
    <ul>
        <li><a href="https://ocr-d.de/de/gt-guidelines/trans/trFremdsprache.html">Alphabete, Kürzungs- und Sonderzeichen</li>
        <li><a href="https://ocr-d.de/en/gt-guidelines/trans/trFremdsprache.html">Alphabets, Abbreviations and Special Characters</li>
    </ul>
    </td>
</tr>
<tr>
<td>
<img src="https://user-images.githubusercontent.com/26142921/153895799-b71b8c79-83ba-4029-8ffa-afa1014af282.png"/>
</td>
<td>ḋ (d + U+0307) </td>
</tr>
<tr>
<td>
<img src="https://user-images.githubusercontent.com/26142921/153895836-37da3b10-9c5a-4514-ad78-31cea9e13656.png"/>
</td>
<td>de</td>
</tr>
<tr>
<td>
<img src="https://user-images.githubusercontent.com/26142921/153895868-8367f5c3-8348-405b-9f35-c4ba36f9588b.png"/>
</td>
<td>h̓ (h + U+0313)</td>
</tr>
<tr>
<td>
<img src="https://user-images.githubusercontent.com/26142921/153895899-929263aa-5ba1-41de-92fe-efdb6822d328.png"/>
<img src="https://user-images.githubusercontent.com/26142921/153895930-a90a9b18-f18f-4260-93b0-80735e043a07.png"/>
</td>
<td>ĳ (U+0133)</td>
</tr>
<tr>
<td>
<img src="https://user-images.githubusercontent.com/26142921/153895960-f57d65ef-6c61-49df-9d54-0b255d622076.png"/>
</td>
<td>J</td>
</tr>
<tr>
<td>
<img src="https://user-images.githubusercontent.com/26142921/153895989-dc4b26be-ea4e-4ea0-8def-34a1522354ec.png"/>
</td>
<td>lʼ (l + U+U2BC)</td>
</tr>
<tr>
<td>
<img src="https://user-images.githubusercontent.com/26142921/153896020-fbd46b41-8960-4d4f-97dc-dc4e540124fd.png"/>
</td>
<td>ꝑ (U+A751)</td>
</tr>

<tr>
    <td><img src="https://i.imgur.com/XpSP7OF.png"/>
</td>
    <td>ꝓ (U+A753) </td>
    </tr>    
  <tr>
<td>
<img src="https://user-images.githubusercontent.com/26142921/153897349-751f61b4-0126-4bbf-8c00-2b32b20742e5.png"/>
</td>
<td>pͥ (p + U+0365)</td>
</tr>  
<tr>
<td>
<img src="https://user-images.githubusercontent.com/26142921/153897375-b55575c4-83c6-4f30-9ab9-0a1bd3360cd2.png"/>
</td>
<td>pp</td>
</tr>
<tr>
<td>
<img src="https://user-images.githubusercontent.com/26142921/153897411-4686c14a-3b5e-421a-b7f8-142db0a6817c.png"/>
<img src="https://user-images.githubusercontent.com/26142921/153897456-d2258299-fa78-48dc-b9a9-8d4583156dd8.png"/>

</td>
<td>ꝙ (U+A759)</td>
</tr>
<tr>
<td>
<img src="https://user-images.githubusercontent.com/26142921/153897495-9759e7a5-43df-4ac4-a1a6-074dd6dfc9fc.png"/>
</td>
<td>q̈ (q + U+0308) oder qͣ (q + U+0363) oder qᷓ (q + U+1DD3)</td>
</tr>
<tr>
<td>
<img src="https://user-images.githubusercontent.com/26142921/153897531-91c10821-1f0e-4dc4-af08-0168c9320d61.png"/>
</td>
<td></td>
</tr>
<tr>
<td>
<img src="https://user-images.githubusercontent.com/26142921/153897551-e1fffe8c-f04d-4bfe-a190-22e3e343d983.png"/>
</td>
<td></td>
</tr>
<tr>
<td>
<img src="https://user-images.githubusercontent.com/26142921/153897587-afdebcf2-6703-44db-8c82-d0c348b8f0f7.png"/>
</td>
<td></td>
</tr>
<tr>
<td>
<img src="https://user-images.githubusercontent.com/26142921/153897647-54a625db-12e7-45c0-8217-f45aac487843.png"/>
</td>
<td></td>
</tr>
<tr>
<td>
<img src="https://user-images.githubusercontent.com/26142921/153897689-dcdeee7b-f8d2-4efb-9e6b-927aeb61cec8.png"/>
</td>
<td></td>
</tr>
<tr>
<td>
<img src="https://user-images.githubusercontent.com/26142921/153897726-e6f4c4d7-cdf2-464b-9adf-49f6d53769b3.png"/>
<img src="https://user-images.githubusercontent.com/26142921/153897759-f1b6c0a6-eb5f-44c3-b7cd-69ca2b6461a4.png"/>
</td>
<td></td>
</tr>
<tr>
<td>
<img src="https://user-images.githubusercontent.com/26142921/153897781-0c2e6ac8-077f-4b84-b530-90306cc8921f.png"/>
</td>
<td></td>
</tr>
<tr>
<td>
<img src="https://user-images.githubusercontent.com/26142921/153897801-862afad5-d541-4548-9a12-010d243a2147.png"/>
</td>
<td></td>
</tr>
<tr>
<td>
<img src="https://user-images.githubusercontent.com/26142921/153900227-85be8623-0f34-4d0f-8e35-a10930ec2d1a.png"/>
</td>
<td></td>
</tr>
<tr>
<td>
<img src="https://user-images.githubusercontent.com/26142921/153900253-aba51e55-2b57-46da-8a34-e52bfbd77516.png"/>
</td>
<td></td>
</tr>
<tr>
<td>
<img src="https://user-images.githubusercontent.com/26142921/153900272-b5858a7f-53e7-4243-9ac0-514e089a7ac6.png"/>
</td>
<td></td>
</tr>
<tr>
<td>
<img src="https://user-images.githubusercontent.com/26142921/153900338-d69d80d6-66ae-4005-b127-cf26e93ac404.png"/>
<img src="https://user-images.githubusercontent.com/26142921/153900357-4476f4fb-b106-4f42-b85d-c63f910c0e6e.png"/>
<img src="https://user-images.githubusercontent.com/26142921/153900380-ba0d8903-b350-4280-8b9a-e6058a697a33.png"/>
<img src="https://user-images.githubusercontent.com/26142921/153900405-180964b8-ee4d-4942-acf3-f3fef482dcd8.png"/>
<img src="https://user-images.githubusercontent.com/26142921/153900443-5ed4c7a3-bc70-4438-abe0-e4f309585256.png"/>


</td>
<td></td>
</tr>
<tr>
<td>
<img src="https://user-images.githubusercontent.com/26142921/153900475-d29a5dd2-b5b1-4899-95db-a168768441e2.png"/>
</td>
<td></td>
</tr>
<tr>
<td>
<img src="https://user-images.githubusercontent.com/26142921/153900495-0bf5e477-47c2-42bd-bbbf-ac75cd2d7c63.png"/>
</td>
<td></td>
</tr>
<tr>
<td>
<img src="https://user-images.githubusercontent.com/26142921/153900519-419bc5d2-5894-44eb-85b4-1e93a54dae85.png"/>
</td>
<td></td>
</tr>
<tr>
<td>
<img src="https://user-images.githubusercontent.com/26142921/153900555-6738ca99-7f54-4f30-9922-631f660e9127.png"/>
</td>
<td></td>
</tr>
<tr>
<td>
<img src="https://user-images.githubusercontent.com/26142921/153900586-c6c8ab27-57d9-4308-b6af-79b084908f18.png"/>
</td>
<td></td>
</tr>
<tr>
<td>
<img src="https://user-images.githubusercontent.com/26142921/153900604-4414eb49-ec46-439e-a1a6-f168cb3a7572.png"/>
<img src="https://user-images.githubusercontent.com/26142921/153900631-198d6841-5d95-424b-baaf-ba6099b1d80c.png"/>

</td>
<td></td>
</tr>

</table>


