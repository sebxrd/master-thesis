Das Feedback deines Betreuers zielt meiner Meinung nach auf einen wichtigen Punkt: Deine bisherige Arbeit ist technisch schon recht konkret, aber die Forschungsfragen beschreiben noch nicht präzise genug, **welches wissenschaftliche Ergebnis du erzeugen möchtest und wie du dessen Korrektheit nachweisen willst.**

Ich würde deshalb die Arbeit konzeptionell etwas anders aufbauen. Deine drei Forschungsfragen sollten aufeinander aufbauen:

1. **Modellierung:** Was bedeutet queue-basierte Inter-Task-Kommunikation unabhängig von einem konkreten RTOS?
2. **Rekonstruktion:** Wie lässt sich dieses Modell statisch aus einer Binärdatei rekonstruieren?
3. **Evaluation:** Wie gut gelingt diese Rekonstruktion, gemessen an einer zuvor definierten Spezifikation?

Damit adressierst du gleichzeitig die Kritikpunkte deines Betreuers und kommst seinem Wunsch nach einer RTOS-unabhängigen Betrachtung entgegen.

## **1. Die Forschungsfragen neu ausrichten**

Ich würde die Forschungsfragen folgendermaßen formulieren:

| RQ  | Vorgeschlagene Forschungsfrage                                                                                                                                         | Ergebnis                                               |
| --- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------ |
| RQ1 | What are the common semantic properties of queue-based inter-task communication across different RTOSes, and how can they be represented in an RTOS-independent model? | RTOS-unabhängiges Kommunikationsmodell                 |
| RQ2 | How can queue objects, queue operations, and their associated execution contexts be statically identified and related in binary firmware?                              | Verfahren zur Rekonstruktion des Kommunikationsgraphen |
| RQ3 | How accurately and efficiently can the proposed approach reconstruct the specified communication model across different RTOS implementations?                          | Quantitative Evaluation des Ansatzes                   |

Der entscheidende Unterschied zu deinen bisherigen RQs ist, dass RQ1 nicht mehr hauptsächlich untersucht, wie FreeRTOS funktioniert. Stattdessen entwickelst du ein abstraktes Modell, das die Gemeinsamkeiten und relevanten Unterschiede verschiedener RTOS-Implementierungen erfasst.

RQ2 untersucht dann, wie du dieses Modell aus Binärdateien rekonstruieren kannst. RQ3 prüft schließlich, ob das Ergebnis tatsächlich dem in RQ1 definierten Modell entspricht.

## **2. RQ1: Ein RTOS-unabhängiges Kommunikationsmodell**

Deine bisherige RQ1 lautet:

> Which entities, operations, and properties of queue-based inter-task communication must be recovered to describe it independently of a specific RTOS?

Die Richtung stimmt bereits. Allerdings beantwortest du die Frage in deiner bisherigen Erläuterung vor allem durch eine Untersuchung der FreeRTOS-API. Dein Betreuer möchte vermutlich stärker herausarbeiten, was diese Untersuchung als neues Ergebnis hervorbringt.

Ich würde die Frage deshalb etwas erweitern:

**RQ1: What are the common semantic properties of queue-based inter-task communication across different RTOSes, and how can they be represented in an RTOS-independent model?**

### **Was soll diese Forschungsfrage konkret untersuchen?**

Du untersuchst die Kommunikationsmechanismen verschiedener RTOSes, beispielsweise FreeRTOS, Zephyr und RIOT, und leitest daraus ein gemeinsames abstraktes Modell ab.

Dabei geht es nicht darum, sämtliche Funktionen der jeweiligen RTOS-APIs zu dokumentieren. Vielmehr möchtest du herausfinden, welche semantischen Eigenschaften für die Rekonstruktion von Kommunikation zwischen Tasks relevant sind.

Ich würde die Untersuchung in vier Bereiche aufteilen:

**1. Queue lifecycle and identification**

- Wie werden Queue-Objekte erstellt oder initialisiert?
- Wie wird ein Queue-Objekt durch einen Handle referenziert?
- Wo können Handles gespeichert werden?
- Wie können Handles weitergegeben oder kopiert werden?
- Können mehrere Handles dasselbe Queue-Objekt referenzieren?

**2. Queue operations**

- Welche Operationen ermöglichen das Senden und Empfangen?
- Welche Varianten existieren, beispielsweise blockierende, nicht blockierende und ISR-spezifische Operationen?
- Wie werden die Queue-Objekte bei diesen Operationen referenziert?

