Verkefni 5 Arduino
Verkefni 5 (15%)
Gerðu eftirfarandi e. tutorials á TinkerCad Arduino Projects: Learn Arduino og svaraðu spurningum þar sem það á við.
5.1 Pushbutton (Digital Input)
* Hverju myndi það breyta ef við myndum tengja viðnám í 5V í staðinn fyrir jörð (GND)?

**SVAR: Það myndi ekki kveikjast i ljosinu**

* Afhverju þarf pinni 2 að vera tengdur við jörð?

**SVAR: Hann þarf að vera tengdur við jörð svo það myndi hringrás**

* Breyttu kóðanum þannig að með að ýta á takkann þá ser slökkt á LED ljósi sem myndi annars lýsa stöðugt.

**SVAR: if (buttonState == LOW) {      #Þetta lætur það þannig að ef þú ýtir á takkan þá er LOW(slökkt)**

5.2 Potentiometer (Analog Input)
* Arduino er með 10 bita analog to digital converter (ADC). Hvernig virkar ADC og hvaða gildi er verið að vinna með?

**SVAR: Hann breytir strauminn sem er a milli bilinu 0Volt til 5Volt allt frá 0-1023**

* Hvað gerist ef við tengjum digital skynjara við analog pinna?

**SVAR: Breytist ekkert , LED peran verður aum afþvi að analog straumurinn er aumur**

5.3 Using the Serial Monitor
* Hvað þýðir 9600 baud í Serial.begin(9600) og hvað gerist ef þú breytir gildinu?

**SVAR: Þetta er bara sjálfgefið (e. default) gildið í Arduino. Breytir upp þá kemur meiri straumur, ef þú lækkar þá breytist straumurinn.**

5.4 Photorestistor (Analog Input)
* Útskýrðu færibreyturnar og gildin í map fallinu. Afhverju þarf úttakið í analogWrite að vera á bilinu 0-255?
analogWrite(9, map(sensorValue, 0, 1023, 0, 255));

**SVAR: 0 þyðir að það se alltaf slökkt og 255 er alltaf kveikt og inn a milli er minni straumur**
