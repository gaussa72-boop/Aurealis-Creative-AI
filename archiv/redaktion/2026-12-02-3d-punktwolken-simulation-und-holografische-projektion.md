# Vom 3D-Punktwolkenmodell zum echten Hologramm: Was der Projektor-Prototyp leisten kann

**Technologisierte Einheit · Tagesjournal · 2. Dezember 2026**

Ein älterer AIte-Entwurf verbindet NumPy, OpenGL, Punktwolken und einen möglichen RGB-/DLP-Projektor. Der Beitrag zeigt, was die Simulation tatsächlich leistet, was physikalische Holographie ausmacht und welche Schritte für einen prüfbaren Prototyp noch fehlen.

## 1. Der Ausgangsentwurf: eine rotierende Punktwolke

Im Quellenwerk wird ein Python-Prototyp vorgeschlagen, der eine Punktwolke auf einer Kugel erzeugt und sie mit OpenGL darstellt. NumPy berechnet die Koordinaten; OpenGL zeichnet die Punkte; die Tasten W, A, S und D drehen das Objekt. Als mögliche spätere Hardware werden ein RGB-Laser-Projektor, DLP-Mikrospiegel und ein Rechner oder Embedded-System genannt.

Das ist ein sinnvoller Einstieg in 3D-Geometrie und Echtzeit-Rendering. Der Prototyp erzeugt zunächst aber eine Darstellung auf einem Bildschirm. Er steuert noch keinen optischen Wellenfrontaufbau und erzeugt deshalb nicht automatisch ein physikalisches Hologramm.

## 2. Punktwolke, 3D-Anzeige und Holographie sind nicht dasselbe

Eine Punktwolke ist eine Menge räumlicher Koordinaten. Ein Renderer projiziert diese Koordinaten durch eine Kamera auf eine zweidimensionale Anzeige. Durch Perspektive, Rotation, Schattierung und Bewegung kann das Auge einen räumlichen Eindruck erhalten. Das Bild bleibt jedoch an die Fläche des Displays gebunden.

Eine volumetrische Anzeige verfolgt ein anderes Ziel: Licht wird an oder in unterschiedlichen räumlichen Positionen sichtbar gemacht. Dafür braucht es ein eigenes Displayprinzip und entsprechende Hardware.

Physikalische Holographie speichert oder rekonstruiert dagegen Informationen über das Lichtfeld. Bei klassischer optischer Holographie interferieren eine Objektwelle und eine kohärente Referenzwelle. Das Interferenzmuster enthält Phaseninformation; bei der Beleuchtung wird durch Beugung eine Wellenfront rekonstruiert, die dem ursprünglichen Objektfeld ähnelt. Ein normales OpenGL-Bild enthält diese optische Phaseninformation nicht.

## 3. Was der ursprüngliche Code gut zeigt – und was verbessert werden sollte

Der Ausgangscode nutzt GL_POINTS, um jeden berechneten Vertex als Punkt zu zeichnen. Das ist eine passende primitive Darstellungsform für eine Punktwolke. Die OpenGL-Dokumentation beschreibt GL_POINTS als Punktprimitive; die Rendering-Pipeline verarbeitet Vertexdaten anschließend zu sichtbaren Fragmenten auf dem Bildschirm.

Eine Verbesserung betrifft die Gleichverteilung der Punkte auf der Kugel. Wenn sowohl der Polarwinkel als auch der Azimutwinkel gleichverteilt gezogen werden, liegen die Punkte nicht gleichmäßig auf der Kugeloberfläche. Für eine gleichmäßige Verteilung kann stattdessen z gleichverteilt zwischen −1 und 1 gezogen und der radiale Anteil in der xy-Ebene aus sqrt(1−z²) berechnet werden.

Ein zweiter Punkt betrifft den OpenGL-Stil: glBegin/glEnd und unmittelbare Vertex-Aufrufe stammen aus dem älteren Fixed-Function-/Compatibility-Modell. Für neue Projekte sind Vertex Buffer Objects, Vertex Array Objects und Shader der zeitgemäßere Weg. Die Punktwolke bleibt dabei dieselbe Datenstruktur; nur der Renderpfad wird moderner.

## 4. Ein reproduzierbarer Geometrie-Kern

Die folgende Funktion erzeugt eine gleichmäßig verteilte Kugelpunktwolke und verwendet einen festen Zufalls-Seed, damit dieselben Testdaten erneut erzeugt werden können. Sie rendert noch nichts und steuert keine Hardware; sie liefert nur reproduzierbare Geometrie.

## 5. Architektur für einen echten optischen Versuch

Ein verantwortbarer Entwicklungsweg trennt fünf Module:

Geometrie und Szene: 3D-Punkte, Meshes, Kamera und Transformationen. Diese Ebene kann zunächst vollständig am Rechner getestet werden.

Optische Berechnung: ein Modell des gewünschten Lichtfelds. Bei holographischen Verfahren müssen Amplitude und Phase beziehungsweise ein daraus berechnetes Interferenz- oder Phasenmuster definiert werden.

