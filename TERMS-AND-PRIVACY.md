# DockShelf – Nutzungsbedingungen und Datenschutzhinweise

*Stand: 10. Dezember 2026 · gilt für DockShelf ab Version 1.0.0 · English version below*

**Kurz gesagt:** DockShelf ist ein kostenloses Hobbyprojekt. Es arbeitet auf deinem Mac: kein Konto, keine Werbung, keine Analyse. Ins Internet geht DockShelf nur, um bei GitHub nach Updates zu fragen (abschaltbar), und wenn du das Teilen einschaltest: Dann gehen Dateien, die du anderen DockShelf-Nutzern schickst, Ende-zu-Ende-verschlüsselt über meinen Server. Du nutzt die App auf eigenes Risiko; bitte sichere wichtige Daten.

## 1. Anbieter und Kontakt

DockShelf wird privat und unentgeltlich entwickelt und weitergegeben von:

Maxim Ratke\
maxxerzy@gmail.com

DockShelf ist kein Produkt von Apple Inc. und steht in keiner Verbindung zu Apple oder zu den Anbietern anderer Dock- oder Shelf-Apps. macOS, AirDrop und Apple Intelligence sind Marken von Apple Inc.

## 2. Nutzungsbedingungen

**2.1 Nutzungsrecht.** Du darfst DockShelf kostenlos auf deinen eigenen Macs installieren und nutzen. Weitergeben darfst du DockShelf nur unverändert und unentgeltlich. Verkaufen, Verändern oder Weiterverbreiten in veränderter Form ist nicht erlaubt, soweit das Gesetz nichts anderes zwingend vorsieht.

**2.2 Stand der Software.** DockShelf ist ein Vorab- und Hobbyprojekt. Die App ist nicht von Apple notarisiert und nutzt zum Teil nicht öffentliche macOS-Schnittstellen. Nach macOS-Updates kann sie deshalb ganz oder teilweise nicht mehr funktionieren. Es besteht kein Anspruch auf Fehlerbehebung, Support, Updates oder dauerhafte Verfügbarkeit.

**2.3 Deine Dateien.** DockShelf kann auf deine Anweisung hin Dateien kopieren, verschieben, umbenennen, komprimieren, umwandeln, per AirDrop, über Teilen-Dienste oder an gekoppelte DockShelf-Nutzer senden und in den Papierkorb legen. Was du sendest, verantwortest du selbst. Prüfe solche Aktionen und sichere wichtige Daten regelmäßig, zum Beispiel mit Time Machine.

**2.4 Haftung.** DockShelf wird dir geschenkt. Ich hafte deshalb nur für Vorsatz und grobe Fahrlässigkeit sowie für Mängel, die ich arglistig verschwiegen habe. Unberührt bleibt die Haftung für Schäden aus der Verletzung des Lebens, des Körpers oder der Gesundheit und nach dem Produkthaftungsgesetz.

**2.5 Updates.** Updates werden nur aus der offiziellen Veröffentlichungsquelle geladen und vor der Installation anhand einer digitalen Signatur geprüft. Mit der Installation eines Updates gelten die dann beiliegenden Bedingungen.

**2.6 Open-Source-Bestandteile.** DockShelf enthält das Update-Framework Sparkle (MIT-Lizenz) und das Programm FFmpeg mit LAME (LGPL). Die vollständigen Lizenztexte und den Hinweis zu den Quellen findest du in der App unter Einstellungen › Datenschutz & Nutzungsbedingungen.

**2.7 Schlussbestimmungen.** Es gilt deutsches Recht. Wenn du Verbraucher bist, bleibt der Schutz durch zwingende Vorschriften des Staates, in dem du deinen gewöhnlichen Aufenthalt hast, unberührt. Sollte eine Bestimmung unwirksam sein, bleiben die übrigen wirksam.

## 3. Datenschutzhinweise

**3.1 Verantwortlicher.** Verantwortlich im Sinne der Datenschutz-Grundverordnung (DSGVO) ist die in Abschnitt 1 genannte Person, soweit überhaupt Daten an sie gelangen. Das ist beim normalen Betrieb nicht der Fall, sondern nur, wenn du mir selbst eine E-Mail schickst (Abschnitt 3.4) oder das Teilen nutzt (Abschnitt 3.6).

**3.2 Grundsatz: alles bleibt auf deinem Mac.** DockShelf hat keine Benutzerkonten, keine Analyse- oder Tracking-Werkzeuge, keine Werbung, keine Absturzberichte an mich und, außer für das optionale Teilen (Abschnitt 3.6), keinen eigenen Server. Inhalte deiner Dateien, deiner Zwischenablage oder deines Bildschirms werden nie lesbar an mich oder Dritte übertragen. Die folgende Verarbeitung findet ausschließlich lokal statt:

