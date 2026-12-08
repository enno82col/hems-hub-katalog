# HEMS Hub – Szenerie-Katalog

Diese Datei `catalog.json` lädt der HEMS Hangar (Teil von HEMS Hub) beim Start, um zu zeigen,
welche Luftrettungs-Szenerien es gibt und ob Updates vorliegen.

Pflege:
- Nach jeder Änderung das Feld `"stand"` auf das heutige Datum setzen (Format `JJJJ-MM-TT`).
  Nur ein **neueres** Datum wird von den Programmen übernommen.
- Alle Links (`"u"`) müssen mit `https://` beginnen, sonst wird der ganze Katalog verworfen.
- Mindestens 50 Stationen und 50 Szenerien, sonst gilt die Datei als abgeschnitten.

Entwickelt von Kröhner Software – für die Retter von morgen.
