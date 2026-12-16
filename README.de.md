# H3VR2: Hands of a Pro

[English](README.md) | [Русский](README.ru.md) | [Polski](README.pl.md) | **Deutsch** | [Español](README.es.md)

Taktische Handanimationen für **Hot Dogs, Horseshoes & Hand Grenades 2** (die Quest-Version, auf dem PC über **Venture** gespielt).
Deine virtuellen Hände halten jede Waffe wie ein Profi: Die Finger schließen sich um das Modell genau dieser Waffe, der Daumen
liegt vorne am Rahmen oder auf der Sicherung, die Stützhand umschließt die Schusshand, und Nachladen und Bedienung bekommen eigene Bewegungen.

![Hands of a Pro](docs/images/00_cover.jpg)

**Aktuelle Version: 0.5.2** (Pre-Release). Downloads: [Releases](https://github.com/ImmortalSouull/h3vr2-hands-of-a-pro/releases) · Nexus Mods (Link folgt unten, sobald die Spielseite freigegeben ist).

> Diese Mod wurde mit KI (Claude) unter Anleitung des Autors erstellt und vom Autor getestet. Sie steht in keiner Verbindung
> zu den Entwicklern des Spiels. Hier werden keine Spieldateien gespeichert oder verbreitet.

## Was die Mod macht

**Profi-Griffe für jede Waffe**
- Neue Fingerposen für jede Schusswaffe im Spiel, angelegt an das Modell genau dieser Waffe (keine schwebenden oder versinkenden Finger).
- Abzugsdisziplin: Ist der Finger nicht am Abzug, liegt der Zeigefinger am Rahmen; berühre den Abzug, und er ist sofort dort.
- Daumen nach vorne am Rahmen (bei der 1911: auf der Sicherung; bei Gewehren: am Feuerwahlhebel).
- Pistole beidhändig: Die Stützhand umschließt die Schusshand, Daumen nach vorne; Revolver: Daumen tief gekreuzt.
- C-clamp am Handschutz mit Schienen (M4, SCAR...): Daumen oben drüber, Handfläche an der Seite.
- Freier Griff: Handschutz, Pumpe, Schlitten und Spannhebel lassen sich von jeder Seite greifen; die Finger folgen dem Teil.
- Beim Rückstoß packt die Hand fester zu, je nach Kaliber.

**Nachladen und Bedienung**
- Schlitten, Pumpe, Verschluss und Spannhebel werden in der Bewegung fest gepackt; der Mosin-Verschluss wird mit der ganzen Hand gerissen.
- Akzente auf die eigenen Aktionen des Spiels: Magazinauswurf, Schlittenfang, Hahn, Press-Check.
- Leeres Magazin / Schlitten hinten gefangen: ein kurzes Zucken, dann wandert der Daumen zum Magazinauswurf.
- Magazine, Patronen, Speedloader und Ladestreifen werden wie von Profis gehalten (Zeigefinger am Pistolenmagazin entlang).

**Messer und Tricks**
- Messer: Daumen auf dem Messerrücken, Rückhandgriff; das Karambit dreht sich am Finger wie ein Revolver (A+B / X+Y halten und das Handgelenk drehen).
- Zeigen und Werfen: Mit der freien Hand zeigen, mit der anderen das Messer werfen, und es fliegt dorthin, wo du hingezeigt hast
  (das hilft nur einem Wurf, der schon in diese Richtung geht, höchstens 25°, mit deiner eigenen Wurfgeschwindigkeit).
- Münze über die Fingerknöchel rollen, Keycards zwischen zwei Fingern, Werkzeuge im Arbeitsgriff.

**Lebendige Hände**
- Die Hände formen sich schon vor dem Greifen, lassen beim Werfen scharf los und sanft, wenn du etwas ablegst.
- Eine ruhige „bereite“ Hand im Leerlauf, seltene dezente Fingerbewegungen, Handzeichen wie bei Spezialeinheiten aus deinen echten Fingerpositionen am Controller.
- Reaktionen nur in den Fingern: ein Zucken bei Treffern, ein Zittern bei wenig Gesundheit; in Zeitlupe werden die Animationen langsamer.
- Leichte haptische Ticks bei Akzenten (abschaltbar).

**Einstellungen im Mod Manager**
Alles lässt sich auf der Seite der Mod im **H3VR2 Mod Manager** mit Schiebereglern abschalten und anpassen, oder in `prohands.cfg`
(das Spiel liest die Datei jede Sekunde neu, Änderungen wirken direkt während des Spielens).

![](docs/images/manager_prohands_settings_de.jpg)

| | |
|---|---|
| ![](docs/images/g1_glock_grab.gif) | ![](docs/images/g3_mosin_bolt.gif) |
| ![](docs/images/g4_shotgun_pump.gif) | ![](docs/images/g5_m4.gif) |

Vanilla neben Hands of a Pro (PC-Renderings mit derselben Engine):

![Glock](docs/images/01_glock_two_hands.jpg)
![M4](docs/images/04_m4_trigger.jpg)

## Voraussetzungen

- Eine eigene, gekaufte Kopie von H3VR2, Spielversion **20261210B**, installiert in **Venture 0.3.0 (Alpha)** auf einem Windows-PC.
- **Nur PC / Venture.** Läuft nicht auf einer eigenständigen Quest.
- Funktioniert zusammen mit unseren anderen H3VR2-Mods (Cursed, H3MP2).

## Installation

**Option 1 — Mod Manager mit Hands of a Pro (am einfachsten).** Lade `H3VR2-Mod-Manager-prohands-1.1.7.zip` herunter, entpacke es, starte die `Setup.exe` darin und drücke
**Install** (Installieren): Es spielt den Mod-Loader und Hands of a Pro in dein Spiel ein (deine originale Spieldatei bleibt erhalten). Starte H3VR2 in Venture.

**Option 2 — nur die Mod.** Lade `prohands.qmod` herunter. Installiere den [H3VR2 Mod Manager](https://github.com/ImmortalSouull/h3vr2-mod-manager)
(den Installer ohne Mods) und öffne damit `prohands.qmod` (Doppelklick oder **Add mod**).

Prüfen: Im Venture-Log (`%LOCALAPPDATA%\Venture\logs\runtime-com.rustltd.h3vr2.log`) stehen Zeilen mit `[ProHands]`.

## Bekannte Einschränkungen

- An die Spielversion 20261210B gebunden: Nach einem Spielupdate wird ein neuer Build gebraucht (der Mod Manager sagt es dir).
- 0.5.1 behebt Finger, die bei den Griffen der Stützhand durch die Waffe ragen, 0.5.2 Fingerspitzen, die im Hauptgriff versinken; Messer- und Münztricks wurden weniger getestet als Waffen.
- Die eigenen Aktionsposen des Spiels (Magazinauswurf, Schlittenfang...) bleiben die des Spiels; die Mod ergänzt sie nur.

## Bugs melden

Kommentare / Bugs-Tab auf Nexus Mods oder Discord **immortal_souul**. Bitte das Venture-Log anhängen und angeben, welche Waffe und welcher Griff.

## Wie diese Mod entstanden ist (wie KI genutzt wurde)

Der Code der Mod wurde vom KI-Assistenten **Claude** (Anthropic) unter meiner Anleitung geschrieben. Ich habe den Stil festgelegt
(Griffe auf „John-Wick-Niveau“, eine neue Pose für jede Waffe, C-clamp, keine automatischen Aktionen), alle Designentscheidungen getroffen
und im Headset getestet, mit Aufnahmen nach jeder Session. Die KI hat die C++-Mod und die Offline-Tools geschrieben,
die die eigenen Modelle und Handposen des Spiels auslesen, um die Finger an jede Waffe anzupassen, und hat behoben, was ich beim Testen gefunden habe.
Es sind keine KI-generierten Grafiken, Modelle, Texturen oder Audiodateien enthalten; die Screenshots stammen aus meinem eigenen Gameplay und aus PC-Renderings
der Spielmodelle.

## Lizenz

© 2026 ImmortalSouull. Alle Rechte vorbehalten — diese Mod ist **nicht Open Source**. Sie wird nur hier auf GitHub und auf
ihrer Nexus-Mods-Seite veröffentlicht. Du darfst sie spielen, in Videos und Streams zeigen (mit Name der Mod, ihrem Autor ImmortalSouull und der
Seite, von der du sie heruntergeladen hast, samt Link) und zu Nexus Collections hinzufügen. Re-Uploads, veränderte Versionen, Übersetzungen
und die Wiederverwendung des Codes brauchen meine Erlaubnis — Discord: **immortal_souul**. Vollständige Bedingungen: [LICENSE](LICENSE);
Komponenten von Drittanbietern: [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