**3. Execution context**

- Welche Tasks greifen auf welche Queues zu?
- Wie lassen sich Operationen Tasks zuordnen?
- Können dieselben Funktionen aus mehreren Tasks aufgerufen werden?
- Wie müssen Interrupt Service Routines berücksichtigt werden?

**4. Data transfer semantics**

- Werden Daten direkt in der Queue gespeichert oder werden Referenzen übertragen?
- Welche Informationen über die übertragenen Daten lassen sich statisch rekonstruieren?
- Welche Unterschiede bestehen zwischen den RTOS-Implementierungen?

Ein wichtiger Punkt ist hier die Unterscheidung zwischen dem Kopieren von Daten und dem Transport eines Zeigers. Beispielsweise kann eine Queue intern den Inhalt eines Pointer-Items kopieren, während die Anwendung semantisch einen Zeiger auf externe Daten überträgt. Dein Modell sollte diese beiden Ebenen nicht miteinander vermischen.

### **Welchen wissenschaftlichen Beitrag liefert RQ1?**

Das Ergebnis sollte nicht nur eine Liste von API-Funktionen sein. Vielmehr solltest du am Ende Folgendes vorweisen können:

- Eine abstrakte Definition der relevanten Entitäten, beispielsweise Queue-Objekte, Operationen und Execution Contexts.
- Eine Definition der relevanten Beziehungen zwischen diesen Entitäten.
- Eine Beschreibung der semantischen Eigenschaften, die zur Rekonstruktion benötigt werden.
- Eine Zuordnung der konkreten RTOS-APIs zu deinem abstrakten Modell.
- Eine Beschreibung der Fälle, die nicht oder nur eingeschränkt abgebildet werden können.

Das erlaubt dir, in RQ2 eine gemeinsame Analyse umzusetzen, statt für jedes RTOS eine komplett andere Analyse zu entwickeln.

**Wichtig für die RTOS-Unabhängigkeit:** Du wirst vermutlich trotzdem RTOS-spezifische Informationen benötigen. Beispielsweise muss deine Analyse wissen, welche Funktion in FreeRTOS eine Queue erstellt und welche Funktion in Zephyr eine entsprechende Operation ausführt. Das ist kein Widerspruch zur RTOS-Unabhängigkeit.

Die eigentliche Analyse arbeitet mit einem gemeinsamen abstrakten Modell. Die RTOS-spezifischen API-Beschreibungen dienen lediglich dazu, die konkreten Funktionen auf dieses Modell abzubilden.

## **3. RQ2: Die eigentliche Rekonstruktion aus Binärdateien**

Deine bisherige RQ2 beschreibt relativ genau, welche Schritte du implementieren möchtest. Allerdings bleibt die eigentliche Herausforderung etwas verborgen.

Die Frage lautet derzeit:

> How can queue objects, send and receive calls, and the corresponding tasks be statically identified to build a graph?

Ich würde sie folgendermaßen formulieren:

**RQ2: How can queue objects, queue operations, and their associated execution contexts be statically identified and related in binary firmware?**

Der Begriff *related* ist hier wichtig, weil deine eigentliche Herausforderung nicht nur darin besteht, API-Aufrufe zu erkennen. Du musst herausfinden, welche Aufrufe zum selben Queue-Objekt gehören und aus welchem Execution Context sie ausgeführt werden.

### **Welche Herausforderungen müssen angesprochen werden?**

Ich sehe hier insbesondere vier Herausforderungen:

**1. Queue object identification**

Ein Queue-Handle ist nicht zwangsläufig identisch mit der Queue selbst. Es handelt sich zunächst um eine Referenz auf ein Queue-Objekt.

Du musst deshalb rekonstruieren, welches Objekt bei der Erstellung entsteht und wie die Referenz darauf durch das Programm weitergegeben wird.

Mögliche Schwierigkeiten sind beispielsweise:

- Globale und lokale Handles.
- Mehrere Variablen, die dasselbe Queue-Objekt referenzieren.
- Weitergabe von Handles über Funktionsparameter.
- Zugriff über Strukturen oder Pointer.
- Wrapper-Funktionen um RTOS-API-Aufrufe.

**2. Queue operation resolution**

Bei einem Send- oder Receive-Aufruf muss das verwendete Queue-Objekt bestimmt werden.

