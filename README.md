# Anton Myronenko

**Computer Vision · Machine Learning · Robotik**

M.Sc. in Automatisierung, computerintegrierten Technologien und Robotik, KPI Kyjiw (Igor Sikorsky Kyiv Polytechnic Institute). Ich entwickle Computer-Vision- und Perception-Pipelines (`PyTorch`, `YOLO`, `OpenCV`, `ONNX`) auf Basis von physikalischer Sensorik, Zustandsschätzung und Regelungstechnik (`Kalman-Filterung`, `BINS/GNSS`, optische Systeme/CCD, `CAD/FEM`).


Praxiserfahrung in der Industrie: QA Test Engineer bei Ajax Systems (IoT-Sicherheitsgeräte) sowie Erfahrung in der Fertigung von Elektrofahrzeugen, UAVs und Elektronik.
---

## Ausgewähltes Projekt

### [fahrzeugteile-yolo-benchmark](https://github.com/a-myronenko-de/fahrzeugteile-yolo-benchmark) — Instanzsegmentierung von Fahrzeugteilen und statistische Auswertung

Durchgängiger Benchmark für Training, Evaluation und Deployment von **YOLOv8n**, **YOLO11n** und **YOLO26n** (`freeze = 0 / 6 / 10`, 9 Konfigurationen) auf **Carparts-Seg** (3.833 Bilder, 23 Klassen):

- **Benchmark-Ergebnisse:** `YOLO26n (freeze=0)` führt bei den Masken (**mAP50-95(M) = 0,602**, **Micro-F1 = 0,772**, **Macro-F1 = 0,750**); `YOLO11n (freeze=0)` führt bei den Bounding Boxes (**mAP50-95(B) = 0,618**).
- **Gefundener Augmentierungsfehler:** `fliplr = 0.5` ohne Tausch der Links-/Rechts-Labels wurde als Hauptursache für Verwechslungen zwischen Seitenklassen diagnostiziert (`s_cross` bis zu **21,9 %** bei `YOLO26n f10`).
- **Datenqualität und statistische Validierung:** **14 / 276 (5,1 %)** Testbilder wurden per Perceptual Hashing (`pHash`, Hamming-Distanz ≤ 6) als Beinahe-Duplikate markiert; die Effekte des Einfrierens wurden mit gepaartem Bootstrap (*B* = 10.000) und Holm-Korrektur für multiples Testen validiert (9/132 signifikante Verschlechterungen, 0 Verbesserungen).
- **Deployment-Werkzeuge:** interaktive Streamlit-App, containerisiertes `Dockerfile` und Benchmark-Skript für Latenz/FPS von PyTorch vs. ONNX Runtime.

<table>
  <tr>
    <td align="center"><img src="assets/carpartseg_inference.png" width="420" alt="CarPartSeg-Inferenz: Originalfoto vs. prognostizierte Masken von YOLO26n f0"><br><sub>CarPartSeg-Inferenz — Originalfoto vs. prognostizierte Masken (<code>YOLO26n f0</code>)</sub></td>
    <td align="center"><img src="assets/bootstrap_holm.png" width="420" alt="Gepaarter Bootstrap ΔF1 mit 95-%-KI und Holm-Korrektur"><br><sub>Gepaarter Bootstrap ΔF1 (<code>B = 10.000</code>) mit 95-%-KI und Holm-Korrektur</sub></td>
  </tr>
</table>

---

## Ingenieurtechnisches und akademisches Portfolio

| Repository | Schwerpunkt | Highlights |
| :--- | :--- | :--- |
| [Masterarbeit](https://github.com/a-myronenko-de/Masterarbeit) | Masterarbeit (95/100, Dez. 2026) | Vollständige 154-seitige Masterarbeit, Verteidigungspräsentation mit 31 Folien, Klassen-Collagen der 9 Modelle und Fehleranalyse (`results/`), Colab-Notebooks, Streamlit-App und Code-Anhänge |
| [Masterstudium-Projekte](https://github.com/a-myronenko-de/Masterstudium-Projekte) | Masterstudium (2025–2026) | [Computer Vision](https://github.com/a-myronenko-de/Masterstudium-Projekte/tree/main/semester-01/01-computer-vision) (OpenCV, [YOLOv3](https://github.com/a-myronenko-de/Masterstudium-Projekte/tree/main/semester-01/01-computer-vision/practicals/pract05_yolov3), CNN), [digitale Signalverarbeitung](https://github.com/a-myronenko-de/Masterstudium-Projekte/tree/main/semester-01/02-dsp-image-processing) (FFT, Wavelets, FIR/IIR-Filter, Bildrestaurierung), [moderne Regelungstheorie](https://github.com/a-myronenko-de/Masterstudium-Projekte/tree/main/semester-01/03-modern-control-theory) (Kalman-Filterung), [Navigationssysteme](https://github.com/a-myronenko-de/Masterstudium-Projekte/tree/main/semester-02/01-navigation-systems) (BINS/GNSS, Allan-Varianz), Simulink/MATLAB |
| [Bachelorstudium-Projekte](https://github.com/a-myronenko-de/Bachelorstudium-Projekte) | Bachelorstudium (2021–2025) | Python, C#, C++, MATLAB/Simulink, ANSYS-FEM ([Workbench-Projekte über Releases](https://github.com/a-myronenko-de/Bachelorstudium-Projekte/releases/tag/v1.0-ansys-projects)), SolidWorks/AutoCAD |
| [Bachelorarbeit](https://github.com/a-myronenko-de/Bachelorarbeit) | Bachelorarbeit (89/100, Juni 2025) | Optisches Spektrometer mit linearem CCD für 0,4–1,0 µm (`TH7814A`, `GR25-0305`): Aberrationsanalyse (Aber) und mechanische 3D-CAD-Konstruktion/Zeichnungen (SolidWorks) |

---

## Technischer Stack

- **Computer Vision und ML:** Python, PyTorch, Ultralytics YOLO, OpenCV, ONNX Runtime, NumPy, SciPy, pandas, Matplotlib
- **Regelung, Navigation und Sensorik:** Kalman-Filterung, BINS/GNSS, Allan-Varianz, digitale Signalverarbeitung, MATLAB / Simulink
- **Engineering und Deployment:** Docker, Streamlit, Git, C#, C++, SolidWorks, ANSYS

## Ausbildung

**KPI Kyjiw (Igor Sikorsky Kyiv Polytechnic Institute)**
- **M.Sc.** — Automatisierung, computerintegrierte Technologien und Robotik (2025–2026) · Masterarbeit: **95/100**
- **B.Sc.** — Automatisierung und computerintegrierte Technologien (2021–2025) · Bachelorarbeit: **89/100**