- **Datei-Shelf.** Für abgelegte Dateien speichert DockShelf Name, Pfad, ein macOS-Lesezeichen, Datum, Farbmarkierung und die Zugehörigkeit zu einem Set unter `~/Library/Application Support/DockShelf`. Wenn du unter Einstellungen › Datei-Shelf „Kopien statt Verweisen speichern“ einschaltest (und immer bei Kurzbefehlen und iPhone-Importen), liegt dort auch eine Kopie der Datei. Die Einträge bleiben, bis du sie entfernst. Nicht mehr benötigte Kopien legt DockShelf beim nächsten Start in den Papierkorb.
- **Ordner-Shelves (Bildschirmfotos, Downloads, Schreibtisch, eigener Ordner).** Was das linke und das rechte Shelf zeigen, wählst du selbst, darunter deinen Bildschirmfoto-Ordner, „Downloads“, den Schreibtisch oder einen Ordner deiner Wahl. DockShelf liest dafür Namen, Datumsangaben, Art und Größe aller Dateien auf der obersten Ebene dieser Ordner und zeigt bei Bildschirmfotos und Downloads die neuesten, beim Schreibtisch und bei einem gewählten Ordner alles, was darin liegt. Deinen Bildschirmfoto-Ordner und „Downloads“ liest DockShelf so immer, auch wenn kein Shelf sie zeigt: für die Zahl neuer Objekte am Menüleistensymbol, für ⌃⌥⌘A (das neueste Bildschirmfoto oder den neuesten Download per AirDrop senden) und für die Suche, die alle Dateien darin umfasst. Bewegst du den Zeiger auf ein Bild, ein PDF oder ein Textdokument (Text, Markdown, RTF, Word) oder suchst du danach, liest DockShelf den enthaltenen Text – in Bildern und gescannten PDFs erkennt es ihn mit Apples Vision-Framework – und bildet mit Apple Intelligence eine kurze Zusammenfassung und Stichwörter, beides direkt auf dem Gerät. Das Modell erhält dafür den Text, den Dateinamen, die Bildgröße oder Seitenzahl, bei Downloads die Website, von der die Datei stammt (aus der „Woher“-Angabe von macOS), und, wo das Modell Bilder versteht, eine verkleinerte Fassung des Bildes oder der ersten PDF-Seite. Die Ergebnisse liegen nur im Arbeitsspeicher und verschwinden beim Beenden, es sei denn, du schaltest die Spotlight-Suche ein (nächster Punkt). Du kannst das unter Einstellungen › Shelves mit „Text und Schlagwörter erkennen (auf diesem Mac)“ abschalten.
- **Bildschirmfotos in Spotlight durchsuchbar machen (optional, standardmäßig aus).** Wenn du unter Einstellungen › Shelves „Bildschirmfotos in Spotlight durchsuchbar machen“ einschaltest, erkennt DockShelf im Hintergrund den Text der bis zu 500 neuesten Bildschirmfotos in deinem Bildschirmfoto-Ordner (nur Bilder; liegt der Ordner auf dem Schreibtisch, nur Bildschirmfotos und keine anderen Dateien) und übergibt ihn zusammen mit Dateiname, Pfad und Änderungsdatum an den Spotlight-Index von macOS. Hat Apple Intelligence für ein Bild bereits Stichwörter gebildet, kommen diese dazu. Der Index liegt lokal auf deinem Mac und wird von macOS verwaltet; DockShelf lädt dabei nichts hoch. Ob und wie Spotlight Ergebnisse oder Vorschläge auch auf deinen anderen Geräten oder mit Apple-Diensten nutzt, richtet sich allein nach Apples Spotlight-Einstellungen und Datenschutzbedingungen, nicht nach DockShelf. Damit nicht bei jedem Start alles erneut gelesen wird, speichert DockShelf in `~/Library/Application Support/DockShelf/spotlight-screenshots.json` eine Liste der bereits übergebenen Bildschirmfotos (Pfad und Änderungsdatum, keinen Text). Schaltest du die Option oder die Texterkennung ab, entfernt DockShelf alle eigenen Einträge aus Spotlight und löscht diese Liste. Einträge zu gelöschten oder verschobenen Bildschirmfotos entfernt DockShelf laufend.
- **Zwischenablage-Verlauf (optional, standardmäßig aus).** Wenn du ihn für eines der Shelves wählst, merkt sich DockShelf bis zu 30 kopierte Einträge nur im Arbeitsspeicher und löscht sie beim Beenden. Inhalte, die Passwort-Manager als vertraulich oder vorübergehend kennzeichnen, und Kopien aus den Apps „Passwörter“ und „Schlüsselbundverwaltung“ werden übersprungen. Andere Apps kennzeichnen sensible Inhalte nicht immer; behalte das im Blick.
- **Bedienungshilfen (Accessibility).** Mit dieser Berechtigung liest DockShelf nur die Position und Größe des Docks sowie, ob das vorderste Fenster im Vollbildmodus ist und auf welchem Bildschirm es liegt. DockShelf liest keine anderen Fensterinhalte, gibt nichts ein, klickt nichts an und ändert keine Einstellungen.
- **Tastenkürzel.** Die ⌃⌥⌘-Kürzel sind beim System registriert. DockShelf erfährt dadurch nur von diesen Tastenkombinationen, nicht von anderen Tastenanschlägen. Damit die Shelves einer Größenänderung des Docks live folgen, bemerkt DockShelf außerdem, wo die linke Maustaste gedrückt wird, und reagiert nur, wenn das auf dem Dock geschieht; die Position wird nicht gespeichert. Bei mehreren Bildschirmen achtet DockShelf zudem auf die Position des Mauszeigers am unteren Rand der anderen Bildschirme, um zu erkennen, wann das Dock dorthin wechselt; auch diese Position wird nicht gespeichert.
- **Einstellungen.** Deine Einstellungen liegen in `~/Library/Preferences/com.maxim.DockShelf.plist`. Dazu gehören gewählte Ordnerpfade, angeheftete Dateien und die Kennungen von Apps, die du unter Einstellungen › Datenschutz oder als Ausnahme für „In Vollbild-Apps ausblenden“ (Einstellungen › Verhalten) ausgewählt hast. Für Einstellungen › Datenschutz prüft DockShelf, welche dieser Apps gerade laufen.
- **Absturz- und Problemberichte.** Stürzt DockShelf ab, hängt oder wird unerwartet beendet, speichert die App eine kurze technische Zusammenfassung auf deinem Mac (Application Support/DockShelf/diagnostics.json): Datum, App-Version, Fehlercodes und die betroffenen Programmstellen – keine Dateinamen, Dateiinhalte oder persönlichen Daten. Es werden höchstens 10 Einträge für maximal 30 Tage aufbewahrt. Diese Zusammenfassung wird nie automatisch gesendet; sie ist nur in Diagnosedaten enthalten, die du selbst kopierst, oder in einer Feedback-Mail, die du selbst abschickst. macOS stellt diese Berichte über Apples MetricKit bereit; DockShelf lädt sie nirgendwo hoch.
- **Diagnose kopieren.** „Diagnose kopieren“ im Menüleisten-Menü legt einen kurzen technischen Bericht in die Zwischenablage, etwa macOS- und DockShelf-Version, Mac-Modell, Bildschirmauflösung, Stand der Dock-Erkennung, Berechtigungen, Tastenkürzel, was die Shelves zeigen (bei einem gewählten Ordner nur dessen Name), die Namen der Apps, die gerade eine Privatsphäre-Pause auslösen, und Update-Einstellungen. Er enthält keine Dateinamen und keine Dateiinhalte und bleibt auf deinem Mac, bis du ihn selbst irgendwo einfügst.