Das ist insbesondere schwierig, wenn der Handle nicht direkt als Konstante oder globale Variable vorliegt, sondern zuvor durch mehrere Zuweisungen oder Funktionsaufrufe weitergegeben wurde.

**3. Execution context identification**

Du musst bestimmen, welcher Task eine Queue-Operation ausführt.

Hierbei ist insbesondere relevant, dass Funktionen von mehreren Tasks aufgerufen werden können. Eine Zuordnung anhand der unmittelbar aufrufenden Funktion reicht deshalb möglicherweise nicht aus.

Hestia kann dir bereits bei der Identifikation von Tasks helfen. Du solltest aber klarstellen, dass Hestia die Task-Identifikation bereitstellt und deine Arbeit anschließend die Queue-Operationen mit diesen Tasks verknüpft.

**4. Communication relationship reconstruction**

Wenn du die Queue-Objekte, Operationen und Execution Contexts kennst, kannst du die Kommunikationsbeziehungen rekonstruieren.

Hier solltest du unbedingt definieren, was dein Graph überhaupt darstellt.

### **Wie sollte der Graph definiert werden?**

Das ist meiner Meinung nach einer der wichtigsten Punkte des gesamten Exposés.

Deine bisherige Beschreibung sagt:

> For each queue, an edge connects every send call to every receive call.

Das ist zwar eine konkrete Implementierungsidee, aber die Bedeutung dieser Kanten ist nicht eindeutig.

Ich würde einen **typed communication graph** definieren, der drei Arten von Knoten enthält:

| Knoten            | Bedeutung                                                    |
| ----------------- | ------------------------------------------------------------ |
| Execution Context | Ein Task oder eine ISR, die Queue-Operationen ausführen kann |
| Queue Object      | Eine identifizierte Queue-Instanz                            |
| Operation         | Ein konkreter Send- oder Receive-Aufruf im Programm          |

Dazwischen existieren zwei grundlegende Beziehungen:

- `executes`: Ein Execution Context führt eine bestimmte Operation aus.
- `accesses`: Eine Operation greift auf ein bestimmtes Queue-Objekt zu.

Aus diesen Beziehungen kannst du anschließend eine dritte, abgeleitete Beziehung bilden:

\- `may-communicate-with`: Ein Send-Aufruf und ein Receive-Aufruf greifen auf dasselbe Queue-Objekt zu.

Formal:

\\[ S(q) = \\{\text{Send-Operationen, die auf }q\text{ zugreifen}\\} \\]

\\[ R(q) = \\{\text{Receive-Operationen, die auf }q\text{ zugreifen}\\} \\]

Dann ergibt sich die Menge möglicher Kommunikationsbeziehungen:

\\[ C(q) = S(q) \times R(q) \\]

Das ist eine wichtige Präzisierung: **Eine solche Kante bedeutet nicht, dass die beiden Operationen zur Laufzeit tatsächlich in dieser Reihenfolge ausgeführt werden oder dass tatsächlich Daten zwischen ihnen übertragen werden.**

Sie bedeutet ausschließlich, dass beide Operationen auf dasselbe Queue-Objekt zugreifen und somit grundsätzlich miteinander kommunizieren können.

Das ist eine statische *may-communication*-Beziehung.

Damit vermeidest du, dass deine Evaluation später behauptet, tatsächliche Datenflüsse zur Laufzeit rekonstruiert zu haben, obwohl du lediglich Queue-Zuordnungen aus einer Binärdatei ableitest.

### **Abgrenzung zu bestehenden Arbeiten und Tools**

Hier solltest du explizit schreiben, was deine eigene Leistung ist und was du aus bestehenden Arbeiten übernimmst.

| Bestehende Arbeit / Tool | Funktion in deiner Arbeit                                                                                                     |
| ------------------------ | ----------------------------------------------------------------------------------------------------------------------------- |
| pypcode / Ghidra         | Lifted Intermediate Representation und allgemeine Binäranalyse                                                                |
| Ghidra / angr            | Unterstützung bei CFG- und Call-Graph-Rekonstruktion                                                                          |
| Hestia                   | Identifikation der benutzerdefinierten Tasks                                                                                  |
| Dein Ansatz              | RTOS-unabhängige Modellierung und statische Rekonstruktion der Queue-Objekte, Queue-Operationen und Kommunikationsbeziehungen |

