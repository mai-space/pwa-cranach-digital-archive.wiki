## 13.08.2019
#### Erledigt:
- PWA Tests (Online/Offline Daten)
#### To-Do:
- QR-Scanner Implementierung (funktioniert es?)

## 14.08.2019
#### Erledigt:
- Frühes Stadium des CDAA mit QR-Scanner, Scan-Verlauf und Galerie
  - Getestet auf Microsoft Surface und Samsung Galaxy S7
#### To-Do:
- Code Refactoring
- Style/Theme Anpassungen in Kooperation mit @inf166
- Implementierung der PWA-Funktionalität

## 21.08.2019 
#### Erledigt:
- Kleine (undokumentierte) Fehlerbehebungen
- Verlinkung von Galerie und Scan-Verlauf -> Gemälde direkt ansteuerbar
- Start/Stop/Restart Camera um Batterieverbrauch zu verringern
#### To-Do:
- Implementierung der PWA-Funktionalität

## 03.09.2019 
#### Erledigt:
- Kleine Bugfixes & Style Updates
- Änderung der QR-Code Validierung
- Info-Seite auf Styles angepasst
- "fakeAPI" aktualisiert um eine erweiterte Bildansicht zu ermöglichen
- Erweiterte Bildansicht + Navigation hinzugefügt
#### To-Do:
- Styling der Info-Seite
- Styling der erweiterten Bildansicht -> Benötigt Rework von @inf166
- *Implementierung der PWA-Funktionalität*

## 04.09.2019 
#### Erledigt:
- Implementierung der PWA-Funktionalität
  - Manifest & Icons
  - Service-Worker
- Static Asset Caching
  - Web App (Styles, Scripts, ...)
  - Galerie Daten (gallery.json)
- Dynamic Asset Caching
  - Thumbnail Bilder
  - Bilder aus der erweiterten Bildansicht (sollen vom caching ausgenommen werden)
#### To-Do:
- Service-Worker Verbesserungen (siehe kommentare)
- Styling Verbesserungen von/mit @inf166
  - Neue Navigation Bugs
  - Erweiterte Bildansicht
#### Kommentare:
> - Die Installation der PWA auf Android-Geräten funktioniert einwandfrei. 
> - Die PWA funktioniert offline, benötigt aber mehrere Reloads um Bilder aus dem dynamischen Cache abzurufen.
>   - Sollte für den Prototypen ausreichen, kann aber verbessert werden.
> - Bilder der erweiterten Bildansicht werden gecached
>   - Sollten vom Caching ausgeschlossen werden um Speicherplatz zu sparen
>   - Die erweiterte Bildansicht ist sowieso nur mit Internetverbindung aufrufbar

## 05.09.2019 
#### Erledigt:
- Navigation Icon Styling verbessert
- Dynamic Caching verbessert
#### To-Do:
- Weitere Service-Worker Verbesserungen
- Weiteres Page Styling

## 06.09.2019
#### Erledigt:
- Neukonzeptionierung und Umstrukturierung des GitHub Repositories
  - Beinhaltet die Zusammenlegung von Branches

## 07.09.2019
#### Erledigt:
- Allgemeine Fehlerbehebungen
- Refactoring der Navigation
- Überarbeitung des Service-Workers (siehe kommentare)
#### To-Do:
- Funktion zur Vergrößerung von Bildern aus der erweiterten Bildansicht
- Suchfunktion für die Galerie
#### Kommentare:
> - Der dynamische Cache funktioniert nun, es treten keine Fetching-Issues mehr auf und es werden nicht länger mehrere Reloads benötigt, um Daten ordnungsgemäß aus dem Cache abzurufen.
> - Bilder aus der erweiterten Bildansicht werden immernoch gecached, aber bis auf Weiteres ist das kein Problem

## 08.09.2019
#### Erledigt:
- Suchfunktion für die Galerie

## 11.09.2019
#### Erledigt:
- Funktion zum ein- und ausblenden von Infotexten
- Behebung eines Fehlers, bei dem der Scanverlauf jedes Mal umgekehrt wurde
#### To-Do:
- Ausschluss von alternativen Ansichten beim Caching
- Bildvergrößerung & Zoomfunktion (Lightbox)
- Lokale Speicherung des Scanverlaufs + Möglichkeit zum Zurücksetzen (IndexedDB)

## 12.09.2019
#### Erledigt:
- Alternative Ansichten vom dynamischen Caching ausgeschlossen
#### To-Do:
- Bildvergrößerung & Zoomfunktion (Lightbox)
- Lokale Speicherung des Scanverlaufs + Möglichkeit zum Zurücksetzen (IndexedDB)

## 13.09.2019
#### Erledigt:
- Bildvergrößerung des Hauptbildes und alternativer Ansichten mittels Lightbox
  - Lightbox v2 beinhaltet keine Zoomfunktion, ist aber seit Jahren für v3 geplant
  - Warum keine andere Library? Lightbox ließ sich einfach im bestehenden Script umsetzen
#### To-Do:
- Lokale Speicherung des Scanverlaufs + Möglichkeit zum Zurücksetzen (IndexedDB)

## 19.09.2019
#### Erledigt:
- Kleine Fehlerbehebungen
- Lokale Speicherung des Scanverlaufs + Möglichkeit zum Zurücksetzen (IndexedDB)

## 19.09.2019 - 21.09.2019
#### Erledigt:
-  Großteil der Dokumentation & Reflexion der Projektarbeit