**3.3 Sichtbarkeit auf dem Bildschirm.** Die Shelves zeigen Dateinamen, Vorschaubilder, erkannten Text und gegebenenfalls kopierte Inhalte. Alles, was auf dem Bildschirm steht, kann in Bildschirmfotos, Aufnahmen und Bildschirmfreigaben landen. Solange eine der Apps läuft, die du unter Einstellungen › Datenschutz auswählst (etwa Konferenz-Apps), blendet DockShelf die Shelves aus. Eine Bildschirmfreigabe im Webbrowser erkennt DockShelf nicht; blende die Shelves dann mit ⌃⌥⌘X aus.

**3.4 Weitergabe nur durch dich.** Daten verlassen deinen Mac nur durch Aktionen, die du selbst auslöst: AirDrop, Teilen-Dienste (z. B. Mail oder Nachrichten), Senden an gekoppelte DockShelf-Nutzer (Abschnitt 3.6), Ziehen in andere Apps und Kopieren in die Zwischenablage. Die Zwischenablage kann von macOS per „Universelle Zwischenablage“ mit deinen anderen Apple-Geräten geteilt werden. Für diese Dienste gelten die Bedingungen ihrer Anbieter.

„Feedback senden…“ im Menüleisten-Menü öffnet in deinem eigenen Mail-Programm eine vorbereitete E-Mail an die Adresse aus Abschnitt 1. Automatisch wird nichts gesendet: Du siehst die E-Mail vorher und entscheidest selbst, ob und mit welchem Inhalt du sie abschickst. Schickst du sie ab, erhalte ich deine E-Mail-Adresse und den Inhalt der Nachricht. Ich nutze sie nur, um dein Feedback zu lesen und dir zu antworten, und lösche sie, wenn sie dafür nicht mehr gebraucht werden. Rechtsgrundlage ist Art. 6 Abs. 1 lit. f DSGVO; das berechtigte Interesse liegt darin, Fehler zu beheben und deine Nachricht zu beantworten. Für den Versand gelten die Bedingungen deines E-Mail-Anbieters.