Das ist wichtig, weil du nicht den Eindruck erwecken solltest, dass du die Task-Identifikation oder die allgemeine Kontrollflussrekonstruktion als neue Leistung präsentierst.

Dein eigenständiger Beitrag liegt in der **Verknüpfung von Queue-Objekten, Queue-Operationen und Execution Contexts zu einem Kommunikationsmodell**.

## **4. RQ3: Evaluation anhand des definierten Graphen**

Deine bisherige RQ3 lautet:

> How accurately and at what cost can the approach reconstruct inter-task communication on real firmware?

Diese Frage ist noch zu allgemein. Dein Betreuer hat insbesondere recht mit seiner Kritik, dass du nicht genau definierst, was eigentlich als korrekt gilt.

Ich würde formulieren:

**RQ3: How accurately and efficiently can the proposed approach reconstruct the specified communication model across different RTOS implementations?**

Damit beziehst du die Evaluation direkt auf das Ergebnis von RQ1 und die Implementierung von RQ2.

### **Was genau wird evaluiert?**

Ich würde die Evaluation in fünf Bereiche unterteilen:

| Evaluation                    | Metriken                                                     |
| ----------------------------- | ------------------------------------------------------------ |
| Queue identification          | Precision, Recall für identifizierte Queue-Objekte           |
| Operation identification      | Precision, Recall für Send- und Receive-Aufrufstellen        |
| Queue association             | Korrektheit der Zuordnung von Operationen zu Queue-Objekten  |
| Execution context association | Korrektheit der Zuordnung von Operationen zu Tasks bzw. ISRs |
| Communication reconstruction  | Precision, Recall der abgeleiteten Send-Receive-Beziehungen  |

Zusätzlich kannst du die Klassifizierung der Transfer-Semantik als eigene Metrik betrachten.

Die Runtime- und Memory-Kosten deiner Analyse bleiben ebenfalls relevant.

### **Der wichtige Unterschied: Shared-Queue-Beziehung vs. tatsächlicher Datenfluss**

Das ist einer der Kritikpunkte deines Betreuers, den du unbedingt explizit adressieren solltest.

Betrachten wir folgendes Beispiel:

```
Task A:
    send(queue_1, data)

Task B:
    receive(queue_1, data)

Task C:
    receive(queue_1, data)
```

Deine Analyse wird zwei mögliche Kommunikationsbeziehungen finden:

```
Task A -> Task B
Task A -> Task C
```

Das bedeutet aber nicht, dass beide Empfänger tatsächlich Daten von Task A erhalten.

Es kann beispielsweise sein, dass Task B die Queue immer zuerst leert oder dass bestimmte Kontrollflussbedingungen dafür sorgen, dass Task C den Receive-Aufruf niemals erreicht.

Deine Analyse rekonstruiert also:

- Welche Send-Operationen dieselbe Queue verwenden.
- Welche Receive-Operationen dieselbe Queue verwenden.
- Welche Send-Receive-Paare dadurch grundsätzlich miteinander kommunizieren können.

Sie rekonstruiert nicht:

- Die tatsächliche Reihenfolge der Operationen.
- Welche konkrete Queue-Nachricht von welcher Receive-Operation verarbeitet wird.
- Ob zwei Operationen unter realen Ausführungsbedingungen gemeinsam erreichbar sind.
- Ob eine Nachricht tatsächlich übertragen wird.

Das sollte auch bei deiner Ground Truth berücksichtigt werden.

Du solltest deine Ground Truth deshalb aus dem Quellcode ableiten, indem du Queue-Objekte und deren Verwendung identifizierst. Anschließend vergleichst du die rekonstruierten strukturellen Beziehungen mit diesen Referenzbeziehungen.

Eine dynamische Evaluation wäre eine mögliche Erweiterung, ist aber für deinen eigentlichen Forschungsgegenstand nicht zwingend erforderlich.

### **Unaufgelöste Fälle berücksichtigen**

Ein weiterer wichtiger Punkt ist, dass du nicht alle Queue-Handles statisch auflösen können wirst.

Beispielsweise könnte eine Queue dynamisch erzeugt werden, während ihr Handle über mehrere Datenstrukturen weitergereicht wird, die deine Analyse nicht vollständig auflösen kann.

Ich würde solche Fälle nicht einfach aus der Evaluation entfernen.

