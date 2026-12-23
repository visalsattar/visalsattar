<div align="center">

# Visal Sattar

<img src="./banner.svg" width="100%" alt="Visal Sattar. Computer Science Graduate | Cybersecurity | Focused on Offensive Security &amp; AI Red Teaming" />

[![Location](https://img.shields.io/badge/LOCATION-PESHAWAR_PK-0D1117?style=for-the-badge&logo=googlemaps&logoColor=00E5FF)](#)
[![Education](https://img.shields.io/badge/BS_COMPUTER_SCIENCE-OCT_2026-0D1117?style=for-the-badge&logo=databricks&logoColor=00E5FF)](#)
[![Security+](https://img.shields.io/badge/SECURITY%2B-IN_PROGRESS_EARLY_2027-0D1117?style=for-the-badge&logo=comptia&logoColor=00E5FF)](#)
[![Email](https://img.shields.io/badge/EMAIL-VISALSATTAR.DEV%40GMAIL.COM-0D1117?style=for-the-badge&logo=minutemailer&logoColor=00E5FF)](mailto:visalsattar.dev@gmail.com)
[![Portfolio](https://img.shields.io/badge/PORTFOLIO-VISALSATTAR.GITHUB.IO-0D1117?style=for-the-badge&logo=github&logoColor=00E5FF)](https://visalsattar.github.io)
[![LinkedIn](https://img.shields.io/badge/LINKEDIN-VISALSATTAR-0D1117?style=for-the-badge)](https://linkedin.com/in/visalsattar)

</div>
<br>

### What I do

Computer Science graduate (BS, Oct 2026, The University of Agriculture, Peshawar). I build network security tools and machine-learning applications, and I like finding where my own systems break. I'm open to entry-level cybersecurity roles and working toward offensive security and AI red teaming.

- **Network Security:** Live packet capture, intrusion detection, network traffic analysis, GeoIP and AbuseIPDB lookups
- **Hands-on Tools:** Scapy, Npcap, Linux, Windows, PowerShell, Docker, Git
- **Computer Vision:** YOLOv8 object detection and segmentation, dataset preparation, fine-tuning
- **Systems & Infrastructure:** Docker Compose, Redis Streams, Flask, Socket.IO
- **Looking For:** junior roles in penetration testing, security engineering or security analysis

---

### AI-based intrusion detection system (IDS)
**[Repository →](https://github.com/visalsattar/AI-Based-Intrusion-Detection-System-for-Real-Time-Threat-Detection)** · Final-year project, Jan 2025 to Oct 2026 (submitted May 2026; validation continued after submission)

I was the sole developer on a three-person team. I wrote all the code and made the architecture and model decisions; my teammates wrote the thesis document.

> A real-time pipeline that captures network traffic, scores it with a Random Forest and an Autoencoder trained on CICIDS2017, and sends enriched alerts to a React dashboard. A CNN was trained offline for comparison and is not part of the live pipeline.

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
- **Results:** Evaluated on a held-out split (45,149 flows; last 20% of rows, unshuffled) of the CICIDS2017 DDoS file (225,745 rows). The Random Forest reached 99.50% F1. The Autoencoder reached 53.78% F1 (59.78% precision, 48.88% recall) at its operating point. Both numbers are as measured, and they cover DDoS traffic only.
- **Real-Time Alerts:** Detections flow through Redis Streams to Flask and out to the React dashboard over Socket.IO, enriched with GeoIP and AbuseIPDB data. Unconfirmed anomaly alerts are capped at MEDIUM severity so they can't trigger blocking.
- **Deployment:** Redis, Flask, and React run in Docker Compose; capture stays on the host. The backend waits for Redis to pass its healthcheck before it starts, so a slow Redis start doesn't crash it.
- **Replay & Live Testing:** Replaying CIC's raw Friday pcap through the live pipeline gave 99.4% recall at 100% precision, after I found and fixed three extractor mismatches that had cut recall to 52%. This shows that my live features match the ones the models were trained on. It does not show detection of new attacks. On live floods from my own devices the ML models did not detect the attack, so I added a model-independent connection-rate rule that caught a real phone's flood within 1 second.
- **Testing:** An automated pytest suite (222 tests) covers preprocessing, train/test leakage, fusion logic, flow scoring, route security and blocking behaviour.
- **Not Done Yet:** No end-to-end capture-to-browser latency measurement (only Redis-to-dashboard delivery, 2.5 ms median, is measured), and the ML models do not detect attack types or traffic shapes they were not trained on.

**Tech Stack:** Python 3.11 | Scapy | Npcap | TensorFlow/Keras | scikit-learn | Flask | Redis Streams | Socket.IO | React | Docker Compose

---

### Underwater trash detection with YOLOv8
**[Repository →](https://github.com/visalsattar/Underwater_Trash_Detection_with_YOLOv8)** · Personal project, Feb 2024 to Dec 2024

A Flask web app that runs a YOLOv8s segmentation model, fine-tuned on the TrashCan underwater dataset, on an uploaded image and returns it with labelled bounding boxes.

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

**Tech Stack:** Python | YOLOv8 | PyTorch | OpenCV | Flask | Google Colab

---

### Experience

**Web Development & Database Intern | Bureau of Agriculture Information KP**
*Jun 2023 to Dec 2023*
- Built responsive intranet web pages with HTML5, CSS3, JavaScript, and Bootstrap so staff could use them on phones, tablets, and desktops.
- Designed relational SQL schemas and wrote the queries used for internal data extraction and reporting.
- Wrote a JavaScript time-tracking tool for internal use.

---

### Certifications

- **Google Cybersecurity Professional Certificate**, Google (Coursera), completed May 2026
- **CompTIA Security+**, in progress, exam planned for early 2027
