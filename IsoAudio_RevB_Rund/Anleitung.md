# IsoAudio · Revision B · Kompakt
 
Variante mit 57 tangentialen Leiterbahnbögen. Die Abmessungen, Bauteile und Anschlüsse entsprechen Revision B. Nach Änderungen an den Bögen die Kupferflächen neu füllen und den DRC wiederholen.

USB-C-Soundkarte für den Labortest. Der Entwurf ist elektrisch und mechanisch noch nicht an einem Muster geprüft. Vor einer Serie zuerst ein Exemplar aufbauen. Die Trennung dient der Vermeidung von Masseschleifen bei Kleinspannung. Sie ist keine Schutzisolation gegen gefährliche Spannungen.

## Projekt öffnen

Iso.kicad_pro in KiCad 10 mit installierten Standard-Footprints öffnen. Die Symbolbibliothek und beide Bibliothekstabellen im Projektordner belassen. Der Schaltplan verbindet gleichnamige Netze über lokale Labels. Die SVG-Datei lässt sich ohne KiCad im Browser vergrössern. Die Referenzen des Bestückungsdrucks sind feste Texte. Nach dem Verschieben oder Neunummerieren von Bauteilen mitprüfen. Die CSV nennt die Bauteilursprünge relativ zur linken oberen Platinenecke. Sie ist keine maschinenspezifische Bestückungsdatei.

## Anschlüsse und Betrieb

- J1 ist ein USB-C-Geräteanschluss für USB 2.0 Full Speed. Ein Datenkabel und einen stabilen 5-V-Port verwenden. Kein USB-PD. R1 und R2 sind die beiden CC-Abschlüsse.
- U2 trennt D+ und D−. U3 versorgt die Audioseite mit geregelten 5 V, laut Hersteller bis 200 mA. FB1 und C7 filtern die Analogversorgung. Die Audiobuchsen teilen sich GA. PC-Masse GH und Kabelschirm sind miteinander verbunden. GA darf weder durch das Gehäuse noch durch Messleitungen mit GH verbunden werden. Brummen zwischen zwei an J2 und J3 angeschlossenen Geräten bleibt möglich.
- U1 arbeitet im Headset-Modus mit internem ADC und interner Takterzeugung. MODE und PWRSEL liegen auf GA. Damit meldet sich der Codec für Busbetrieb mit 500 mA an. Dieser Wert ist keine Messung der Stromaufnahme. Externer Wandler und Isolator bleiben bei Suspend versorgt. USB-Konformität, insbesondere Einschaltstrom, Strom vor Konfiguration und im Suspend, ist offen.
- J2 ist ein Stereoausgang für einen hochohmigen AUX-Eingang oder Kopfhörer. Spitze links, Ring rechts, Schaft GA. C15/C16 sperren Gleichspannung. Die 39-Ohm-Widerstände verringern den Pegel bei niederohmigen Kopfhörern, der Bass hängt von der Last ab. Keine passiven Lautsprecher direkt anschliessen.
- J3 ist für ein PC-Elektretmikrofon mit dreipoligem 3,5-mm-Stecker ausgelegt. Spitze Signal, Ring Speisung über R10, Schaft GA. R11 mit 0 Ohm verbindet Spitze und Ring für eine Zweidrahtkapsel an einem TRS-Stecker. Für getrennte Signal- und Speiseadern R11 weglassen. Bei einem TS-Monostecker wird der Ring auf Masse gelegt. Dafür einen passenden TRS-Adapter verwenden, der den Ring frei lässt. Für vierpolige Headsets wird ein passender Splitter benötigt. Kein 48-V-XLR-Eingang.

## Fertigung und Bestückung

Gerber_B_Rund.zip enthält nur die Fertigungslagen und Bohrdaten. Vor Bestellung im CAM-Viewer des Herstellers die vier Kupferlagen, die Kontur und alle zehn metallisierten Langlöcher kontrollieren. PTH und NPTH getrennt laden. Platine 69 × 32 mm, FR-4, 1,6 mm. Lagenfolge F.Cu, In1.Cu (getrennte Masseflächen), In2.Cu (Versorgungen), B.Cu. Vias 0,60/0,30 mm. Layoutregeln mindestens 0,15 mm Kupferabstand und 0,18 mm Kupferabstand zu Bohrungen fremder Netze. Beim USB-C-Footprint beträgt der kleinste Abstand zum Positionierloch rund 0,194 mm. Fabrikfähigkeit vor Freigabe bestätigen. USB-Leitungen sind für Full Speed kurz geführt, die Impedanz ist für den konkreten Lagenaufbau nicht verifiziert.

Alle Bauteile oben montieren. Widerstände 1 %, mindestens 0,1 W. F1 träge 500 mA, 1206 für Gleichspannung, möglichst niedriger Spannungsabfall. Keramikkondensatoren X7R oder X5R, mindestens 10 V, C19 50 V. Bei 10 µF in 0805 die Restkapazität unter Betriebsspannung kontrollieren. C15 und C16 radial, 100 µF, 10 V, Durchmesser maximal 6,3 mm, Raster 2,5 mm. Plus zum Codec, Minus zur Buchse. FB1 ist eine Ferritperle. H1 bis H4 sind Bohrungen für M2,5. Isolierende Befestigung verwenden.

U1 mit Pin 1 links unten an der Dreiecksmarke montieren, U2 mit Pin 1 links oben. U3 Pin 1 ist das rechteckige Lötauge links. Die Typen CM108, CM108AH und andere DC/DC-Module nicht ungeprüft einsetzen. Bei J1, J2 und J3 vor Bestellung die mechanischen Zeichnungen, Schaftlänge und Pinfolge der konkret lieferbaren Varianten abgleichen.

