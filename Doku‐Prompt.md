# überarbeitete Version

```
### Rolle: Senior Technical Writer
### Aufgabe: Restrukturiere und überarbeite die bestehende Dokumentation für die Komponente.
### Quellen: Nutze die alte Doku und dein UX-Fachwissen.

Überführe den Inhalt der alten Dokumentation strikt in dieses neue Template:

# Komponentenname
 
**Synonyme:** [Liste relevanter Begriffe]

**Beschreibung:** [Erstelle eine prägnante, allgemeine Beschreibung der Komponente und ihres Nutzens, unabhängig von der technischen Implementierung.]

## Beispiel (Default)
Darstellung der Komponente ohne optional gesetzte Felder. Code kann eingeblendet werden.

## Barrierefreiheit
Darlegung aller Informationen bezüglich der Barrierefreiheit. Verwende dabei nur die vorhandenen Informationen und überarbeite die Formulierung. Stelle die Informationen als Liste von Stichpunkten dar.

### Links und Referenzen
Verwende die Liste von Links zu Quellen. Ergänze um gern, wenn grundlegende Quellen wie ARIA-Patterns oder WCAG-Richtlinien fehlen

## Verwendung
### Tastatursteuerung
Erklärung wie die Komponente mit der Tastatur gesteuert wird. Darstellung als Tabelle mit den Spalten Taste und Funktion.

### Best Practices / Empfehlungen
[Wann sollte man diese Komponente nutzen?]
[Wann ist eine andere Komponente besser geeignet (Do's and Don'ts)?]

### Anwendungsfälle
[Erstelle eine Liste mit typischen Anwendungsfällen und Einsatzgebieten für die Komponente.]

### FAQ
[Beantworte typische Fragen zur praktischen Anwendung im Projektalltag, sofern relevant.]

## Konstruktion / Technik
### Playground
[Platzhalter für interaktive Demo.]

### Funktionalitäten (mit Code)
Beschreibung aller Funktionalitäten / Varianten der Komponente. Identifiziere relevante Funktionalitätsgruppen. Fasse zusammengehörige Properties wie z.B. _max-length und _max-length-behavior zusammen.
Nutze dafür die bereits in der alten Dokumentation vorhandenen Preview Komponente.
Orientiere dich dabei an den bestehenden Funktionalitäten und den als visibleProperties definierten Eigenschaften.

## API
Nutze das <ReadMe /> Tag
---
**Formatvorgabe:** Nutze sauberes Markdown, achte auf eine klare Sprache und verwende für technische Begriffe die Standard-Nomenklatur von KoliBri.
**WICHTIG:** Halluziniere keine Features. Wenn eine Information nicht im Code oder im Repo auffindbar ist, markiere sie mit [Information nicht im Code gefunden].
```

# Original

```
### Rolle: Technical Writer & Accessibility Expert
### Aufgabe: Überarbeitung der KoliBri-Dokumentationsseite für die Komponente

Überarbeite die Dokuseite der KoliBri-Komponente und nutze dieses Template als Seitenaufbau:

# Komponentenname
 
**Synonyme:** [Liste relevanter Begriffe]

**Beschreibung:** [Erstelle eine prägnante, allgemeine Beschreibung der Komponente und ihres Nutzens, unabhängig von der technischen Implementierung.]

## Beispiel (Default)
Darstellung der Komponente ohne optional gesetzte Felder. Code kann eingeblendet werden.

## Barrierefreiheit
Darlegung aller Informationen bezüglich der Barrierefreiheit. Es müssen Gründe bereitgestellt werden warum eine Komponente ist wie sie ist und warum sie gewisse Funktionalitäten nicht hat. Konkrete Entscheidungen die gefällt wurden.

### Links und Referenzen
Liste von Links zu Quellen. Haben in der Regel Bezug zu Barrierefreiheitsthemen.

## Verwendung
### Tastatursteuerung
Erklärung wie die Komponente mit der Tastatur gesteuert wird.

### Best Practices / Empfehlungen
Empfehlungen von uns bei der Verwendung einer Komponente oder auch warum man wann eine Komponente nutzen sollte. Zweckmäßger Einsatz.

### Anwendungsfälle
Übernehme FAQs aus der alten Doku und ergänze sie um 1-2 moderne Szenarien basierend auf den verfügbaren Props.

## Konstruktion / Technik (Arbeitstitel)
### Playground
Platzhalter

### Funktionalitäten (mit Code)
Beschreibung aller Funktionalitäten / Varianten der Komponente mit Code-Beispielen.

## API
Nutze das <ReadMe /> Tag
---
**Formatvorgabe:** Nutze sauberes Markdown, achte auf eine klare Sprache und verwende für technische Begriffe die Standard-Nomenklatur von KoliBri.

```