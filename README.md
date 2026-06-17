
<div align="center">

# 🟩 TV-total Hacker-Taschenrechner

### Der gefährlichste Taschenrechner des öffentlich-rechtlichen Rundfunks.

*Ein HTML-Formular, das im Fernsehen zum Cyberangriff erklärt wurde. Wir haben es analysiert. Es kann 7 + 8.*

<br>

![Bedrohungsstufe](https://img.shields.io/badge/Bedrohungsstufe-ausgeschlafen-2ea043?style=for-the-badge)
![CVSS](https://img.shields.io/badge/CVSS-0.0_(KEINER)-2ea043?style=for-the-badge)
![Access](https://img.shields.io/badge/ACCESS-GRANTED-2ea043?style=for-the-badge)

![Built with](https://img.shields.io/badge/Built_with-HTML_%2B_Mathematik-FFFF00)
![Dependencies](https://img.shields.io/badge/Dependencies-0-blue)
![Hacker entfernt](https://img.shields.io/badge/Hacker_bei_Erstellung_verletzt-0-blueviolet)
![License](https://img.shields.io/badge/License-MIT-black)

<br>

### 🔗 **[Live ansehen → tagesschau-hacker-taschenrechner.mia.bio](https://tagesschau-hacker-taschenrechner.mia.bio)**

</div>

---

```
 ╔══════════════════════════════════════════════╗
 ║   ⚠  ACCESS DENIED                           ║
 ║                                              ║
 ║   Erkannte Schadfunktion:  Addition          ║
 ║   Tatwaffe:                Quadratwurzel     ║
 ║   Betroffene Daten:        eine (1) Zahl     ║
 ║   Empfohlene Maßnahme:     tief durchatmen   ║
 ╚══════════════════════════════════════════════╝
```

## 🎬 Worum geht's?

In einem TV-Beitrag wurde grün leuchtender Quellcode mit dem roten Stempel **„ACCESS DENIED"** gezeigt — als Symbolbild für einen Hackerangriff. Der gezeigte „Schadcode" ist in Wahrheit ein **Taschenrechner als HTML-Formular**, Baujahr ungefähr 2003, Stilrichtung SelfHTML.

Der Code öffnet kein Backdoor, verschlüsselt keine Festplatte und kontaktiert keinen Server. Er rechnet. Dieses Repo dokumentiert den Fall — als lauffähige Satire-Seite, inklusive des Original-„Schadcodes" zum Selbstausprobieren.

▶️ **Tatort-Video:** [Der Beitrag ab Minute 4:51](https://www.youtube.com/watch?v=Pz6t1yo_-zM&t=291s)

---

## ✨ Features

| | Feature | Beschreibung |
|---|---|---|
| 🧮 | **Voll funktionsfähiger „Cyberangriff"** | Der Original-Taschenrechner aus dem Beitrag — 1:1-Markup, addiert, subtrahiert, zieht Wurzeln. Tatsächlich. |
| 🔬 | **Forensischer Lagebericht** | Satirische Schwachstellen-Analyse im CVSS-Stil. Score: 0.0. |
| 🟥 | **„ACCESS DENIED" → „HARMLOS"** | Der durchgestrichene Stempel als Signature-Element. |
| 🖼️ | **Beweismittel-Galerie** | Die Original-Screenshots aus dem Beitrag, kommentiert. |
| 📺 | **DSGVO-freundliches Video** | YouTube wird *erst nach Klick* geladen (`youtube-nocookie`) — vorher fließen keine Daten zu Google. |
| 📖 | **Übersetzungshilfe für Bildredaktionen** | `sqrt` = Wurzel, nicht „Squad Root". `exp` = Hochzahl, nicht „Exploit". |
| 📐 | **Zeile-für-Zeile-Annotationen** | Inklusive der einzigen echten Schwachstelle: dem Tippfehler `colSpan="P4"`. |
| ⚡ | **Null Dependencies** | Reines HTML/CSS/Vanilla-JS. Kein Build, kein npm, kein Risiko. |
| 📱 | **Responsive & barrierearm** | Mobile-tauglich, sichtbarer Fokus, `prefers-reduced-motion` respektiert. |
| 🎨 | **Farbpalette aus dem Tatort** | Alle Grüntöne stammen direkt aus dem Original-Code (`#7AA672`, `#3D7733`, `#FFFF00`). |

---

## 🚨 Schwachstellen-Analyse

> **Az. RECHNER-2026-0815**

| Feld | Befund |
|---|---|
| **CVSS-Basiswert** | `0.0 / 10` — niedriger geht nur mit ausgeschaltetem Rechner |
| **Schweregrad** | KEINER |
| **Angriffsvektor** | Tastatur, genauer: die Ziffern `0–9` |
| **Benötigte Rechte** | keine, höchstens ein Grundschulabschluss |
| **Auswirkung** | das Ergebnis erscheint im Feld `screen` (ein Eingabefeld, kein Monitor) |
| **Empfohlene Gegenmaßnahme** | Klassenstufe 5 wiederholen |

---

## 🔍 Beweismittel

<div align="center">

| Exhibit 1 — Die Inszenierung | Exhibit 2 — Die Nahaufnahme |
|:---:|:---:|
| ![ACCESS DENIED im Beitrag](tagesschau-access-denied.png) | ![Der Quellcode in Nahaufnahme](tagesschau-quellcode.png) |
| Grüner Code, dunkler Raum, roter Stempel. | Ein HTML-Formular mit Knöpfen von 0 bis 9. |

</div>

---

## 🧾 Beweisstück A — der „Schadcode"

<details>
<summary><b>Quelltext anzeigen (auf eigene Verantwortung)</b></summary>

```html
<form method="post" name="form1">
<table bgColor="#7AA672">
 <td colSpan="P4"><b><font color="#FFFF00">SYSTEM</font></b></td>
 <input name="C"    onclick="button(11,'C')"    value=" C ">
 <input name="7"    onclick="button(7 ,'')"     value=" 7 ">
 <input name="sqrt" onclick="button(11,'sqrt')" value="sqrt">  <!-- Quadratwurzel, kein Geheimkommando -->
 <input name="exp"  onclick="button(11,'exp')"  value="exp">   <!-- Exponentialfunktion, kein Exploit -->
 <input name="screen" value="0">                               <!-- Anzeigefeld, nicht Ihr Bildschirm -->
</form>
```

`colSpan="P4"` ist übrigens die **einzige echte Schwachstelle**: ein Tippfehler. Müsste `4` heißen. Falls hier irgendetwas ein CVE verdient, dann dieser Buchstabe.

</details>

---

## 🚀 Lokal starten

Kein Build. Keine Toolchain. Einfach öffnen:

```bash
git clone https://github.com/miaseemann/tv-total-hacker-taschenrechner.git
cd tv-total-hacker-taschenrechner

# Variante A: Doppelklick auf index.html

# Variante B: lokaler Server (empfohlen, damit das Video lädt)
python3 -m http.server 8000
# → http://localhost:8000
```

---

## 📁 Projektstruktur

```
tv-total-hacker-taschenrechner/
├── index.html                     # Der Satire-Artikel (Hauptseite)
├── rechner.html                   # Nur der Taschenrechner, pur
├── tagesschau-access-denied.png   # Beweismittel · Exhibit 1
├── tagesschau-quellcode.png       # Beweismittel · Exhibit 2
└── README.md                      # Diese Datei
```

---

## 🛠️ Tech-Stack

`HTML5` · `CSS3` · `Vanilla JavaScript` · `Grundrechenarten` — und sonst nichts.

---

## 🔗 Links

- 🌐 **Live:** [tagesschau-hacker-taschenrechner.mia.bio](https://tagesschau-hacker-taschenrechner.mia.bio)
- 🧮 **Nur der Rechner:** [`rechner.html`](rechner.html)
- ▶️ **Der Beitrag ab 4:51:** [YouTube](https://www.youtube.com/watch?v=Pz6t1yo_-zM&t=291s)
- 👩‍💻 **Portfolio:** [mia.bio](https://mia.bio)
- 📄 **Impressum:** [lippe.io/impressum](https://lippe.io/impressum)
- 🔒 **Datenschutz:** [lippe.io/datenschutz](https://lippe.io/datenschutz)

---

## ⚖️ Hinweis

Dies ist **Satire**. Der Code rechnet, der Rest ist Kabarett. Die Screenshots stammen aus einem TV-Beitrag und sind urheberrechtlich geschützt; sie werden hier im Rahmen der kritischen Auseinandersetzung mit dem Beitrag verwendet. *Bereitgestellt für TV total.*

## 📜 Lizenz

Code unter **MIT** © 2026 Mia Seemann. Die Screenshots liegen beim jeweiligen Rechteinhaber.

<div align="center">
<br>
<b>Bisher gemeldete Sicherheitsvorfälle durch Benutzung: keine.</b>
</div>