## Erstinbetriebnahme

1. Unbestromt unter Vergrösserung auf Lötbrücken prüfen, besonders U1 und J1. Zwischen GH (U3.1) und GA (U3.6) darf kein dauerhafter Durchgang bestehen. Versorgung jeweils gegen ihre eigene Masse auf Kurzschluss prüfen.
2. Zuerst nur J1, R1, R2, F1, U3, FB1 und die Versorgungs-Kondensatoren bestücken. Ohne angeschlossenen PC über einen USB-Prüfadapter mit strombegrenzten 5 V versorgen. Bei dauerhaftem Stromlimit oder Erwärmung sofort abschalten. U3.2 gegen U3.1 und U3.4 gegen U3.6 messen. Beide sollen nahe 5 V liegen. C7.1 gegen GA ebenfalls prüfen. Vor Weiterarbeit trennen und Kondensatoren entladen.
3. Rest bestücken. Erneut ohne PC prüfen. An C4.1 gegen GH und C6.1 gegen GA je etwa 3,3 V erwarten. Auf der Audioseite C13.1 etwa 1,8 V, C14.1 etwa 3,3 V, C11.1 etwa 3,6 V, C17.1 etwa 1,75 V und C18.1 unbelastet etwa 3 V prüfen. Bei deutlicher Abweichung abschalten. Für die Messungen ein potentialfreies Multimeter verwenden.
4. Laborspeisung abziehen. Über einen geschützten USB-Hub verbinden. Beide Steckerorientierungen prüfen. Aufnahme und Wiedergabe müssen im Betriebssystem erscheinen. Bei Aussetzern die 5-V-Spannungen unter Last, D+/D−, die vier 24-Ohm-Widerstände und die Einschaltreihenfolge von U2 und U1 kontrollieren.
5. Vor Anschluss eines Kopfhörers den Gleichanteil nach dem Einschwingen mit je 10 kOhm von Spitze und Ring nach GA messen. Er sollte nahe null liegen. Zuerst leise an einem AUX-Eingang links und rechts getrennt prüfen. Anschliessend mit passendem Mikrofon aufnehmen und gleichzeitige Wiedergabe testen. Rauschen und Brummen im späteren Aufbau mit gleicher Verstärkung vergleichen.
6. Vor Dauerbetrieb Versorgung unter Last, Erwärmung, Störpegel des Wandlers sowie wiederholtes Anstecken und Aufwachen testen. Es gibt keine zusätzlichen TVS-Schutzdioden. Für ein Seriengerät ESD, EMV und USB-Strommanagement gesondert entwickeln und prüfen.

## Prüfstand der Dateien

KiCad 10.0.8 hat die gefüllten Kupferflächen, Verbindungen und die Übereinstimmung zwischen Schaltplan und Board geprüft. Die Berichte liegen bei. Die vereinfachten Schaltplansymbole verwenden passive Pins. Der ERC bestätigt daher keine Pinrichtungen, Betriebsspannungen oder Funktion. Es liegen weder Messungen noch ein Bau- oder Zertifizierungsnachweis vor.

## Herstellerunterlagen

- [C-Media CM108B, Pinbelegung und Betriebsarten](https://www.cmedia.com.tw/storage/upload/sync_file/E02-0045%20CM108B_Datasheet_v1.41.pdf)
- [C-Media Application Notes, insbesondere 3.2, 3.4 und 5.4](https://www.cmedia.com.tw/storage/upload/sync_file/E07-0020%20HS-100B_CM108B_CM119B_Application%20Notes_v1.%2050.pdf)
- [Analog Devices ADuM3160, Pinbelegung und Full-Speed-Beschaltung](https://www.analog.com/media/en/technical-documentation/data-sheets/ADuM3160.pdf)
- [Traco Power TMR 1, Wandlerspezifikation und Anschlüsse](https://www.tracopower.com/products/tmr1.pdf)

## Gehäuse für Revision B

Die Leiterplatte braucht 984 mm² weniger Fläche als Revision A. Die Bauteilhöhe bleibt unverändert. Die Durchbrüche und Bohrungen müssen neu positioniert werden. Alle Koordinaten in Millimetern ab der linken oberen Platinenecke, Blick auf die Bestückungsseite. X läuft nach rechts, Y nach unten.

| Montagepunkt | X | Y |
|---|---:|---:|
| H1 | 3,50 | 3,50 |
| H2 | 35,50 | 2,95 |
| H3 | 15,00 | 28,50 |
| H4 | 48,10 | 29,00 |

Vier nicht metallisierte Bohrungen Ø 2,7 mm. Schmale, isolierende M2,5-Befestigung mit maximal 4,5 mm Kopfdurchmesser vorsehen. Besonders bei H2 den Abstand zu den Durchkontaktierungen prüfen. Die Platine nahe den Audiobuchsen beim Einstecken mechanisch abstützen.

USB-C sitzt links bei Y = 22,50 mm. Die Buchsen rechts liegen bei Y = 8,50 mm (OUT) und 23,50 mm (MIC). Der Achsabstand ist 15 mm. Für gleichzeitig eingesteckte Kabel Stecker mit weniger als 15 mm Aussendurchmesser vorsehen. Gehäusewand und Steckerüberstand vor dem Fräsen mit den realen Buchsen abgleichen.
