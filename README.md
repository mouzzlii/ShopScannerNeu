# ShopScannerNeu – archivierter Android-Prototyp

**Status: Legacy/Archiv. Keine aktive TRAKUNA-Produktquelle.**

Dieses Repository enthält keinen normalen, unabhängig versionierten Android-Quellbaum. Der sichtbare Hauptstand besteht im Wesentlichen aus einem GitHub-Actions-Workflow, der beim Ausführen ein Android-Projekt und den Kotlin-App-Code per Here-Document neu erzeugt, sowie einem historischen ZIP-Artefakt unter `.github/workflows/`.

Ein daraus erzeugter Debug-Build ist weder ein reproduzierbarer aktueller TRAKUNA-Quellstand noch ein freigegebenes Produktionsrelease.

## Verbindliche TRAKUNA-Quellen

- **Aktive TRAKUNA-2.0-Entwicklung:** [mouzzlii/Pakete-Scanner](https://github.com/mouzzlii/Pakete-Scanner), aktuelle Draft-Kette [PR #36](https://github.com/mouzzlii/Pakete-Scanner/pull/36) → [PR #38](https://github.com/mouzzlii/Pakete-Scanner/pull/38); TEST ONLY, nicht gemergt.
- **Frühere TRAKUNA-1.x-Referenz:** [mouzzlii/Fuck](https://github.com/mouzzlii/Fuck).
- **Kanonische Integrationsarchitektur und Carrier-Verträge:** [mouzzlii/multi-carrier-gateway](https://github.com/mouzzlii/multi-carrier-gateway).

Neue Paketshop-, Scanner-, Carrier-, Einstellungs- und Druckfunktionen gehören ausschließlich in die TRAKUNA-App. Carrier-Registry und Adapterverträge werden ausschließlich im Gateway gepflegt.

## Archivregeln

- Hier keine neuen Produktfunktionen, APK-Releases oder parallelen Scanner-Implementierungen beginnen.
- Der enthaltene Build-Workflow und das ZIP-Artefakt sind historische Referenzen, keine aktuelle Releasequelle.
- Code oder Konfigurationen aus diesem Repository nur nach Quellcode-, Sicherheits-, Lizenz- und Testvergleich in TRAKUNA übernehmen.
- Das Repository und seine Historie bleiben erhalten; keine stillschweigende Löschung oder Überschreibung.
- Ein erfolgreicher historischer Debug-Build belegt weder reale Gerätefunktion noch eine Carrier-Integration.

## Rights and confidentiality

See [PROPRIETARY-NOTICE.md](PROPRIETARY-NOTICE.md) for the bilingual rights notice, third-party materials disclaimer, and rules for confidential information. Do not place unpublished invention details, customer data, passwords, API keys, or private signing keys in this repository.