Stattdessen solltest du drei Kategorien unterscheiden:

1. **Resolved:** Die Queue-Identität konnte eindeutig bestimmt werden.
2. **Ambiguous:** Es konnten mehrere mögliche Queue-Objekte bestimmt werden.
3. **Unresolved:** Die Queue-Identität konnte nicht bestimmt werden.

Für die Evaluation ergeben sich daraus zwei verschiedene Perspektiven:

- Wie korrekt sind die tatsächlich ausgegebenen Beziehungen?
- Welcher Anteil der vorhandenen Queue-Kommunikation konnte überhaupt rekonstruiert werden?

Damit kannst du beispielsweise hohe Precision bei gleichzeitig niedriger Coverage transparent darstellen.

### **Fehler durch Hestia berücksichtigen**

Da du Hestia für die Task-Identifikation verwenden möchtest, solltest du außerdem zwischen zwei Fehlerquellen unterscheiden:

**Queue reconstruction errors:** Fehler bei der Identifikation von Queues, Send-/Receive-Aufrufen und deren Beziehungen.

**Task identification errors:** Fehler, die bereits durch eine falsche oder unvollständige Task-Identifikation entstehen.

Eine sinnvolle Evaluation wäre daher:

- Zunächst führst du deine Queue-Analyse mit manuell bekannten Task-Einstiegspunkten aus. Dadurch kannst du die Queue-Rekonstruktion unabhängig von Hestia bewerten.
- Anschließend verwendest du die Task-Ergebnisse von Hestia und misst die Qualität des vollständigen Verfahrens.

Zusätzlich solltest du die Genauigkeit von Hestia selbst auf deinen Testprogrammen erfassen.

Dadurch kannst du später nachvollziehbar darstellen, welche Fehler durch deine eigene Implementierung und welche durch eine vorgelagerte Komponente verursacht wurden.

## **5. Mein konkreter Formulierungsvorschlag für dein Exposé**

Die folgenden Abschnitte würde ich als Ersatz für deine bisherige `Goals`-Section verwenden. Ich habe sie bewusst auf Englisch formuliert, damit du sie direkt in dein Exposé übernehmen und weiter anpassen kannst.