**3.5 Update-Prüfung über GitHub.** DockShelf nutzt das Open-Source-Framework Sparkle. Einmal täglich und wenn du „Nach Updates suchen…“ wählst, ruft DockShelf eine Update-Liste von `raw.githubusercontent.com` ab. Gibt es eine neue Version, lädt DockShelf sie von `github.com` herunter, prüft ihre Signatur und installiert sie. Anbieter dieser Dienste ist GitHub, Inc., 88 Colin P. Kelly Jr. St., San Francisco, CA 94107, USA, ein Unternehmen von Microsoft.

- Dabei übermittelt dein Mac technisch notwendige Daten an GitHub: deine IP-Adresse, den Zeitpunkt, übliche Verbindungsdaten und die Kennung `DockShelf/<Version> Sparkle/<Version>`.
- Ein Systemprofil, Geräte- oder Nutzerkennungen werden nicht gesendet.
- Ich selbst erhalte keine dieser Daten; GitHub zeigt mir nur die Gesamtzahl der Downloads je Datei.
- Rechtsgrundlage ist Art. 6 Abs. 1 lit. f DSGVO. Das berechtigte Interesse liegt darin, dir Fehlerbehebungen und Sicherheitsupdates bereitzustellen.
- Die Daten werden in die USA übermittelt. GitHub verarbeitet sie in eigener Verantwortung und stützt die Übermittlung auf die in seiner Datenschutzerklärung genannten Garantien: <https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement>.
- Du kannst die automatische Prüfung und die automatische Installation jederzeit unter Einstellungen › Updates abschalten. Dann verbindet sich DockShelf nur noch, wenn du selbst nach Updates suchst.
- Wenn du DockShelf von GitHub herunterlädst, gilt dafür ebenfalls die Datenschutzerklärung von GitHub.

**3.6 Teilen mit anderen DockShelf-Nutzern (optional, standardmäßig aus).** Schaltest du unter Einstellungen › Teilen das Senden und Empfangen ein, kannst du dich einmal per Code mit anderen DockShelf-Nutzern koppeln und ihnen dann Dateien schicken. Dafür betreibe ich einen kleinen Server bei Cloudflare, Inc., 101 Townsend St., San Francisco, CA 94107, USA, die ihn in meinem Auftrag nach Art. 28 DSGVO betreibt.

- Dateien werden auf deinem Mac für den Empfänger verschlüsselt, bevor sie hochgeladen werden. Weder ich noch Cloudflare können ihren Inhalt oder ihre Namen lesen. Auch der Name, den du unter Einstellungen › Teilen angibst, geht nur verschlüsselt an die Personen, mit denen du gekoppelt bist; änderst du ihn, liegt er für jede von ihnen verschlüsselt auf dem Server, bis ihr euch entkoppelt.
- Der Server verarbeitet: deine IP-Adresse und übliche Verbindungsdaten bei jeder Anfrage; eine zufällige Kennung (aus einem Schlüssel, den DockShelf beim ersten Einschalten erzeugt und im Schlüsselbund deines Macs ablegt – kein Konto, keine E-Mail-Adresse); mit welchen Kennungen du gekoppelt bist; für jede Sendung Absender, Empfänger, Größe, Zeitpunkt und die verschlüsselten Daten; und, sobald der Empfänger eine Sendung abgeholt oder abgelehnt hat, eine Bestätigung oder einen Ablehnungsvermerk für den Absender. Für Kopplungscodes zählt der Server kurzzeitig Versuche je IP-Adresse und Kennung, um Missbrauch zu bremsen. Öffnest du einen Kopplungslink, ruft dein Browser eine Seite dieses Servers auf. Solange das Teilen eingeschaltet und jemand gekoppelt ist, hält DockShelf eine Verbindung zum Server offen, damit Sendungen sofort ankommen.
- Jedes Stück einer Sendung wird gelöscht, sobald der Empfänger es abgeholt hat – das kann schon während des Sendens geschehen; was übrig ist, spätestens nach 7 Tagen, eine Sendung, an der 24 Stunden lang nichts weitergeht, schon dann. Eine Empfangsbestätigung oder ein Ablehnungsvermerk wird gelöscht, sobald der Absender sie abgeholt hat, spätestens nach 7 Tagen. Ein Kopplungscode gilt 10 Minuten. Eine Kopplung bleibt gespeichert, bis einer von euch sie unter Einstellungen › Teilen entfernt; das hebt sie für beide auf und löscht noch nicht abgeholte Sendungen zwischen euch. Protokolle der Anfragen speichere ich nicht; Cloudflare verarbeitet Verbindungsdaten zum Betrieb und zum Schutz vor Angriffen.
- **Im selben Netzwerk direkt.** Seid ihr im selben Netzwerk (etwa im selben WLAN), schickt DockShelf die Datei direkt von Mac zu Mac, ohne den Server. Dafür macht sich DockShelf, solange das Teilen eingeschaltet und jemand gekoppelt ist, im lokalen Netzwerk über Bonjour unter einer Kennung bekannt, aus der nur deine gekoppelten Kontakte dich erkennen können; andere Geräte im Netzwerk sehen, dass dort ein DockShelf läuft. macOS fragt dich vorher einmal um Erlaubnis für das lokale Netzwerk. Auch auf diesem Weg ist die Datei verschlüsselt, und beide Seiten prüfen, dass sie miteinander gekoppelt sind. Du kannst das unter Einstellungen › Teilen abschalten; dann, ohne die Erlaubnis, oder wenn die direkte Verbindung nicht klappt, geht die Sendung über den Server.
- **Nachfragen, Notizen, Verlauf.** Dateien ab einer einstellbaren Größe (voreingestellt 2 GB) holt DockShelf erst, wenn du zustimmst; lehnst du ab, erfährt der Absender das. Eine Notiz, die du mitschickst, wird wie der Dateiname verschlüsselt. Eine Liste der letzten 50 gesendeten und empfangenen Dateien (Name, Person, Zeitpunkt, Notiz, Speicherort) liegt nur auf deinem Mac; du kannst sie unter Einstellungen › Teilen leeren.
- Rechtsgrundlage ist Art. 6 Abs. 1 lit. b DSGVO: Die Verarbeitung ist nötig, damit eine Sendung, die du auslöst oder empfangen willst, ankommt.
- Cloudflare kann die Daten in den USA verarbeiten. Die Übermittlung stützt sich auf den Angemessenheitsbeschluss zum EU-US Data Privacy Framework, unter dem Cloudflare zertifiziert ist, und auf die Standardvertragsklauseln in Cloudflares Auftragsverarbeitungsvertrag.
- Empfangene Dateien legt DockShelf in deinen Downloads-Ordner und markiert sie wie Downloads aus dem Internet, sodass macOS Programme vor dem ersten Öffnen prüft. Das Teilen ist kostenlos und ohne Anspruch auf Verfügbarkeit; ich kann es einschränken oder einstellen.

