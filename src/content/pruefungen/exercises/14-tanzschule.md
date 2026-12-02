---
title: Probeprüfung 14 – Tanzschule
minutes: 150
grading: teacher
size: medium
status: draft
classroomUrl: https://classroom50.org/SJ2627-POS-Lernwerkstatt/lernwerkstatt/assignments/pp-ab-01-tanzschule/accept
rubric:
  erwartet: >-
    Beide Aufgaben sind selbstständig und vollständig umgesetzt: im OR-Mapping eine
    Assoziations-Entity mit benannten Constraints, Enumeration mit Code und Abfragen mit Aggregat und `distinct` sowie eine
    `JOINED`-Vererbung mit eingebettetem Value Object; der Service mit allen Regeln. Beides mit
    eigenen Tests.
  genuegend: >-
    Beide Aufgaben sind angefangen: Die Entities werden gespeichert bzw. der Service liefert für
    einfache Fälle ein Zertifikat; Constraints, Abfragen und Fehlerfälle fehlen großteils.
  befriedigend: >-
    Eine Aufgabe ist brauchbar, die andere angefangen; die Hauptfälle laufen, Details wie die
    eindeutige Anmeldung, die Vererbungsstrategie, entschuldigte Stunden oder die Sortierung fehlen.
  gut: >-
    Beide Aufgaben sind weitgehend vollständig, eigene Tests vorhanden; einzelne Grenzfälle
    (Kapazität genau erreicht, Preis genau an der Grenze, genau 75 %, Abrunden) oder benannte
    Constraints fehlen.
  sehrGut: >-
    Beide Aufgaben erfüllen alle erwarteten Ergebnisse: Unterklassen kommen als Unterklassen zurück,
    jede Abfrage und jede Service-Regel ist mit Good, Edge und Exception Cases getestet.
---

Eine Probeprüfung für die **Lernwerkstatt vor Ort**: **150 Minuten** (drei Schulstunden), zwei
Aufgaben zu je 17 Punkten. Aufgabe A ist eine OR-Mapping-Aufgabe in **zwei kleinen, unabhängigen
Teilen**, Aufgabe B ein Business-Service mit **einer** Methode. Du brauchst das JPA-Modul
(Einheiten 1–10, 14, 16 und 17) und das Service-Modul. Der Ablauf steht in
[So läuft eine Probeprüfung](/pruefungen/ablauf).

| Aufgabe | Thema | Subprojekt / Package | Punkte | Zeit |
|---|---|---|---|---|
| A1 | OR-Mapping: Kurse und Anmeldungen | `Aufgabe1_ORMapping` / `ormapping.courses` | 9 | 50 min |
| A2 | OR-Mapping: Veranstaltungen | `Aufgabe1_ORMapping` / `ormapping.events` | 8 | 45 min |
| B | Business-Service: Kurszertifikate | `Aufgabe2_BusinessService` | 17 | 55 min |

**Das Szenario:** Die Tanzschule *Schrittwechsel* bietet **Kurse** an, für die sich **Tänzerinnen
und Tänzer** anmelden. Außerdem veranstaltet sie **Bälle** und **Workshops**. Wer einen Kurs
regelmäßig besucht, bekommt am Ende ein **Zertifikat**.

:::achtung Die Teile teilen keinen Code
A1, A2 und B sind voneinander unabhängig: Jeder Teil hat sein eigenes Package, keiner verwendet
Klassen eines anderen. Fang mit dem Teil an, der dir besser liegt, aber halte dich an die Zeiten.
:::

## Aufgabe A1 – Kurse und Anmeldungen (9 Punkte)

Ein Tänzer kann sich für mehrere Kurse anmelden, ein Kurs hat mehrere Tänzer. Weil die Anmeldung
selbst Daten hat (Datum, Kursbeitrag bezahlt), ist sie eine **eigene Entity** – keine
`@ManyToMany`-Beziehung.

```plantuml
@startuml
hide empty methods

enum CourseLevel <<Enumeration>> {
  BEGINNER("B")
  INTERMEDIATE("I")
  ADVANCED("A")
}

class Course <<(E) Entity>> {
  - title : String {nn}
  - level : CourseLevel {nn}
  - startsOn : Date {nn}
  - capacity : Integer {nn}
}

class Dancer <<(E) Entity>> {
  - firstName : String {nn}
  - lastName : String {nn}
  - email : String {nn, uq}
}

class Enrollment <<(E) Entity>> {
  - course : Course {nn}
  - dancer : Dancer {nn}
  - enrolledOn : Date {nn}
  - feePaid : Boolean {nn}
}

Course --> "1" CourseLevel : level
Enrollment "0..*" --> "1" Course : course
Enrollment "0..*" --> "1" Dancer : dancer
@enduml
```

### Regeln

- **Längen:** `title` höchstens 80 Zeichen, `firstName` und `lastName` je 40, `email` 120 (und eine
  gültige E-Mail-Adresse).
