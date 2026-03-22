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
Beansprucht das Plot, auf dem du gerade stehst.

---

### `/plot auto`
Beansprucht automatisch das nächstgelegene freie Plot.

---

### `/plot home`
Teleportiert dich zu deinem Plot bzw. deinen Plots.

---

### `/plot middle`
Teleportiert dich in die Mitte eines Plots.

---

### `/plot info`
Zeigt Informationen über das aktuelle Plot an.

---

### `/plot help`
Öffnet das Hilfe-Menü für Plot-Commands.

---

### `/plot confirm`
Bestätigt eine Aktion.

Dieser Befehl wird genutzt, wenn bestimmte Vorgänge erst nach einer Bestätigung ausgeführt werden.

---

## 🏗️ Plot verwalten

### `/plot clear`
Leert das Plot, auf dem du stehst.

Dabei wird das Grundstück zurückgesetzt, ohne es direkt zu löschen.

---

### `/plot delete`
Löscht das Plot, auf dem du stehst.

---

### `/plot merge`
Verbindet dein aktuelles Plot mit einem angrenzenden Plot.

Damit kannst du größere zusammenhängende Bauflächen erstellen.

---

## 👥 Spielerrechte

Mit den Plot-Rechten kannst du festlegen, welche Spieler dein Plot betreten oder darauf bauen dürfen.

---

### `/plot add <Spieler>`
Erlaubt einem Spieler, auf deinem Plot zu bauen, solange du online bist.

---

### `/plot trust <Spieler>`
Erlaubt einem Spieler, auch dann auf deinem Plot zu bauen, wenn du offline bist.

---

### `/plot remove <Spieler>`
Entfernt einen Spieler wieder von deinem Plot.

---

### `/plot untrust <Spieler>`
Entzieht einem Spieler die zuvor vergebenen Trust-Rechte.

Der Spieler kann dann nicht mehr dauerhaft auf deinem Plot bauen, wenn du offline bist.

---

### `/plot deny <Spieler>`
Sperrt einen Spieler für dein Plot.

Der Spieler kann dein Plot dann nicht mehr betreten.

---

### `/plot undeny <Spieler>`
Hebt eine zuvor gesetzte Sperre wieder auf.

Der Spieler darf dein Plot danach wieder betreten, sofern keine anderen Einschränkungen bestehen.

---

### `/plot unban <Spieler>`
Hebt einen Ausschluss von deinem Plot wieder auf.

---

### `/plot pardon <Spieler>`
Entfernt bestehende Einschränkungen oder Ausschlüsse für einen Spieler wieder.

---

### `/plot kick <Spieler>`
Wirft einen Spieler sofort von deinem Plot.

Das ändert keine Rechte dauerhaft, sondern entfernt den Spieler nur aktuell vom Grundstück.

---

## 📋 Unterschied kurz erklärt

- **add** → bauen erlaubt, solange du online bist  
- **trust** → bauen erlaubt, auch wenn du offline bist  
- **deny** → Spieler darf das Plot nicht mehr betreten  
- **kick** → Spieler wird nur aktuell vom Plot geworfen  
- **remove / untrust / undeny / unban / pardon** → gesetzte Rechte oder Einschränkungen werden wieder aufgehoben  

---

## 💎 Plot-Limits je Rang

Je nach Rang kannst du mehr Plots besitzen.

### VIP+
- insgesamt **9 Plots**

### MVIP
- insgesamt **16 Plots**

### MVIP+
- insgesamt **25 Plots**

---

## 📐 Größere Bauflächen

Wenn du mehrere Plots besitzt, kannst du diese mit `/plot merge` zu größeren Bauflächen verbinden.

Das ist besonders praktisch für:
- große Bauprojekte
- Farmen
- verbundene Grundstücke
- größere Layouts ohne Trennungen

---

## 🧠 Typischer Ablauf

1. Plot mit `/plot claim` oder `/plot auto` beanspruchen  
2. mit `/plot home` jederzeit zurück teleportieren  
3. andere Spieler mit `/plot add` oder `/plot trust` hinzufügen  
4. bei Bedarf mehrere Plots mit `/plot merge` verbinden  
5. mit `/plot clear` oder `/plot delete` das Plot zurücksetzen oder entfernen  

---

## ⚠️ Hinweise

- Einige Aktionen müssen mit `/plot confirm` bestätigt werden
- Je nach Rang kannst du mehr Plots besitzen
- Das Hilfe-Menü zeigt weitere Unterbefehle und Kurzformen an

---

© Zavion.de