**3.7 Dienste von macOS.** Unabhängig von DockShelf führt macOS eigene Prüfungen und Downloads durch, zum Beispiel Gatekeeper-Prüfungen beim ersten Öffnen oder das Laden der Apple-Intelligence-Modelle. Dafür gelten die Bedingungen von Apple.

**3.8 Speicherdauer und Löschen.** Daten im Arbeitsspeicher (Zwischenablage-Verlauf, erkannte Texte, Stichwörter) verschwinden beim Beenden. Shelf-Einträge und Einstellungen bleiben, bis du sie entfernst; Spotlight-Einträge, bis du die Spotlight-Option abschaltest. Beim Löschen der App bleiben diese Daten zunächst erhalten. Für eine vollständige Entfernung schalte zuerst die Spotlight-Option ab (falls eingeschaltet), beende DockShelf und lösche:

- `~/Library/Application Support/DockShelf`
- `~/Library/Preferences/com.maxim.DockShelf.plist`
- `~/Library/Caches/com.maxim.DockShelf`
- `~/Library/HTTPStorages/com.maxim.DockShelf`

Hast du das Teilen genutzt, entferne vorher unter Einstellungen › Teilen deine Kopplungen, damit auch der Server sie vergisst, und lösche danach in der Schlüsselbundverwaltung den Eintrag „DockShelf Sharing“. Entferne DockShelf danach in den Systemeinstellungen unter „Bedienungshilfen“ und „Anmeldeobjekte“.

**3.9 Deine Rechte.** Nach der DSGVO hast du das Recht auf:

- Auskunft
- Berichtigung
- Löschung
- Einschränkung der Verarbeitung
- Datenübertragbarkeit
- Widerspruch gegen eine Verarbeitung auf Grundlage berechtigter Interessen

Da bei mir außer E-Mails, die du mir selbst schickst, und den pseudonymen Daten des Teilens (Abschnitt 3.6) keine Daten über dich gespeichert sind, betreffen solche Anfragen in der Regel nur GitHub. Zum Teilen kann ich dir nur Auskunft geben, wenn du mir deine Kennung nennst; sie steht nirgends im Klartext, also schreib mir, dann helfe ich dir, sie zu finden. Du kannst dich außerdem bei einer Datenschutz-Aufsichtsbehörde beschweren, insbesondere in dem Land, in dem du lebst.

**3.10 Änderungen.** Wenn sich DockShelf ändert, passe ich diese Hinweise an. Die jeweils aktuelle Fassung liegt jeder Version bei und ist in der App unter Einstellungen › Datenschutz & Nutzungsbedingungen abrufbar.

---

# DockShelf – Terms of Use and Privacy Notice

