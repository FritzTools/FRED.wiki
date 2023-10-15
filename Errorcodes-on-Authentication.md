| Code | Beschreibung |
|--|--|
| `0x001` | Der Login-Request hat leere Daten zurückgegeben |
| `0x002` | Das Resultat hat ein Problem mit der XML-Ausgabe (Malformed!) |
| `0x004` | Die Node `SessionInfo` fehlt bei der Ausgabe |
| `0x005` | Die Node `BlockTime` fehlt bei der Node `SessionInfo` |
| `0x006` | Die Node `Challenge` fehlt bei der Node `SessionInfo` |
| `0x007` | Die Node `SID` fehlt bei der Node `SessionInfo` |
| `0x008` | `BlockTime` ist größer als `0` (Passwort mehrfach falsch eingegeben, Bruteforce-Cooldown) |