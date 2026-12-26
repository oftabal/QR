# OFTABAL / QR

## ForVision optika
- `index.html` je jediná udržovaná hlavní optická QR aplikace.
- `QR OPTIKA.html` zachovává původní adresu přesměrováním na hlavní aplikaci.

## Starší varianty ambulance
- `platby.html` — rozcestník.
- `qr.html`, `qr_oftabal.html` — QR platby ambulance.
- `hotovost.html` — hotovostní pokladna.
- `index1.html`, `index_turso_gui_final.html` — sjednocená ambulantní pokladna, různé formáty tisku.
- `OFTABAL.html` — starší provedení se samostatnou databází.

Tyto soubory zatím zůstávají na původních adresách. Před vyřazením ověřit používané odkazy, historická data a neodeslané lokální změny. Ambulanci a optiku nemíchat.

## Kontrola před nasazením
- Ověřit příjemce a částku QR na testovacím prostředí.
- Ověřit zálohu, doplatek, opakované použití VS, historii a měsíční součty.
- Ověřit offline frontu a opakování synchronizace.
- Ověřit PDF, CSV, ZIP a původní odkaz na optiku.
- Generování VS podle lokálního a synchronizovaného stavu není centrální rezervace; při paralelní práci je potřeba kontrola zakázek.
