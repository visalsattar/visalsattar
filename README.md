<div align="center">

# Visal Sattar

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/title-screen.png" />
  <img src="./assets/title-screen.webp" width="100%" alt="Visal Sattar. Computer Science Graduate | Cybersecurity | Focused on Offensive Security &amp; AI Red Teaming. A 3D cyber samurai with a white cat on his shoulder guards a night city." />
</picture>

[![Location](https://img.shields.io/badge/LOCATION-PESHAWAR_PK-0D1117?style=for-the-badge&logo=googlemaps&logoColor=00E5FF)](#)
[![Education](https://img.shields.io/badge/BS_COMPUTER_SCIENCE-OCT_2026-0D1117?style=for-the-badge&logo=databricks&logoColor=00E5FF)](#)
[![Security+](https://img.shields.io/badge/SECURITY%2B-IN_PROGRESS_EARLY_2027-0D1117?style=for-the-badge&logo=comptia&logoColor=00E5FF)](#)
[![Email](https://img.shields.io/badge/EMAIL-VISALSATTAR.DEV%40GMAIL.COM-0D1117?style=for-the-badge&logo=minutemailer&logoColor=00E5FF)](mailto:visalsattar.dev@gmail.com)
[![Portfolio](https://img.shields.io/badge/PORTFOLIO-VISALSATTAR.GITHUB.IO-0D1117?style=for-the-badge&logo=github&logoColor=00E5FF)](https://visalsattar.github.io)
[![LinkedIn](https://img.shields.io/badge/LINKEDIN-VISALSATTAR-0D1117?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0iIzAwRTVGRiIgZD0iTTIwLjQ1IDIwLjQ1aC0zLjU2di01LjU3YzAtMS4zMy0uMDMtMy4wNC0xLjg1LTMuMDQtMS44NSAwLTIuMTQgMS40NS0yLjE0IDIuOTR2NS42N0g5LjM1VjloMy40MXYxLjU2aC4wNWMuNDgtLjkgMS42NC0xLjg1IDMuMzctMS44NSAzLjYgMCA0LjI3IDIuMzcgNC4yNyA1LjQ2djYuMjh6TTUuMzQgNy40M2EyLjA2IDIuMDYgMCAxIDEgMC00LjEzIDIuMDYgMi4wNiAwIDAgMSAwIDQuMTN6TTcuMTIgMjAuNDVIMy41NlY5aDMuNTZ2MTEuNDV6TTIyLjIyIDBIMS43N0MuNzkgMCAwIC43NyAwIDEuNzN2MjAuNTRDMCAyMy4yMy43OSAyNCAxLjc3IDI0aDIwLjQ1Yy45OCAwIDEuNzgtLjc3IDEuNzgtMS43M1YxLjczQzI0IC43NyAyMy4yIDAgMjIuMjIgMHoiLz48L3N2Zz4K)](https://linkedin.com/in/visalsattar)
[![CV](https://img.shields.io/badge/CV-DOWNLOAD_PDF-0D1117?style=for-the-badge&logo=readdotcv&logoColor=00E5FF)](https://visalsattar.github.io/assets/Visal_Sattar_CV.pdf)

</div>

### What I do

**Who I am:** Computer Science graduate (BS, Oct 2026, The University of Agriculture, Peshawar) who builds network security tools and tests where they break, aiming for offensive security and AI red teaming.<br>
**Best project:** an [AI-based intrusion detection system](https://github.com/visalsattar/AI-Based-Intrusion-Detection-System-for-Real-Time-Threat-Detection) that captures live traffic, scores every flow with machine learning, and sends alerts to a real-time dashboard.<br>
**Looking for:** entry-level roles in penetration testing, security engineering or security analysis: on-site in Pakistan, remote, or abroad.

- **Network Security:** Live packet capture, intrusion detection, network traffic analysis, GeoIP and AbuseIPDB lookups
- **Hands-on Tools:** Scapy, Npcap, Linux, Windows, PowerShell, Docker, Git
- **Computer Vision:** YOLOv8 object detection and segmentation, dataset preparation, fine-tuning
- **Systems & Infrastructure:** Docker Compose, Redis Streams, Flask, Socket.IO

---

### Level 1: pick a mission

<div align="center">

<a href="https://github.com/visalsattar/AI-Based-Intrusion-Detection-System-for-Real-Time-Threat-Detection"><img src="./assets/mission-ids.svg" width="32%" alt="AI-based intrusion detection system" /></a>
<a href="https://github.com/visalsattar/Underwater_Trash_Detection_with_YOLOv8"><img src="./assets/mission-trash.svg" width="32%" alt="Underwater trash detection with YOLOv8" /></a>
<a href="https://visalsattar.github.io"><img src="./assets/mission-portfolio.svg" width="32%" alt="Security portfolio site" /></a>

</div>

---

### Level 2: AI-based intrusion detection system (IDS)

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/ids-city.png" />
  <img src="./assets/ids-city.webp" width="100%" alt="3D city showing the IDS pipeline: traffic, capture, 78 features, Random Forest and Autoencoder, fusion, Redis, dashboard" />
</picture>

**[Repository →](https://github.com/visalsattar/AI-Based-Intrusion-Detection-System-for-Real-Time-Threat-Detection)** · Final-year project, Jan 2025 to Oct 2026 (submitted May 2026; validation continued after submission)

I was the sole developer on a three-person team. I wrote all the code and made the architecture and model decisions; my teammates wrote the thesis document.

> A real-time pipeline that captures network traffic, scores it with a Random Forest and an Autoencoder trained on CICIDS2017, and sends enriched alerts to a React dashboard. A CNN was trained offline for comparison and is not part of the live pipeline.

- **Results:** Evaluated on a held-out split (45,149 flows; last 20% of rows, unshuffled) of the CICIDS2017 DDoS file (225,745 rows). The Random Forest reached 99.50% F1. The Autoencoder reached 53.78% F1 (59.78% precision, 48.88% recall) at its operating point. Both numbers are as measured, and they cover DDoS traffic only.

<details>
<summary><b>Open the full mission file: how it works, testing and known limits</b></summary>
<br>

```mermaid
graph LR
    A((Live Network Traffic)) --> B[Scapy + Npcap: <br> Packet Capture]
    B --> C[Flow Feature <br> Extraction]
    C --> E[Random Forest]
    C --> F[Autoencoder]
    E --> D{Fusion Layer}
    F --> D
    D --> G[(Redis Streams)]
    G --> H[React Dashboard <br> + GeoIP / AbuseIPDB]

    classDef default fill:#0D1117,stroke:#00E5FF,stroke-width:1px,color:#E6EDF3;
    classDef highlight fill:#00E5FF,stroke:#00E5FF,color:#000000;
    class A,H highlight;
```

- **Live Capture:** A Scapy sniffer runs on the Windows host through Npcap (as Administrator) and captures TCP and UDP traffic. My own feature extractor rebuilds the 78 CICFlowMeter flow features the models were trained on from packet headers and timing.
- **Real-Time Alerts:** Detections flow through Redis Streams to Flask and out to the React dashboard over Socket.IO, enriched with GeoIP and AbuseIPDB data. Unconfirmed anomaly alerts are capped at MEDIUM severity so they can't trigger blocking.
- **Deployment:** Redis, Flask, and React run in Docker Compose; capture stays on the host. The backend waits for Redis to pass its healthcheck before it starts, so a slow Redis start doesn't crash it.
- **Replay & Live Testing:** Replaying CIC's raw Friday pcap through the live pipeline gave 99.4% recall at 100% precision, after I found and fixed three extractor mismatches that had cut recall to 52%. This shows that my live features match the ones the models were trained on. It does not show detection of new attacks. On live floods from my own devices the ML models did not detect them, so I added a model-independent connection-rate rule that caught a real flood from my phone within 1 second.
- **Testing:** An automated pytest suite (280 tests, all passing) covers preprocessing, train/test leakage, fusion logic, flow scoring, route security and blocking behaviour.
- **Known Limits:** Latency is measured only from Redis to the dashboard (2.5 ms median), not end to end from capture to browser. The ML models do not detect attack types or traffic shapes they were not trained on; that's why the rate rule exists.

</details>

**Tech Stack:** Python 3.11 | Scapy | Npcap | TensorFlow/Keras | scikit-learn | Flask | Redis Streams | Socket.IO | React | Docker Compose

---

### Level 3: Underwater trash detection with YOLOv8

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/trash-sea.png" />
  <img src="./assets/trash-sea.webp" width="100%" alt="3D underwater scene: a diving robot lights up a bottle, a can, a bag and a fish while labelled detection boxes appear around them" />
</picture>

**[Repository →](https://github.com/visalsattar/Underwater_Trash_Detection_with_YOLOv8)** · Personal project, Feb 2024 to Dec 2024

A Flask web app that runs a YOLOv8s segmentation model, fine-tuned on the TrashCan underwater dataset, on an uploaded image and returns it with labelled bounding boxes.

<details>
<summary><b>Open the full mission file: training, datasets and the web app</b></summary>
<br>

```mermaid
graph LR
    A((Uploaded Image)) --> B[Flask Upload <br> + Validation]
    B --> C{Fine-tuned <br> YOLOv8s-seg}
    C --> D[Bounding Boxes <br> + Class Labels]
    D --> G[Labelled Image <br> Output]

    classDef default fill:#0D1117,stroke:#00E5FF,stroke-width:1px,color:#E6EDF3;
    classDef highlight fill:#00E5FF,stroke:#00E5FF,color:#000000;
    class A,G highlight;
```

- **Model Fine-Tuning:** Fine-tuned YOLOv8s-seg on the TrashCan underwater dataset (22 classes: 16 trash types plus marine life and ROVs to reduce false detections), reaching 0.712 box mAP@50 and 0.690 mask mAP@50 after a 10-epoch baseline run.
- **Dataset Comparison:** Compared four trash datasets (TrashCan, Trash-ICRA19, Drinking Waste, UAVVaste) in Colab, normalising bounding boxes into YOLO format with Python and OpenCV.
- **Web Service:** A Flask app that returns uploaded images with labelled detections, with filename sanitisation and an image-type allowlist. Segmentation masks are predicted but not yet rendered.

</details>

**Tech Stack:** Python | YOLOv8 | PyTorch | OpenCV | Flask | Google Colab

---

<img src="./assets/home-base.svg" width="100%" alt="Level 4, home base: a pixel-art room with a desk, three monitors, books named after the tools I use and a sleeping white cat" />

<img src="./assets/player-stats.svg" width="100%" alt="Level 5, player stats: 280 automated tests, 78 flow features, 99.50% F1 for the Random Forest on a held-out CICIDS2017 split (DDoS only), 2.5 ms median delivery from Redis to the dashboard" />

### Experience

**Web Development & Database Intern | Bureau of Agriculture Information KP**
*Jun 2023 to Dec 2023*
- Built responsive intranet web pages with HTML5, CSS3, JavaScript, and Bootstrap so staff could use them on phones, tablets, and desktops.
- Designed relational SQL schemas and wrote the queries used for internal data extraction and reporting.
- Wrote a JavaScript time-tracking tool for internal use.

---

### Certifications

- **Google Cybersecurity Professional Certificate**, Google (Coursera), completed May 2026 · [Verify on Credly ↗](https://www.credly.com/go/uoRYycZS)
- **CompTIA Security+**, in progress, exam planned for early 2027
