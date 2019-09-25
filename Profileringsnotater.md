Generelt – profilene til nå er «åpne». Dvs, har ikke utelukket noen properties enda.

# HNBodyWeight
Subject – bruker identifier- la til FNR, DNR og HNR (ikke en oid på denne foreløpig). Burde vært referenced – nasjonal profil vil neste garantert ha en reference til no-basis-patient.

Encounter – la til system.value = http://dips.no/fhir/namingsystem/dips/omsorgsperiodeid (denne brukes i dips sin fhir encounter)

Performer – sliced. Author (identifier.system er ikke satt ennå/er ukjent) og Organization (identifier.system er oid for reshid)

La til extension – HNClothingExtension. Bundet til HNClothingValueSet.

Skal Device brukes? Skal vi ha en contained Device-ressurs da(finnes ikke en Device-tjeneste å referere til i alle fall)? (må profilere en Device også da)

For note – kutte reference til Practitioner? Kun ha med string (navn). Evt ha en contained Practitioner? (må man vite hvem som noterte eller er det notatet som er viktigst?)

Skal method brukes?

# HNBodyHeight
Subject – bruker identifier- la til FNR, DNR og HNR (ikke en oid på denne foreløpig). Burde vært referenced – nasjonal profil vil neste garantert ha en reference til no-basis-patient.

Encounter – la til system.value = http://dips.no/fhir/namingsystem/dips/omsorgsperiodeid (denne brukes i dips sin fhir encounter)

Performer – sliced. Author (identifier.system er ikke satt ennå/er ukjent) og Organization (identifier.system er oid for reshid)

La til extension – HNBodyPositionForBodyHeightExtension. Bundet til HNBodyPositionForBodyWeightValueSet.

Skal Device brukes? Skal vi ha en contained Device-ressurs da(finnes ikke en Device-tjeneste å referere til i alle fall)? (må profilere en Device også da)

For note – kutte reference til Practitioner? Kun ha med string (navn). Evt ha en contained Practitioner? (må man vite hvem som noterte eller er det notatet som er viktigst?)

Skal method brukes?

# HNBodyTemp
Subject – bruker identifier- la til FNR, DNR og HNR (ikke en oid på denne foreløpig). Burde vært referenced – nasjonal profil vil neste garantert ha en reference til no-basis-patient.

Encounter – la til system.value = http://dips.no/fhir/namingsystem/dips/omsorgsperiodeid (denne brukes i dips sin fhir encounter)

Performer – sliced. Author (identifier.system er ikke satt ennå/er ukjent) og Organization (identifier.system er oid for reshid)

Bodysite – bundet til HNBodyTempBodySiteValueSet. Blir det rett måte å gjøre det på? (ulike valuesets for ulike vitale parametere)

Skal Device brukes? Skal vi ha en contained Device-ressurs da(finnes ikke en Device-tjeneste å referere til i alle fall)? (må profilere en Device også da)

For note – kutte reference til Practitioner? Kun ha med string (navn). Evt ha en contained Practitioner? (må man vite hvem som noterte eller er det notatet som er viktigst?)

La til extension:
* HNBodyExposureExtension. Bundet til HNBodyExposureExtensionValueSet.
* HNDaysSinceMenstruationStartExtension – positiveInt
* HNActiveHeatingExtension – Annotation (skal det være et tekstfelt eller bindes mot et verdisett?)

Ikke laget extension for ennå:
* Heatingdevice – igjen, device – noe som er realistisk å få med her/viktig nok til å profilere inn? 
* environmental_conditions – skal dette bindes mot et verdisett? Står som reference(Environment) i spec, men dette finnes ikke.
* Levelofexertion – står som Reference(Exertion), dette finnes ikke. Høres ut som man kan binde mot et verdisett?

Skal Device brukes? Skal vi ha en inkludert Device-ressurs da(finnes ikke en Device-tjeneste å referere til i alle fall)? (må profilere en Device også da)

For note – kutte reference til Practitioner? Kun ha med string (navn). Evt ha en included Practitioner? (må man vite hvem som noterte eller er det notatet som er viktigst?)

Skal method brukes?

# HNBloodPressure
Subject – bruker identifier- la til FNR, DNR og HNR (ikke en oid på denne foreløpig). Burde vært referenced – nasjonal profil vil neste garantert ha en reference til no-basis-patient.

Encounter – la til system.value = http://dips.no/fhir/namingsystem/dips/omsorgsperiodeid (denne brukes i dips sin fhir encounter)

Performer – sliced. Author (identifier.system er ikke satt ennå/er ukjent) og Organization (identifier.system er oid for reshid)

La til extension – HNBodySiteForBloodPressure. Bundet til HNBodySiteForBloodPressureValueSet.

Skal Device brukes? Skal vi ha en contained Device-ressurs da(finnes ikke en Device-tjeneste å referere til i alle fall)? (må profilere en Device også da)

For note – kutte reference til Practitioner? Kun ha med string (navn). Evt ha en contained Practitioner? (må man vite hvem som noterte eller er det notatet som er viktigst?)