```
\section*{Goals}

Existing approaches to static analysis of firmware either focus on
Linux-based systems or analyze data flow within individual tasks.
However, communication between tasks in RTOS-based firmware is often
implemented through RTOS-specific primitives such as queues. The
relationship between communicating tasks is implicitly established
through shared queue objects and is therefore not directly visible
in the call graph.

The goal of this thesis is to develop an RTOS-independent approach
for statically reconstructing queue-based inter-task communication
in single-binary firmware. To achieve this, the thesis first derives
an abstract model of queue-based communication from different RTOS
implementations. Based on this model, a static analysis is developed
to identify queue objects, queue operations, and their associated
execution contexts in binary firmware. The resulting communication
graph represents potential communication relationships between
send and receive operations accessing the same queue object.

The thesis addresses the following research questions:

\begin{itemize}
    \item RQ1: What are the common semantic properties of
    queue-based inter-task communication across different RTOSes,
    and how can they be represented in an RTOS-independent model?

    \item RQ2: How can queue objects, queue operations, and their
    associated execution contexts be statically identified and
    related in binary firmware?

    \item RQ3: How accurately and efficiently can the proposed
    approach reconstruct the specified communication model across
    different RTOS implementations?
\end{itemize}


\paragraph{RQ1}
To derive an RTOS-independent communication model, this question
examines the queue implementations and their usage in selected
RTOSes, including FreeRTOS, Zephyr, and RIOT. The investigation
focuses on the semantic properties relevant to reconstructing
inter-task communication rather than on the individual API
implementations.

First, the creation and initialization of queue objects and the
representation and storage of their handles are examined.
This includes how handles are assigned, copied, and passed between
functions, as well as whether multiple handles can refer to the
same queue object.

Second, the available queue operations are analyzed, including
send and receive operations and their variants, such as
non-blocking and interrupt-context operations.

Third, the association between queue operations and their
execution contexts is examined. This includes identifying which
tasks or interrupt service routines access a particular queue
and accounting for functions that are called from multiple
execution contexts.

Finally, the data transfer semantics are investigated to
distinguish between queues transferring values and queues
transferring references to data.

Based on these findings, I derive a common abstraction consisting
of queue objects, queue operations, and execution contexts, as
well as the relationships between them. The abstraction defines
which properties must be recovered by the static analysis and
provides a mapping from the APIs of the selected RTOSes to the
common model.


\paragraph{RQ2}
Based on the abstract communication model from RQ1, this question
investigates how its entities and relationships can be recovered
from a single firmware binary.

The firmware is lifted to P-code using pypcode, the Python binding
of Ghidra's SLEIGH engine~\cite{angr_pypcode}. The lifted code is
used to recover functions, control-flow graphs, and the call graph.
User-defined tasks are identified using Hestia~\cite{brinza_hestia_2026}.
These existing components provide the foundation for the analysis;
the focus of this thesis is the reconstruction of queue-based
communication.

The main challenge is resolving queue identities across the
program. Queue handles can be stored in different memory locations,
passed between functions, or accessed through aliases and wrapper
functions. Therefore, the analysis must identify queue creation
sites and track the corresponding handles to determine which
queue object is referenced by each operation.

Furthermore, the analysis identifies send and receive operations
and associates them with their respective queue objects and
execution contexts. This requires resolving the queue handle
argument of each operation and determining which tasks or
interrupt service routines can reach the corresponding call site.
Functions called from multiple execution contexts must be
associated with all applicable contexts.

Based on these associations, a typed communication graph is
constructed. It contains execution contexts, queue objects, and
queue operation sites as nodes. The graph represents which
execution contexts perform which operations and which queue
objects are accessed by these operations.

For each queue object, the analysis derives potential
send-to-receive relationships between all identified send and
receive operation sites accessing that object. These
relationships represent potential communication based on a
shared queue object; they do not imply that the corresponding
operations are necessarily executed in a feasible runtime order
or that a particular message is transferred between them.

Additionally, the analysis classifies the data transfer semantics
of each queue, distinguishing between value-based and
reference-based data transfer where this can be determined
statically. Cases in which queue identities or transfer
semantics cannot be resolved are explicitly represented as
ambiguous or unresolved.


\paragraph{RQ3}
The proposed approach is evaluated using firmware implementations
for the selected RTOSes. The dataset consists of self-written
test programs covering different queue usage patterns, available
RTOS examples, and real-world firmware where suitable examples
are available. A case study using the Crazyflie firmware by
Bitcraze is included as a real-world example.

The test programs are compiled for ARM Cortex-M architectures.
For each sample, a ground truth is derived from the source code.
It specifies the queue objects, their creation sites, the
associated send and receive operations, their execution contexts,
and the resulting potential communication relationships.

The evaluation measures the correctness of the reconstructed
communication graph using precision and recall. These metrics
are applied separately to queue identification, operation
identification, queue-to-operation associations, execution
context associations, and derived send-to-receive relationships.
The classification of data transfer semantics is evaluated
separately.

An important distinction is made between shared-queue
relationships and feasible runtime data flow. The ground truth
describes which send and receive operations access the same
queue object. Consequently, the evaluation measures whether
the analysis correctly reconstructs these structural
relationships, not whether a particular message can actually
travel between two operations under specific runtime conditions.

Furthermore, the evaluation accounts for unresolved and
ambiguous cases by measuring the proportion of queue objects
and operations for which the analysis can establish a reliable
association. This allows the precision of the reconstructed
relationships to be considered together with the overall
reconstruction coverage.

Since task identification relies on Hestia, its accuracy is
evaluated separately. To distinguish errors introduced by
task identification from errors in queue reconstruction, the
analysis is evaluated both with manually established task
entry points and with the task identification results provided
by Hestia.

Finally, the runtime and memory consumption of the analysis
are measured. The results are used to assess the feasibility
of the approach and to discuss its limitations, including
queue objects whose identities cannot be resolved statically
and communication mechanisms outside the scope of the
proposed model, such as semaphores and shared memory.
```

## **6. Was ich an deinem bisherigen Ansatz außerdem ändern würde**

Es gibt noch drei konzeptionelle Entscheidungen, die ich vor der Abgabe mit deinem Betreuer abstimmen würde.

### **A. Andere RTOSes sollten Teil der Hauptarbeit sein**

Dein Betreuer schreibt ausdrücklich, dass er eine Abstraktion über FreeRTOS hinaus bevorzugt.

Ich würde daher nicht mehr schreiben:

> Optionally, the approach will be transferred to other RTOSes such as Zephyr or RIOT.