*Last updated: 10 December 2026 · applies to DockShelf 1.0.0 and later · This is a translation; if the two versions differ, the German version prevails.*

**In short:** DockShelf is a free hobby project. It runs on your Mac: no account, no ads, no analytics. DockShelf goes online only to ask GitHub for updates (you can turn that off) and, if you turn sharing on, to pass the files you send to other DockShelf users through my server, end-to-end encrypted. You use the app at your own risk; please back up important data.

## 1. Provider and contact

DockShelf is developed and shared privately and free of charge by:

Maxim Ratke\
maxxerzy@gmail.com

DockShelf is not a product of Apple Inc. and is not affiliated with Apple or with the makers of any other Dock or shelf app. macOS, AirDrop and Apple Intelligence are trademarks of Apple Inc.

## 2. Terms of use

**2.1 License.** You may install and use DockShelf free of charge on your own Macs. You may pass it on only unmodified and free of charge. Selling, modifying, or redistributing modified versions is not permitted, except where mandatory law allows it.

**2.2 State of the software.** DockShelf is a pre-release hobby project. It is not notarized by Apple and partly uses non-public macOS interfaces, so it may stop working, fully or partly, after macOS updates. There is no entitlement to fixes, support, updates or continued availability.

**2.3 Your files.** When you tell it to, DockShelf can copy, move, rename, compress or convert files, send them via AirDrop, share services or to paired DockShelf users, and move them to the Trash. You are responsible for what you send. Check these actions, and back up important data regularly, for example with Time Machine.

**2.4 Liability.** DockShelf is a gift. I am therefore liable only for intent and gross negligence, and for defects I fraudulently concealed. This does not limit liability for injury to life, body or health, or under the German Product Liability Act.

**2.5 Updates.** Updates are loaded only from the official release source and are checked against a digital signature before they are installed. The terms included with an update apply once you install it.

**2.6 Open-source components.** DockShelf includes the Sparkle update framework (MIT license) and the FFmpeg program with LAME (LGPL). The full license texts and the note on their sources are in the app under Settings › Privacy & Terms.

**2.7 Final provisions.** German law applies. If you are a consumer, you keep the protection of the mandatory laws of the country where you habitually live. If any provision is invalid, the rest remain valid.

## 3. Privacy notice

**3.1 Controller.** The controller under the GDPR is the person named in section 1, to the extent any data reaches them at all. In normal use, none does — only when you send me an email yourself (section 3.4) or use sharing (section 3.6).

**3.2 The principle: everything stays on your Mac.** DockShelf has no accounts, no analytics or tracking tools, no ads, no crash reports sent to me, and, apart from the optional sharing (section 3.6), no server of its own. The contents of your files, clipboard or screen are never sent to me or anyone else in readable form. The following processing happens only on your Mac:

