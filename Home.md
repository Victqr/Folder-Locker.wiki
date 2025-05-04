# 🔐 Folder Locker (WIP) – Wiki Home

Welkom bij de officiële wiki van **Folder Locker**, een lokale Python-applicatie waarmee je folders op een veilige manier kunt vergrendelen met een wachtwoord, zonder internet of servers. Volledig lokaal, stijlvol en functioneel. Ontwikkeld met 💙 door [[@Victqr](https://github.com/Victqr)](https://github.com/Victqr).

---

## 📂 Inhoud

* [[🔐 Overzicht](https://chatgpt.com/c/6817dc7d-a2f0-8009-ba55-318596e5f887#-overzicht)](#-overzicht)
* [[🚀 Installatie](https://chatgpt.com/c/6817dc7d-a2f0-8009-ba55-318596e5f887#-installatie)](#-installatie)
* [[🧠 Gebruik](https://chatgpt.com/c/6817dc7d-a2f0-8009-ba55-318596e5f887#-gebruik)](#-gebruik)
* [[📁 Wat wordt gelockt?](https://chatgpt.com/c/6817dc7d-a2f0-8009-ba55-318596e5f887#-wat-wordt-gelockt)](#-wat-wordt-gelockt)
* [[❓ Veelgestelde vragen (FAQ)](https://chatgpt.com/c/6817dc7d-a2f0-8009-ba55-318596e5f887#-veelgestelde-vragen-faq)](#-veelgestelde-vragen-faq)
* [[🛣 Roadmap](https://chatgpt.com/c/6817dc7d-a2f0-8009-ba55-318596e5f887#-roadmap)](#-roadmap)
* [[👨‍💼 Developer Info](https://chatgpt.com/c/6817dc7d-a2f0-8009-ba55-318596e5f887#-developer-info)](#-developer-info)

---

## 🔐 Overzicht

**Folder Locker** is een app waarmee gebruikers folders kunnen **encrypten (locken)** en **de-encrypten (unlocken)** met een wachtwoord. Elke gebruiker maakt zijn eigen account aan met optionele profielfoto en kiest een kleurenthema.

Bestanden worden beveiligd met **AES-encryptie via Fernet** en volledig lokaal verwerkt. Geen data wordt online verzonden.

Kenmerken:

* Lokaal gebruik vanaf SSD/USB
* Wachtwoordbeveiligde toegang
* Automatisch locken bij afsluiten
* Schone en moderne gebruikersinterface

---

## 🚀 Installatie

1. Installeer Python 3.10 of hoger.
2. Installeer vereiste packages:

   ```bash
   pip install customtkinter cryptography pillow
   ```
3. Start de app:

   ```bash
   python app.py
   ```

💡 **Tip**: Plaats de volledige app op een externe SSD of USB-stick en gebruik het op elke computer zonder installatie.

---

## 🧠 Gebruik

1. Start de app (`python app.py`).
2. Registreer een nieuw account (optioneel met profielfoto en thema).
3. Log in met je gebruikersnaam en wachtwoord.
4. Klik op **"Folder toevoegen"** om folders toe te voegen die je wilt beveiligen.
5. Klik op **"Lock All"** om de bestanden in die folders te versleutelen.
6. Gebruik **"Unlock Selected"** of **"Unlock All"** om bestanden te ontsleutelen.
7. Ga naar het **Profiel** om thema's of wachtwoord aan te passen.

De UI is intuïtief en bevat visuele feedback zoals succesberichten, knop-animaties en foutmeldingen.

---

## 📁 Wat wordt gelockt?

Wanneer je op **"Lock All"** klikt:

* Alle **losse bestanden** in de toegevoegde folders worden versleuteld.
* De bestanden worden overschreven met `.locked` versies.
* De originele bestanden worden daarna verwijderd.

Bij **"Unlock"**:

* De `.locked` bestanden worden ontsleuteld en opgeslagen met hun originele naam.
* De versleutelde versie wordt daarna verwijderd.

⚠️ Bestanden worden fysiek verwijderd. Maak **altijd een back-up** van belangrijke gegevens.

---

## ❓ Veelgestelde vragen (FAQ)

### 🔐 Wat gebeurt er als ik mijn wachtwoord vergeet?

Momenteel is er **geen manier om je bestanden te herstellen** zonder het correcte wachtwoord.
Maak dus altijd een veilige back-up of noteer je wachtwoord.

---

### 👤 Kan ik dezelfde folder gebruiken met meerdere gebruikers?

Nee. Elke gebruiker heeft een eigen encryptiesleutel, gebaseerd op zijn of haar wachtwoord.

---

### 💥 Wat als de stroom uitvalt tijdens het locken?

Dan kunnen bestanden onvolledig zijn of corrupt raken. Gebruik deze app voorlopig **enkel voor testdoeleinden** of **niet-kritieke bestanden**.

---

## 🛣 Roadmap

Hieronder een overzicht van geplande functies en verbeteringen:

* [x] Folder lock & unlock
* [x] Gebruikerssysteem met profielfoto
* [x] Thema ondersteuning (dark, light, system)
* [x] Auto-lock folders bij afsluiten
* [ ] Beter foutbeheer bij decryptie
* [ ] Auto-lock na inactiviteit
* [ ] Confirmatie bij verwijderen of unlocken
* [ ] Multi-user toegangscontrole
* [ ] Tray-icon ondersteuning (cross-platform)
* [ ] Portable `.exe` versie voor Windows
* [ ] Wachtwoord hersteltool (optioneel)

---

## 👨‍💼 Developer Info

**Auteur:** [[@Victqr](https://github.com/Victqr)](https://github.com/Victqr)
**Programmeertaal:** Python 3.10+
**Belangrijkste libraries:**

* [[CustomTkinter](https://github.com/TomSchimansky/CustomTkinter)](https://github.com/TomSchimansky/CustomTkinter) – moderne UI
* [[cryptography](https://cryptography.io/en/latest/)](https://cryptography.io/en/latest/) – veilige AES-encryptie via Fernet
* Pillow – beeldverwerking voor profielfoto’s

**Encryptie:**
Fernet (AES 128-bit, URL-safe, authenticated symmetric encryption)
Elke gebruiker krijgt een unieke sleutel gebaseerd op zijn wachtwoord (SHA-256 ➔ Base64 key).

---

Dank je om deze tool te gebruiken. Vergeet zeker niet ⭐ te geven op de repo als je het handig vindt!

> *Beveilig je folders alsof je game-saves of geheime recepten erin zitten 😉*