Damit machst du die RTOS-Unabhängigkeit zu einem optionalen Ziel, obwohl sie eigentlich Teil deiner Motivation und deines Beitrags ist.

Besser wäre:

> The approach is designed around an RTOS-independent communication model, which is instantiated through RTOS-specific API mappings for FreeRTOS, Zephyr, and RIOT.

Du musst allerdings den Umfang kontrollieren. Drei RTOSes vollständig zu unterstützen und zu evaluieren kann für eine Masterarbeit recht umfangreich werden. Eine gemeinsame Analyseimplementierung mit zunächst gezielt begrenzten API-Abdeckungen ist deshalb sinnvoller als der Anspruch, alle denkbaren Kommunikationsfunktionen der drei RTOSes zu unterstützen.

### **B. Taint Analysis würde ich aus den Kernzielen entfernen**

Deine bisherige Formulierung:

> An optional application is to use the graph to extend taint propagation across task boundaries.

Ist als mögliche Motivation interessant. Ich würde sie aber nicht als Teil deiner eigentlichen Forschungsziele behandeln.

Der Grund: Die korrekte Rekonstruktion von Queue-Kommunikation ist bereits ein eigenständiges Forschungsproblem. Eine zusätzliche Taint-Analyse würde eine weitere Fragestellung aufmachen: Wie müssen Quellen, Senken und Datenflusssemantik über Task-Grenzen hinweg modelliert werden?

Das wäre eine sinnvolle Weiterentwicklung auf Basis deiner Ergebnisse, aber nicht unbedingt Teil der Masterarbeit.

Du kannst am Ende der Arbeit als mögliche Anwendung diskutieren, dass der rekonstruierte Graph eine Grundlage für taskübergreifende Taint Propagation bildet.

### **C. Den Begriff „Data Flow“ möglichst genau verwenden**

Ich würde in deinem Exposé konsequent zwischen diesen drei Begriffen unterscheiden:

| Begriff                    | Bedeutung in deiner Arbeit                                                                                                         |
| -------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| Shared-queue relationship  | Zwei Operationen greifen auf dasselbe Queue-Objekt zu.                                                                             |
| Potential communication    | Eine Send-Operation und eine Receive-Operation bilden aufgrund des gemeinsamen Queue-Objekts ein mögliches Kommunikationspaar.     |
| Feasible runtime data flow | Eine konkrete Nachricht kann unter bestimmten Laufzeitbedingungen tatsächlich von einer Send- zu einer Receive-Operation gelangen. |

Deine Analyse liefert primär die ersten beiden Informationen. Das ist bereits ein interessantes Ergebnis und sollte nicht durch eine zu weitreichende Verwendung von „data-flow reconstruction“ verwässert werden.

## **7. Meine Empfehlung für die finale Ausrichtung**

Ich würde die wissenschaftliche Eigenleistung deiner Arbeit letztlich auf drei Beiträge konzentrieren:

**Contribution 1 – RTOS-independent communication model**

Ein abstraktes Modell für Queue-basierte Inter-Task-Kommunikation, abgeleitet aus den Gemeinsamkeiten und Unterschieden ausgewählter RTOS-Implementierungen.

**Contribution 2 – Static communication reconstruction**

Ein Verfahren zur Identifikation von Queue-Objekten, Queue-Operationen und Execution Contexts in Binärdateien sowie zur Rekonstruktion ihrer Beziehungen.

**Contribution 3 – Empirical evaluation**

Eine Evaluation der Korrektheit, Abdeckung und Effizienz des Verfahrens anhand von kontrollierten Testprogrammen und realer Firmware aus mehreren RTOS-Umgebungen.

Der wichtigste konzeptionelle Wechsel ist: **Du untersuchst nicht mehr, wie man FreeRTOS-Queue-Aufrufe analysiert, sondern wie sich ein allgemeines Kommunikationsmodell für RTOS-Firmware aus Binärdateien rekonstruieren lässt.** FreeRTOS, Zephyr und RIOT sind dann konkrete Implementierungen, anhand derer du die Allgemeingültigkeit deines Modells untersuchst.

Damit sind Research Gap, Methode und Evaluation deutlich enger miteinander verbunden. Besonders die explizite Definition des Graphen in RQ2 ist entscheidend: Sie gibt dir eine klare Spezifikation, gegen die du in RQ3 evaluieren kannst.
