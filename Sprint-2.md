**Program specifikation**
Der ønskes et bygningsadministrationssystem, hvori bygninger og deres associerede sensorer og aktuatorer kan administreres.Bygninger der skal repræsenteres i systemet indeholder sensorer og aktuatorer. Hver bygning kan være associeret med flere sensorer og/eller aktuatorer.Det skal i systemet være muligt at se en oversigt over bygninger og det skal være muligt at se de sensorer og aktuatorer der er associeret med hver bygning i systemet.Der findes overordnet set to typer af sensorer: En temperatursensor, hvorfra der kan læses en temperatur for en given bygning (eller for et givent sted i denne bygning), og en CO2 sensor der kan måler CO2 niveauet for bygningen (eller for et givent sted i denne bygning).Det skal være muligt at tilføje og fjerne sensorer og aktuatorer fra en bygning, ligesom det skal være muligt at tilføje eller fjerne bygninger fra systemet.

**Krav specifikation**
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-3d8fd922-7fff-49cc-2ff5-318dfcac9707"><div dir="ltr" style="margin-left:0pt;" align="left">

Krav ID | Navn | Beskrivelse
-- | -- | --
F01 | Tilføjelse af bygning | Det skal være muligt at tilføje en bygning til systemet. En bygning er kendetegnet ved et unikt navn,
F02 | Fjernelse af bygning | Det skal være muligt at fjerne en bygning fra systemet, hvorved sensorer og aktuatorer associeret med bygningen også fjernes.
F03 | Tilføjelse af sensor | Det skal være muligt at tilføje en sensor til systemet og associere denne med en bygning. En sensor er kendetegnet ved et unikt navn, en type (CO2/Temperatur) og dens nuværende værdi. Værdien er indtil videre bare en dummyværdi, da der i dette system ikke skal interfaces mod hardware.
F04 | Fjernelse af sensor | Det skal være muligt at fjerne en given sensor fra systemet, hvorved den fjernes fra den bygning som den er associeret med.
F05 | Hent sensor værdi | Det skal være muligt at hente værdien for en given sensor.
F06 | Tilføjelse af aktuator | Det skal være muligt at tilføje en aktuator til systemet og associere denne med en bygning. En aktuator er kendetegnet ved et unikt navn, en type (kun ventilation indtil videre), og dens nuværende setpunkt.
F07 | Fjernelse af aktuator | Det skal være muligt at fjerne en given aktuator fra systemet, hvorved den fjernes fra den bygning som den er associeret med.
F08 | Ændring af aktuatorværdi | Det skal være muligt at ændre setpunkts-værdien for en aktuator.
F09 | Hent aktuatorværdi | Det skal være muligt at udlæse setpunktsværdien for en given aktuator.
F10 | Liste over bygninger | Det skal være muligt at hente en liste over bygninger der er tilføjet til systemet.
F11 | Liste over sensorer | Det skal være muligt at hente en liste over sensorer associeret med en given bygning.
F12 | Liste over aktuatorer | Det skal være muligt at hente en liste over aktuatorer associeret med en given bygning.
F13 | System | Der skal være et bygningsadministration system, der indeholder en list af bygninger.

</div><br /></b><!--EndFragment-->
</body>
</html>


**Verb/Noun analyse**

Der **ønskes** et _bygningsadministrationssystem_, hvori _bygninger_ og deres **associerede** _sensorer_ og _aktuatorer_ **kan** **administreres**. _Bygninger_ der skal **repræsenteres** i _systemet_ indeholder _sensorer_ og _aktuatorer_. Hver _bygning_ **kan** **være** **associeret** med flere _sensorer_ og/eller _aktuatorer_. Det **skal** i _systemet_ være muligt at **se** en _oversigt_ over _bygninger_ og det **skal** være muligt at **se** de _sensorer_ og _aktuatorer_ der er **associeret** med hver _bygning_ i _systemet_. Der **findes** overordnet set to _typer_ af _sensorer_: En _temperatursensor_, hvorfra der **kan** **læses** en _temperatur_ for en given _bygning_ (eller for et givent _sted_ i denne **bygning**), og en _CO2-sensor_ der **kan** **måler** CO2 _niveauet_ for _bygningen_ (eller for et givent _sted_ i denne _bygning_). Det **skal** **være** muligt at **tilføje** og **fjerne** _sensorer_ og _aktuatorer_ fra en _bygning_, ligesom det **skal** **være** muligt at **tilføje** eller **fjerne** _bygninger_ fra _systemet_.

**Verbs**: Ønskes, associerede, administreres, repræsenteres, skal, se, findes, kan, læses, måler, tilføje, fjerne, være.

_Nouns_: bygningsadministrationssystem, bygninger, sensorer, aktuatorer, systemet, oversigt, typer, temperatursensor, temperatur, sted, CO2-sensor, niveauet.

**CRC kort**

http://bitly.ws/x2TB

**Klasse diagram**

https://drive.google.com/file/d/1ILfTGmCOCLItH5g4FrX7JGm0JphGT230/view?usp=sharing