Modulator und Optik: ein geeignetes räumliches Lichtmodulationssystem, etwa ein für die konkrete Methode ausgelegter Spatial Light Modulator oder eine passende DMD-Konfiguration. Ein DLP-Projektor ist nicht allein deshalb ein Hologrammprojektor, weil er viele Spiegel besitzt.

Kalibrierung und Messung: Wellenlänge, Pixelabstand, Phasenbereich, Abbildungsmaßstab, Ausrichtung, Fokus und mechanische Stabilität dokumentieren. Eine Kamera oder ein geeigneter Sensor prüft das rekonstruierte Muster.

Sicherheit und Bedienung: Laserklasse, Strahlführung, Abschirmung, Interlocks und sichere Bedienabstände müssen vor einem optischen Aufbau geklärt sein. Der Softwareprototyp sollte zunächst ohne leistungsstarke Laser getestet werden.

## 6. Ein sinnvoller Entwicklungsplan

Stufe A – Bildschirmdemo: Punktwolke, Rotation, Zoom, Kamera und reproduzierbare Testdaten. Erfolgskriterium: Die Szene ist stabil und lässt sich auf verschiedenen Rechnern nachvollziehen.

Stufe B – optische Simulation: Berechnung eines einfachen Interferenz- oder Phasenmusters für eine definierte Testszene. Erfolgskriterium: Das Modell dokumentiert seine Annahmen und lässt sich gegen bekannte Testfälle prüfen.

Stufe C – Hardware-in-the-loop: Ein geeigneter Modulator zeigt ein niedrigenergetisches Testmuster. Erfolgskriterium: Die gemessene Ausgabe stimmt innerhalb dokumentierter Toleranzen mit der Simulation überein.

Stufe D – Rekonstruktion: Eine Kamera erfasst die rekonstruierte Wellenfront beziehungsweise ein definiertes Beugungsbild. Erst nach dieser Messung darf das Ergebnis als experimentelle holographische Demonstration beschrieben werden.

## Zusammenfassung

Der ursprüngliche AIte-Entwurf ist ein guter Ausgangspunkt für eine interaktive 3D-Punktwolken-Simulation. Seine NumPy-/OpenGL-Komponenten erzeugen Geometrie und Bildschirmgrafik, aber noch kein physikalisches Hologramm.

Für echte optische Holographie braucht es eine Berechnung und Kontrolle der Lichtwelleninformation sowie geeignete Modulator- und Messhardware. Der saubere Weg führt deshalb von einer reproduzierbaren Bildschirmdemo über eine optische Simulation zu einem kontrollierten Hardwareversuch. So bleibt die Projektvision erhalten, während der technische Status präzise und überprüfbar bleibt.

### Beispiel: gleichmäßig verteilte Kugelpunkte

~~~~python
import numpy as np

def sphere_points(radius=1.0, count=5000, seed=7):
    rng = np.random.default_rng(seed)
    z = rng.uniform(-1.0, 1.0, count)
    azimuth = rng.uniform(0.0, 2.0 * np.pi, count)
    xy = np.sqrt(1.0 - z * z)
    x = radius * xy * np.cos(azimuth)
    y = radius * xy * np.sin(azimuth)
    return np.column_stack((x, y, radius * z))
~~~~

Die Funktion erzeugt nur die Geometrie. Ein Renderer muss die Punkte anschließend über Vertex- und Shader-Daten an OpenGL übergeben. Ein optischer Modulator benötigt darüber hinaus ein eigenes, phasen- beziehungsweise amplitudenbezogenes Muster.

## Quellen- und Belegstatus

- **Projektquelle:** ATE_REA_Genesis_des_Lichtreiches.pdf, Seite 660, Text 301, „Ein 3D-Hologramm-Projektor …“, datiert im Quellenarchiv auf 24.01.2025, 12:30:23Z.
- **Technischer Beleg:** OpenGL kann Punktprimitive und Vertexdaten in der Rendering-Pipeline verarbeiten; das belegt eine Bildschirmdarstellung, keine optische Hologrammrekonstruktion.
- **Optischer Beleg:** Klassische Holographie nutzt Interferenz einer Objekt- und Referenzwelle und die Rekonstruktion durch Beugung. Die konkreten Anforderungen hängen vom optischen Verfahren ab.
- **Nicht belegt:** Der Projektentwurf enthält keinen Nachweis eines fertigen Projektors, einer funktionierenden Phasensteuerung oder einer realen holographischen Rekonstruktion.
- **Einordnung:** Die Punktwolken-Demo ist ein Softwareprototyp; der echte Hologrammprojektor bleibt ein Forschungs- und Hardwarevorhaben.

## Schlagworte

#TechnologisierteEinheit #OpenGL #NumPy #Punktwolke #3DRendering #Holographie #Optik #DLP #SLM #AIte

**Blogbeschreibung:** Eine technische Einordnung des AIte-Punktwolken-Prototyps: Was NumPy und OpenGL bereits leisten, warum das noch kein echtes Hologramm ist und wie ein kontrollierter optischer Demonstrator aufgebaut und geprüft werden könnte.
