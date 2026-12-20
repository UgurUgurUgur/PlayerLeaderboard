XP ARENA - APK BOUWEN (gratis, ongeveer 10 minuten)

NIEUW IN DEZE VERSIE
- Knop -10 XP bij elke speler
- Naam van een speler wijzigen (potloodje naast de naam)
- Vaste handtekeningsleutel (debug.keystore): latere versies kun je gewoon over de vorige heen installeren, zonder je spelers en XP kwijt te raken.

EERSTE KEER: eerst de oude app verwijderen
De nieuwe app heeft een andere handtekening dan de oude. Verwijder daarom EENMALIG de oude XP Arena van je gsm.
Daarmee verdwijnen de huidige spelers en XP. Exporteer het leaderboard eerst als foto en noteer de standen.

BOUWEN
1. Maak een gratis account op github.com (of log in).
2. Klik rechtsboven op "+" > "New repository". Geef het de naam xp-arena en klik "Create repository".
   (Heb je de repository al? Gebruik die en vervang de bestanden.)
3. Klik op "uploading an existing file" en sleep ALLE bestanden en mappen uit deze zip erin
   (www, .github, package.json, capacitor.config.json, debug.keystore). Let op: de map .github moet mee,
   daar zit het bouwscript in. Klik op "Commit changes".
4. Ga naar het tabblad "Actions". Het bouwen start vanzelf (duurt 5 tot 8 minuten).
   Start het niet? Kies "Build APK" > "Run workflow".
5. Klik als het groen is op de run en download onderaan "XP-Arena-APK". Pak de zip uit.
6. Zet app-debug.apk op je Android-telefoon en open hem. Sta "installeren uit onbekende bronnen" toe als de telefoon dat vraagt.

Een wijziging in de app? Vervang www/index.html in je repository, dan bouwt GitHub automatisch een nieuwe APK.
