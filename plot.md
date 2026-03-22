# 🏡 Plot-System

Das Plot-System ist die Grundlage des Citybuild-Servers.  
Mit einem Plot erhältst du dein eigenes Grundstück, auf dem du bauen, verwalten und mit anderen Spielern zusammenarbeiten kannst.

Plots können beansprucht, geleert, gelöscht, verbunden und mit Rechten für andere Spieler verwaltet werden.

---

## 📌 Grundlagen

Ein Plot ist dein persönliches Grundstück.

Dort kannst du:
- bauen
- dein Grundstück verwalten
- andere Spieler hinzufügen
- Rechte vergeben oder entfernen
- mehrere Plots verbinden

Je nach Rang kannst du mehr Plots besitzen.

---

## 🧭 Wichtige Plot-Commands

### `/plot claim`
Beansprucht das aktuelle Plot, auf dem du gerade stehst.

---

### `/plot auto`
Beansprucht das nächstgelegene freie Plot automatisch.

---

### `/plot home`
Teleportiert dich zu deinem Plot bzw. deinen Plots.

---

### `/plot middle`
Teleportiert dich in die Mitte eines Plots.

---

### `/plot info`
Zeigt Informationen über das Plot an.

---

### `/plot help`
Öffnet das Hilfe-Menü für Plot-Commands.

---

### `/plot confirm`
Bestätigt eine Aktion.

Dieser Befehl wird genutzt, wenn ein Schritt vor dem Ausführen noch bestätigt werden muss.

---

## 🏗️ Plot verwalten

### `/plot clear`
Leert das Plot, auf dem du stehst.

Dabei wird das Plot zurückgesetzt, ohne es direkt zu löschen.

---

### `/plot delete`
Löscht das Plot, auf dem du stehst.

---

### `/plot merge`
Verbindet das Plot, auf dem du stehst, mit einem anderen Plot.

Damit kannst du größere zusammenhängende Bauflächen erstellen.

---

## 👥 Spielerrechte

Das Plot-System unterscheidet verschiedene Arten von Zugriff.

### `/plot add <Spieler>`
Erlaubt einem Spieler, auf deinem Plot zu bauen, **während du online bist**.

---

### `/plot trust <Spieler>`
Erlaubt einem Spieler, auf deinem Plot zu bauen und WorldEdit zu benutzen, **auch wenn du offline bist**.

---

### `/plot remove <Spieler>`
Entfernt einen Spieler vom Plot.

Laut Hilfe-Menü gehören dazu auch Varianten wie:
- `untrust`
- `undeny`
- `unban`
- `pardon`

---

### `/plot kick <Spieler>`
Wirft einen Spieler von deinem Plot.

---

## 📋 Unterschied zwischen den Rechten

### Add
- Spieler darf bauen
- gilt, während der Plot-Besitzer online ist

### Trust
- Spieler darf bauen
- funktioniert auch, wenn der Plot-Besitzer offline ist
- laut Hilfe auch mit WorldEdit-Nutzung verbunden

### Remove
- entfernt gesetzte Rechte wieder

### Kick
- entfernt einen Spieler nur aktuell vom Plot
- keine dauerhafte Rechteänderung

---

## 💎 Plot-Limits je Rang

Je nach Rang kannst du mehr Plots besitzen.

### Standard
- Standard-Limit ohne Rang

### VIP+
- insgesamt **9 Plots**

### MVIP
- insgesamt **16 Plots**

### MVIP+
- insgesamt **25 Plots**

---

## 📐 Größere Bauflächen

Mit mehreren verfügbaren Plots kannst du durch `/plot merge` größere zusammenhängende Bauflächen erstellen.

Das ist besonders nützlich für:
- große Bauprojekte
- Farmen
- verbundene Grundstücke
- größere Layouts ohne Trennungen

---

## 🧠 Typischer Ablauf

So läuft die Plot-Nutzung normalerweise ab:

1. freies Plot mit `/plot claim` oder `/plot auto` beanspruchen
2. mit `/plot home` jederzeit zurück teleportieren
3. andere Spieler mit `/plot add` oder `/plot trust` hinzufügen
4. bei Bedarf mit `/plot merge` mehrere Plots verbinden
5. mit `/plot clear` oder `/plot delete` das Plot zurücksetzen oder löschen

---

## ⚠️ Hinweise

- Einige Aktionen müssen mit `/plot confirm` bestätigt werden
- Das Hilfe-Menü zeigt mehrere Unterbefehle und Kurzformen an
- Je nach Rang kannst du mehr Plots besitzen

---

© Zavion.de