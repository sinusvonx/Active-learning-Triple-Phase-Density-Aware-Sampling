# 🧠 TriDas: Adaptive Active Learning Methode für Bildklassifikation

Dieses Repository enthält die Implementierung und Anwendung von **TriDas**, einer von mir entwickelten Methode zur aktiven Auswahl von Bilddaten im Bereich der Active Learning Forschung. Die Methode entstand im Rahmen meiner **Masterarbeit** und kombiniert verschiedene Unsicherheitsmetriken mit Clusteranalyse für eine effiziente Datenannotation.

---

## 📌 Hintergrund & Motivation

In vielen industriellen Anwendungen ist die manuelle Bildannotation kostenintensiv. Ziel dieser Arbeit war es, eine adaptive Strategie zu entwickeln, mit der **informative und vielfältige Bilder** für die Annotation ausgewählt werden, um so den Lernfortschritt eines Modells mit minimalem Labelaufwand zu maximieren.

---

## ⚙️ Methodiküberblick

Die Methode kombiniert:
- 📊 **K-Means Clustering** für Gruppierung unlabeled Daten
- 📉 **Unsicherheitsmetriken**: Margin Sampling + Mean Squared Error
- 🧮 **Entropie, KL-Divergenz & Gini Index** zur Bewertung von Clustern
- 📐 **Elbow Method** zur Clustergruppierung
- 🎯 **Adaptive Auswahlstrategie**:
  - Unsicherste Cluster → gezielte Auswahl
  - Mittlere Cluster → teils gezielt, teils zufällig
  - Stabile Cluster → zufällige Auswahl für Diversität

Die resultierende Auswahl wird als Excel-Datei exportiert.

---

## 🗂️ Dateien

| Datei | Beschreibung |
|-------|--------------|
| `TriDas.ipynb` | Implementierung der gesamten Methode in einem Jupyter Notebook |
| `Active_Learning_Selection_Weighted.xlsx` | Ergebnis der Bildauswahl |
| `Masterarbeit_FranckLeonel_KamdemFotso.pdf` | Offizielle Masterarbeit zur Methode |

---

## 📈 Verwendete Bibliotheken

- `pandas`, `numpy`, `scikit-learn`, `matplotlib`
- `kneed`, `tqdm`, `scipy`
- Export: `openpyxl`, `Google Colab files` (für interaktiven Download)

---

## 🚀 Anwendung

1. Lade die annotierte Excel-Datei hoch
2. Starte das Notebook
3. TriDas berechnet Metriken, wählt Bilder & exportiert Excel-Datei

---

## 📄 Zitat

Wenn du diese Methode verwendest, nenne bitte:

> **Kamdem Fotso, Franck Leonel (2025): TriDas - Dreistufige Adaptive Selektion für Active Learning. Masterarbeit.**

---