- **File shelf.** For files you put on the shelf, DockShelf stores the name, path, a macOS bookmark, date, color tag and set membership in `~/Library/Application Support/DockShelf`. With "Store copies instead of references" turned on under Settings › File Shelf (and always for Shortcuts input and iPhone imports), a copy of the file is kept there too. Entries stay until you remove them. Copies that are no longer needed are moved to the Trash at the next launch.
- **Folder shelves (screenshots, downloads, desktop, a folder of your choice).** You choose what the left and the right shelf show, including your screenshot folder, Downloads, the Desktop, or a folder of your choice. For this, DockShelf reads the names, dates, types and sizes of all files at the top level of those folders, and shows the newest ones for screenshots and downloads and everything in them for the Desktop and a chosen folder. DockShelf always reads your screenshot folder and Downloads this way, even when no shelf shows them: for the count of new items on the menu bar icon, for ⌃⌥⌘A (AirDrop the newest screenshot or download), and for Search, which covers every file in them. When you point at an image, a PDF or a text document (text, Markdown, RTF, Word) or search for it, DockShelf reads the text it contains — in images and scanned PDFs it recognizes it with Apple's Vision framework — and derives a short summary and keywords with Apple Intelligence, both on the device. For this the model receives the text, the file name, the image size or page count, for downloads the website the file came from (macOS's "Where from" information) and, where the model understands images, a reduced version of the image or of the PDF's first page. The results are kept in memory only and are gone when you quit, unless you turn on the Spotlight option (next item). You can turn this off under Settings › Shelves with "Recognize text and keywords (on this Mac)".
- **Make screenshots searchable in Spotlight (optional, off by default).** If you turn on "Make screenshots searchable in Spotlight" under Settings › Shelves, DockShelf recognizes, in the background, the text of up to the 500 newest screenshots in your screenshot folder (images only; if that folder is the Desktop, only screenshots and no other files) and hands it, together with the file name, path and modification date, to macOS's Spotlight index. Keywords Apple Intelligence has already derived for an image are added. The index is stored locally on your Mac and managed by macOS; DockShelf uploads nothing in the process. Whether and how Spotlight also uses results or suggestions on your other devices or with Apple services is governed solely by Apple's Spotlight settings and privacy terms, not by DockShelf. So that not everything is read again at every launch, DockShelf keeps a list of the screenshots already handed over (path and modification date, no text) in `~/Library/Application Support/DockShelf/spotlight-screenshots.json`. When you turn the option or text recognition off, DockShelf removes all of its entries from Spotlight and deletes this list. Entries for screenshots that were deleted or moved are removed as they go.
- **Clipboard history (optional, off by default).** If you choose it for one of the shelves, DockShelf keeps up to 30 copied items in memory only and clears them when you quit. It skips content that password managers mark as concealed or transient, and copies from the Passwords and Keychain Access apps. Other apps don't always mark sensitive content, so keep that in mind.
- **Accessibility.** With this permission, DockShelf reads only the Dock's position and size, and whether the frontmost window is in full screen and on which display. It does not read other window content, type, click, or change any setting.
- **Keyboard shortcuts.** The ⌃⌥⌘ shortcuts are registered with the system, so DockShelf learns only about those key combinations, never about other keystrokes. So the shelves can follow a Dock resize live, DockShelf also notices where the left mouse button is pressed and reacts only when that happens on the Dock; the position is not stored. With several displays, DockShelf also watches whether the pointer rests at the Dock edge of another display, to notice when the Dock moves there; this position is not stored either.
- **Settings.** Your settings are stored in `~/Library/Preferences/com.maxim.DockShelf.plist`. They include folder paths you chose, pinned files, and the identifiers of apps you picked under Settings › Privacy or as exceptions to "Hide in full-screen apps" (Settings › Behavior). For Settings › Privacy, DockShelf checks which of those apps are running.
- **Crash and problem reports.** If DockShelf crashes, hangs or quits unexpectedly, it keeps a short technical summary on your Mac (Application Support/DockShelf/diagnostics.json): date, app version, error codes and the program locations involved — no file names, file contents or personal data. Up to 10 entries are kept for at most 30 days. This summary is never sent automatically; it is only included in diagnostics you copy yourself or in a feedback email you choose to send. macOS provides these reports through Apple's MetricKit; DockShelf does not upload them anywhere.
- **Copy Diagnostics.** "Copy Diagnostics" in the menu bar menu puts a short technical report on the clipboard, such as the macOS and DockShelf versions, Mac model, screen resolution, the state of Dock detection, permissions, keyboard shortcuts, what the shelves show (for a chosen folder only its name), the names of apps currently causing a privacy pause, and update settings. It contains no file names and no file contents, and it stays on your Mac until you paste it somewhere yourself.

**3.3 Visibility on screen.** The shelves show file names, thumbnails, recognized text and, if enabled, copied content. Anything on screen can end up in screenshots, recordings and screen shares. While one of the apps you select under Settings › Privacy is running (such as conferencing apps), DockShelf hides the shelves. DockShelf cannot detect screen sharing in a web browser; hide the shelves with ⌃⌥⌘X in that case.

**3.4 Sharing happens only when you do it.** Data leaves your Mac only through actions you start yourself: AirDrop, share services (e.g. Mail or Messages), sending to paired DockShelf users (section 3.6), dragging into other apps, and copying to the clipboard. macOS may sync the clipboard to your other Apple devices via Universal Clipboard. Those services are governed by their providers' terms.

"Send Feedback…" in the menu bar menu opens a prepared email to the address in section 1 in your own mail app. Nothing is sent automatically: you see the email first and decide yourself whether to send it and what it contains. If you send it, I receive your email address and the content of the message. I use them only to read your feedback and reply to you, and delete them once they are no longer needed for that. The legal basis is Art. 6(1)(f) GDPR; the legitimate interest is fixing bugs and answering your message. Sending it is governed by your email provider's terms.

**3.5 Update checks via GitHub.** DockShelf uses the open-source framework Sparkle. Once a day, and whenever you choose "Check for Updates…", DockShelf fetches an update list from `raw.githubusercontent.com`. If there is a new version, it downloads it from `github.com`, verifies its signature and installs it. These services are provided by GitHub, Inc., 88 Colin P. Kelly Jr. St., San Francisco, CA 94107, USA, a Microsoft company.

- Your Mac sends GitHub the technically necessary data: your IP address, the time, standard connection data, and the identifier `DockShelf/<version> Sparkle/<version>`.
- No system profile and no device or user identifiers are sent.
- I receive none of this data; GitHub only shows me total download counts per file.
- The legal basis is Art. 6(1)(f) GDPR. The legitimate interest is providing you with bug fixes and security updates.
- The data is transferred to the USA. GitHub processes it as its own controller and relies on the safeguards described in its privacy statement: <https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement>.
- You can turn off automatic checks and automatic installation at any time under Settings › Updates. DockShelf then connects only when you check for updates yourself.
- When you download DockShelf from GitHub, GitHub's privacy statement applies as well.

