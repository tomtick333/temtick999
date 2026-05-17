# Password Game AI Bot 🤖

Eine regel-basierte KI, die das [Password Game](https://neal.fun/password-game/) automatisch spielt.

## Features

- ✅ **Regelanalyse**: Erkennt und parst alle Spielregeln automatisch
- ✅ **Passwort-Generator**: Generiert Passwörter basierend auf den aktuellen Regeln
- ✅ **Automatische Eingabe**: Submittet Passwörter automatisch
- ✅ **Progressive Anpassung**: Passt sich an neue Regeln an
- ✅ **Intelligente Regelverarbeitung**: Handhabt verschiedene Regeltypen

## Unterstützte Regeln

- Mindestlänge
- Großbuchstaben/Kleinbuchstaben
- Zahlen
- Sonderzeichen
- Emojis
- Römische Ziffern (Jahreszahl)
- Wiederholungsbegrenzungen

## Installation

```bash
# Abhängigkeiten installieren
pip install -r requirements.txt

# ChromeDriver wird automatisch heruntergeladen
```

## Verwendung

```bash
python password_game_ai.py
```

Die KI wird:
1. Das Password Game öffnen
2. Alle Regeln analysieren
3. Ein passendes Passwort generieren
4. Es automatisch eingeben
5. Zum nächsten Level übergehen

## Technologie

- **Selenium**: Automation der Webinteraktion
- **Regex**: Regelanalyse
- **Python**: Regellogik und KI

## Beispiel-Output

```
🎮 Password Game gestartet!

🎯 Level 1
==================================================
  ✓ Password must be at least 5 characters

🤖 KI generiert: Aa0!!
📝 Passwort eingegeben: Aa0!!

🎯 Level 2
==================================================
  ✓ Password must contain an uppercase letter
  ✓ Password must contain a lowercase letter
  ✓ Password must contain a number
  ✓ Password must contain a special character

🤖 KI generiert: Aa0!b
📝 Passwort eingegeben: Aa0!b

...

🎉 SPIEL GEWONNEN! 🎉
```

## Zukünftige Verbesserungen

- [ ] Erweiterte Regelverarbeitung für komplexere Regeln
- [ ] Machine Learning zur Optimierung der Passwort-Generierung
- [ ] UI-Verbesserungen und Logging
- [ ] Unterstützung für mehr Regeltypen
- [ ] Performance-Optimierungen

## Lizenz

MIT