- **Zahlen:** `capacity` liegt zwischen 1 und 40.
- **Enumeration:** `CourseLevel` wird **als Code** gespeichert: `String getCode()` und
  `static CourseLevel fromCode(String)` (wirft `IllegalArgumentException` für unbekannte Codes),
  dazu ein in beiden Richtungen **null-sicherer** `CourseLevelConverter` mit `autoApply = true`.
  Die Spalte `level` hat Länge 1.
- Eine neue Anmeldung ist **noch nicht bezahlt** (`feePaid` ist `false`); `markFeePaid()` setzt den
  Wert auf `true`.
- Die Beziehungen sind **einseitig**: Nur die Anmeldung kennt Kurs und Tänzer. Kurs und Tänzer
  werden vorher gespeichert, es gibt keine Kaskade.
- **Benannte Constraints:** Ein Tänzer ist in einem Kurs höchstens **einmal** angemeldet
  (`uk_enrollment_course_dancer` über `course_id` und `dancer_id`) – in verschiedenen Kursen darf er
  natürlich sein. Fremdschlüssel `fk_enrollment_course` und `fk_enrollment_dancer`.

### Implementierung

Entities und Enum in `ormapping.courses.model`, Repositories `CourseRepository`,
`DancerRepository` und `EnrollmentRepository` in `ormapping.courses.persistence`. Jedes Entity erbt
von `AbstractPersistable<Long>`, hat einen `protected` No-Args-Konstruktor, einen öffentlichen
Konstruktor ohne `id` (bei `Enrollment` auch ohne `feePaid`) und Getter. Gefordert sind:

```java
// CourseRepository – Kurse einer Stufe, die nach dem Tag beginnen, sortiert nach Beginn
List<Course> findByLevelAndStartsOnAfterOrderByStartsOnAsc(CourseLevel level, LocalDate day);

// Ausgebuchte Kurse: mindestens so viele Anmeldungen wie Plätze, sortiert nach Titel (JPQL)
List<Course> findFullyBooked();

// EnrollmentRepository
long countByCourse(Course course);

// Die Tänzer eines Kurses, sortiert nach Nachname und Vorname (JPQL)
List<Dancer> findDancersOf(Course course);

// Tänzer mit mindestens einem offenen Kursbeitrag – jeder nur einmal, sortiert nach E-Mail (JPQL)
List<Dancer> findWithOpenFees();
```

### Tests

Teste den `CourseLevelConverter` in beiden Richtungen, mit `null` und einem unbekannten Code.
Schreibe `@DataJpaTest`s, die eine Anmeldung mit Kurs und Tänzer nach `flush()` und `clear()`
vollständig wieder lesen, den gespeicherten Code von `level` prüfen, die doppelte Anmeldung (gleicher Kurs: abgelehnt, anderer Kurs: erlaubt)
und die eindeutige E-Mail prüfen, `capacity` an beiden Grenzen und knapp daneben testen und jede
Abfrage prüfen – `findFullyBooked` mit einem Kurs knapp unter und genau an der Kapazität,
`findWithOpenFees` mit einem Tänzer, der zwei Beiträge offen hat.

## Aufgabe A2 – Veranstaltungen (8 Punkte)

Die Tanzschule veranstaltet **Bälle** und **Workshops**. Beide haben einen Titel, einen Tag und einen
Ort, dazu eigene Daten.

```plantuml
@startuml
hide empty methods

class Location <<(V) ValueObject>> {
  - name : String {nn}
  - city : String {nn}
}

abstract class Event <<(E) Entity>> {
  - title : String {nn, uq}
  - heldOn : Date {nn}
  - location : Location {nn}
}

class Ball <<(E) Entity>> {
  - dressCode : String {nn}
  - ticketPrice : BigDecimal {nn}
}

class Workshop <<(E) Entity>> {
  - trainer : String {nn}
  - maxParticipants : Integer {nn}
}

Event *-- "1" Location : location
Event <|-- Ball
Event <|-- Workshop
@enduml
```

### Regeln

- **Vererbung:** `Event` ist abstrakt und mit **`JOINED`** abgebildet: eine Tabelle `event` mit
  den gemeinsamen Spalten und je eine Tabelle `ball` und `workshop` mit den eigenen Spalten und
  derselben `id`. Die Fremdschlüssel von `ball.id` und `workshop.id` auf `event.id` heißen
  `fk_ball_event` und `fk_workshop_event`.
- **Value Object:** `Location` ist ein **Record**, eingebettet in die Tabelle `event`, mit den
  Spalten `location_name` (höchstens 60 Zeichen) und `location_city` (40), beide Pflicht.
- **Längen und Zahlen:** `title` höchstens 80 Zeichen und über **alle** Veranstaltungen
  eindeutig, `dressCode` 40, `trainer` 80. `ticketPrice` hat höchstens vier Stellen vor und zwei
  nach dem Komma (Spalte `numeric(6,2)`) und ist nicht negativ – ein Gratis-Ball kostet `0.00`.
  `maxParticipants` liegt zwischen 2 und 30.

### Implementierung

