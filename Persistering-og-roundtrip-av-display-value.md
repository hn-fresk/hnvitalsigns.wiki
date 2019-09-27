Det jobbes med FHIR tjenesten - og konkret jobber vi med integrasjonen mellom FHIR til openEHR, dvs. vårt interne lagrinsformat. En problemstilling har dukket opp og det gjelder display value fra FHIR. 

For å beskrive problemet ser vi på pulsrytme. Vi mottar en FHIR oppføring slik som angit under. 

~~~
 <extension url="rythm">
         <valueCodeableConcept>
                <coding>
                     <system value="http://snomed.info/sct" />
                     <code value="271636001" />
                     <display value="Regelmessig puls"/>
                  </coding>
          </valueCodeableConcept>
 </extension>
~~~

I SNOMED-CT brukes synonymer og for angivelse av regelmessig puls kan vi anta at følgende synonym finnes: 

* Regelmessig puls 
* Regelmessig puls (funn) 

Så inntreffer "problemet": 
DIPS har lagt inn mapping til "Regelmessig puls (funn)" og Metavision har lagt inn mapping til "Regelmessig funn".

DIPS får fra Metavision "**Regelmessig puls**" og lagrer dette ned i openEHR som atcode _at0006_ med teksten **Regelmessig**. Når vi Metavision senere skal lese oppføringen som mapper vi motsatt vei og returnerer dermed _Regelmessig puls (funn)_. 

Problemet er at et system lagrer ned med en display value, og får senere returnert en annen display value. 

Hva mener dere om dette?

BNA: Jeg tanker at dette er greit. Stort sett. Så lenge den semantiske betydningen er ekvivalent. Da vil samme verdi ha samme tekst internt i systemene. 