**3.6 Sharing with other DockShelf users (optional, off by default).** If you turn on sending and receiving under Settings › Sharing, you can pair once with other DockShelf users using a code and then send them files. For this I run a small server at Cloudflare, Inc., 101 Townsend St., San Francisco, CA 94107, USA, which operates it on my behalf as a processor under Art. 28 GDPR.

- Files are encrypted on your Mac for the recipient before they are uploaded. Neither I nor Cloudflare can read their contents or their names. The name you enter under Settings › Sharing, too, only reaches the people you're paired with, encrypted; if you change it, it's kept on the server for each of them, encrypted, until you unpair.
- The server processes: your IP address and standard connection data with every request; a random identifier (derived from a key DockShelf creates when you first turn sharing on and keeps in your Mac's keychain — no account, no email address); which identifiers you are paired with; for every transfer the sender, recipient, size, time and the encrypted data; and, once the recipient has fetched or declined a transfer, a receipt or a note of the decline for the sender. For pairing codes, the server briefly counts attempts per IP address and identifier to curb abuse. If you open a pairing link, your browser loads a page from this server. While sharing is on and someone is paired, DockShelf keeps a connection to the server open so that transfers arrive right away.
- Each piece of a transfer is deleted as soon as the recipient has fetched it — this can happen while it's still being sent; whatever is left after 7 days at the latest, and a transfer that hasn't moved for 24 hours already then. A receipt or a note of a decline is deleted as soon as the sender has fetched it, after 7 days at the latest. A pairing code is valid for 10 minutes. A pairing is kept until either of you removes it under Settings › Sharing; that ends it for both and deletes transfers between you that haven't been fetched yet. I keep no request logs; Cloudflare processes connection data to run the service and protect it from attacks.
- **Directly on the same network.** If you are both on the same network (the same Wi-Fi, say), DockShelf sends the file straight from Mac to Mac, without the server. For this, while sharing is on and someone is paired, DockShelf announces itself on the local network via Bonjour under an identifier that only the people you're paired with can recognize you by; other devices on the network can see that a DockShelf is running there. macOS asks you once for permission to use the local network. The file is encrypted on this route too, and both sides check that they are paired with each other. You can turn this off under Settings › Sharing; then, without the permission, or if the direct connection doesn't work, the transfer goes through the server.
- **Asking first, notes, history.** Files from a size you can set (2 GB by default) are fetched only once you accept; if you decline, the sender is told. A note you send along is encrypted like the file name. A list of the last 50 files sent and received (name, person, time, note, location) is kept only on your Mac; you can clear it under Settings › Sharing.
- The legal basis is Art. 6(1)(b) GDPR: the processing is needed for a transfer you start, or want to receive, to arrive.
- Cloudflare may process the data in the USA. The transfer relies on the adequacy decision for the EU-U.S. Data Privacy Framework, under which Cloudflare is certified, and on the standard contractual clauses in Cloudflare's data processing agreement.
- DockShelf puts received files into your Downloads folder and marks them like downloads from the internet, so macOS checks apps before they first open. Sharing is free and comes with no promise of availability; I may limit or end it.

**3.7 macOS services.** Independently of DockShelf, macOS runs its own checks and downloads, for example Gatekeeper checks on first launch or downloading Apple Intelligence models. Apple's terms apply to those.

**3.8 Retention and deletion.** In-memory data (clipboard history, recognized text, keywords) is gone when you quit. Shelf entries and settings remain until you remove them, Spotlight entries until you turn the Spotlight option off, and deleting the app leaves this data in place at first. For a complete removal, first turn off the Spotlight option (if it is on), then quit DockShelf and delete:

- `~/Library/Application Support/DockShelf`
- `~/Library/Preferences/com.maxim.DockShelf.plist`
- `~/Library/Caches/com.maxim.DockShelf`
- `~/Library/HTTPStorages/com.maxim.DockShelf`

If you used sharing, first remove your pairings under Settings › Sharing so the server forgets them too, and afterwards delete the “DockShelf Sharing” item in Keychain Access. Then remove DockShelf under Accessibility and Login Items in System Settings.

**3.9 Your rights.** Under the GDPR you have the right to:

- access
- rectification
- erasure
- restriction of processing
- data portability
- object to processing based on legitimate interests

Since I hold no data about you other than emails you send me yourself and the pseudonymous sharing data (section 3.6), such requests will usually concern GitHub. For sharing I can only give you information if you tell me your identifier; it isn't shown anywhere in plain text, so write to me and I'll help you find it. You may also lodge a complaint with a data protection supervisory authority, in particular in the country where you live.

**3.10 Changes.** When DockShelf changes, I will update this notice. The current version ships with every release and is available in the app under Settings › Privacy & Terms.
