# note-cli Architecture Documentation

The note-cli utility is a specialized structural database architecture designed to avoid traditional relational metadata lookups.

### Key Architectural Mechanisms:
- **Content-Addressable Storage:** Notes do not use arbitrary increments or titles. The filename is determined explicitly by calculating the cryptographic SHA-256 string hash of the note's text content.
- **Storage Boundary:** All structural records are saved under the local directory boundary `.notes/db/` without custom extensions to preserve raw parsing speeds.
- **Idempotency:** Re-adding duplicate note strings evaluates to the identical SHA hash file location, natively preventing storage clutter.
================================================================================================================================================

# Architekturdokumentation für note-cli

Das Dienstprogramm `note-cli` basiert auf einer speziellen strukturellen Datenbankarchitektur, die darauf ausgelegt ist, herkömmliche relationale Metadatenabfragen zu vermeiden.

### Zentrale Architekturmechanismen:
- **Inhaltsadressierbare Speicherung:** Notizen werden nicht über willkürliche fortlaufende Nummern oder Titel identifiziert. Der Dateiname wird stattdessen explizit durch die Berechnung eines kryptografischen SHA-256-Hashwerts des Textinhalts der Notiz bestimmt.
- **Speicherstruktur:** Sämtliche strukturellen Datensätze werden innerhalb des lokalen Verzeichnisses `.notes/db/` gespeichert – ohne zusätzliche Dateiendungen, um eine maximale Verarbeitungsgeschwindigkeit bei der Datenanalyse zu gewährleisten.
- **Idempotenz:** Das erneute Hinzufügen identischer Notiztexte führt stets zum selben SHA-Hash-Dateipfad; dies verhindert von Grund auf eine unnötige Ansammlung von Daten.
