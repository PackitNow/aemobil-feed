# aemobil-feed 📡

Öffentlicher Störungs-Feed für die **Ämobil**-App.

## Feed-URL (direkt aus der App genutzt)

```
https://raw.githubusercontent.com/PackitNow/aemobil-feed/main/feed.json
```

## Feed bearbeiten

1.  hier direkt auf GitHub bearbeiten (Stift-Icon)
2.  aktualisieren
3. Neue Störung ins -Array einfügen
4. Commit → App lädt beim nächsten Start die neue Version

## Schema

```json
{
  "schemaVersion": 1,
  "updatedAt": "ISO 8601",
  "disruptions": [
    {
      "id":            "eindeutige-id",
      "title":         "Kurztitel",
      "description":   "Ausführlich",
      "severity":      "info | warning | critical",
      "affectedLines": ["S1", "RE10"],
      "validFrom":     "ISO 8601 oder null",
      "validUntil":    "ISO 8601 oder null",
      "link":          "URL oder null"
    }
  ]
}
```

> Das Haupt-App-Repo (aemobil) bleibt privat.  
> Dieses Repo ist bewusst öffentlich — es enthält nur Störungsmeldungen, keine Quelltexte.