Klassen in `ormapping.events.model`, ein `EventRepository` (`JpaRepository<Event, Long>`) in
`ormapping.events.persistence`. `Event` hat einen `protected` Konstruktor mit den gemeinsamen
Daten, `Ball` und `Workshop` je einen öffentlichen mit allen Daten. Gefordert sind:

```java
// liefern Ball und Workshop, jeweils als ihre Unterklasse
Optional<Event> findByTitle(String title);
List<Event> findByHeldOnBetweenOrderByHeldOnAsc(LocalDate from, LocalDate to);

// Bälle bis zu einem Preis (inklusive), billigste zuerst, bei gleichem Preis nach Titel (JPQL)
List<Ball> findBallsUpTo(BigDecimal max);

// Anzahl der Workshops in einer Stadt – Bälle zählen nicht (JPQL)
long countWorkshopsIn(String city);
```

### Tests

Prüfe mit `@DataJpaTest`, dass ein Ball und ein Workshop **als ihre Unterklasse** mit allen Feldern
zurückkommen und dass der Titel auch zwischen einem Ball und einem Workshop eindeutig ist. Lehne
einen Ball ohne `dressCode`, einen Ort ohne Stadt und ungültige Preise bzw. Teilnehmerzahlen ab.
Teste die Abfragen an den Grenzen: beide Tage bei `between`, der Preis genau gleich `max` und knapp
darunter, eine Stadt mit Bällen, aber ohne Workshops.

:::merke
Startet der Test-Kontext nicht, lies die **erste** Fehlermeldung im Log: Sie zeigt das
`create table`, an dem H2 scheitert. Den Fremdschlüssel einer `JOINED`-Unterklasse benennst du an
der Unterklasse: `@PrimaryKeyJoinColumn(foreignKey = @ForeignKey(name = "fk_ball_event"))`.
:::

## Aufgabe B – Kurszertifikate (17 Punkte)

Am Ende eines Kurses bekommt ein Zertifikat, wer **regelmäßig** da war. Die Lehrkräfte tragen für
jede Stunde ein, ob ein Tänzer anwesend, entschuldigt oder abwesend war. Der Service wertet diese
Liste aus – **eine** Methode, ohne Spring und ohne Datenbank.

```plantuml
@startuml
hide empty methods

enum AttendanceStatus {
  PRESENT
  EXCUSED
  ABSENT
}

class Attendance {
  - dancer : String
  - lessonDate : Date
  - status : AttendanceStatus
}

Attendance --> AttendanceStatus
@enduml
```

### Der Service

```text
klasse CertificateService {
  ## Zertifikate eines Kurses mit lessons Stunden: beste Quote zuerst, dann nach Name
  Liste<CertificateDto> certificates(Liste<Attendance> attendances, Integer lessons)
}
```

| DTO | Inhalt |
|---|---|
| `CertificateDto` | `dancer`, `present` (Stunden anwesend), `percent` (Quote in ganzen Prozent) |

`attendances` enthält die Einträge **eines** Kurses mit `lessons` Stunden, in beliebiger
Reihenfolge. Ein Tänzer ist über seinen Namen eindeutig.

### Regeln

- Pro Tänzer zählen die Stunden, in denen er **anwesend** war (`present`).
- **Entschuldigte** Stunden zählen nicht mit: Die Quote ist `present` durch (`lessons` minus
  entschuldigte Stunden). Fehlt für eine Stunde ein Eintrag, gilt der Tänzer als abwesend.
- `percent` ist diese Quote in **ganzen Prozent, abgerundet** (7 von 8 sind 87 %).
- Ein Zertifikat bekommt, wer auf **mindestens 75 %** kommt. Wer bei allen Stunden entschuldigt
  war, bekommt keines.
- Das Ergebnis ist nach `percent` **absteigend** sortiert, bei gleicher Quote nach Name.
- Fehler:
  - `lessons` kleiner als 1 → `IllegalArgumentException`
  - derselbe Tänzer zweimal am selben Tag → `DuplicateAttendanceException` (eigene
    `RuntimeException`, die Nachricht nennt Tänzer und Datum)
  - ein Tänzer hat mehr Einträge als der Kurs Stunden → `IllegalArgumentException`
- `Attendance` lehnt fehlende Werte und einen leeren Namen schon beim Erzeugen ab.

Packages: `Attendance` (als Record) und `AttendanceStatus` in `businessservice.model`, der Service,
das DTO und die Exception in `businessservice.service`. Ohne Spring – nur Java und Tests.

### Tests

Teste den Service mit JUnit und AssertJ – Good Cases (mehrere Tänzer, Sortierung, entschuldigte
Stunden), Edge Cases (genau 75 % und knapp darunter, Abrunden, leere Liste, immer entschuldigt,
Eingabe in anderer Reihenfolge) und alle Exception Cases. Nutze parametrisierte Tests für die
Schwelle.

:::pruefung
Bei jedem Push läuft `./gradlew test` für beide Subprojekte. Ob deine Tests grün sind, siehst du im
Repository; die Beurteilung macht deine Lehrkraft nach den Kriterien unten.
:::
