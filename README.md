<div align="center">

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/title-screen-still.webp" />
  <img src="./assets/title-screen.webp" width="100%" alt="Visal Sattar. Computer Science Graduate | Cybersecurity | Focused on Offensive Security &amp; AI Red Teaming. Pixel art room at night: a person works at a computer that watches network traffic, a white cat sits on the rug, and a window looks out over the city." />
</picture>

<a href="mailto:visalsattar.dev@gmail.com"><img src="./assets/connect-email.svg" width="104" alt="Email visalsattar.dev@gmail.com" /></a>
<a href="https://visalsattar.github.io/assets/Visal_Sattar_CV.pdf"><img src="./assets/connect-cv.svg" width="104" alt="Save my CV as a PDF" /></a>
<a href="https://github.com/visalsattar"><img src="./assets/connect-github.svg" width="104" alt="GitHub visalsattar" /></a>
<a href="https://x.com/visalsattardev"><img src="./assets/connect-x.svg" width="104" alt="X @visalsattardev" /></a>
<a href="https://linkedin.com/in/visalsattar"><img src="./assets/connect-linkedin.svg" width="104" alt="LinkedIn in/visalsattar" /></a>
<a href="https://visalsattar.github.io"><img src="./assets/connect-portfolio.svg" width="104" alt="Portfolio site visalsattar.github.io" /></a>

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/stats-still.svg" />
  <img src="./assets/stats.svg" width="600" alt="Measured on my intrusion detection system: 99.50% Random Forest F1; 99.4% replay recall, up from 52%; 1 second for my rate rule to catch a real flood; 284 automated tests" />
</picture>

<sub>Measured on my intrusion detection system. F1 is on a held-out CICIDS2017 split of 45,149 flows, DDoS traffic only.</sub>

</div>

Copy my email:

```text
visalsattar.dev@gmail.com
```

I'm a Computer Science graduate (BS, The University of Agriculture, Peshawar, October 2026) based in Peshawar, Pakistan. I build network security tools and then test where they break; my best work so far is the intrusion detection system below, which I built as the sole developer on a three-person team.

I'm looking for entry-level roles in penetration testing, security engineering or security analysis: on-site in Pakistan, remote, or abroad.

My [portfolio site](https://visalsattar.github.io) has a step-through demo of my intrusion detection system, a terminal you can type into and an AI-guard puzzle.

### <img src="./assets/heading-skills.svg" height="34" alt="Skills" />

<p align="center"><img src="./assets/skills.svg" width="600" alt="Skills. Security: network traffic analysis, intrusion detection, phishing email analysis. Machine learning for security: scikit-learn, TensorFlow, YOLOv8. Languages: Python, SQL, PowerShell. Tools: Scapy, Npcap, Flask, Redis, Docker, Linux, Git. AI-assisted development: Claude Code, Codex, Gemini." /></p>

---

### <img src="./assets/heading-projects.svg" height="34" alt="Projects" />

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/ids-pipeline-still.webp" />
  <img src="./assets/ids-pipeline.webp" width="100%" alt="Pixel art rooms showing the IDS pipeline: network traffic drops into capture, then 78 features, Random Forest and Autoencoder, fusion, Redis, dashboard. Each room lights up as the traffic reaches it." />
</picture>

**[Repository →](https://github.com/visalsattar/AI-Based-Intrusion-Detection-System-for-Real-Time-Threat-Detection)** · Final-year project, Jan 2025 to May 2026, with further testing and fixes up to the viva (5 Oct 2026)

A real-time pipeline that captures network traffic, scores it with a Random Forest and an Autoencoder trained on CICIDS2017, and sends enriched alerts to a React dashboard. A CNN was trained offline for comparison and is not part of the live pipeline.

<details>
<summary><b>Details: how it works, results, testing and known limits</b></summary>
<br>

I was the sole developer on a three-person team. I built the system and made the architecture and model decisions; my teammates wrote the thesis document.

- **Results:** Evaluated on a held-out split (45,149 flows; last 20% of rows, unshuffled) of the CICIDS2017 DDoS file (225,745 rows). The Random Forest reached 99.50% F1. The Autoencoder reached 53.78% F1 (59.78% precision, 48.88% recall) at its operating point. Both numbers are as measured, and they cover DDoS traffic only.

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

    classDef default fill:#23694f,stroke:#7fcfa4,stroke-width:2px,color:#ffffff;
    classDef highlight fill:#f2c879,stroke:#b9853a,stroke-width:2px,color:#141b24;
    class A,H highlight;
```

- **Live Capture:** A Scapy sniffer runs on the Windows host through Npcap (as Administrator) and captures TCP and UDP traffic. My own feature extractor rebuilds the 78 CICFlowMeter flow features the models were trained on from packet headers and timing.
- **Real-Time Alerts:** Detections flow through Redis Streams to Flask and out to the React dashboard over Socket.IO, enriched with GeoIP and AbuseIPDB data. Unconfirmed anomaly alerts are capped at MEDIUM severity so they can't trigger blocking.
- **Deployment:** Redis, Flask, and React run in Docker Compose; capture stays on the host. The backend waits for Redis to pass its healthcheck before it starts, so a slow Redis start doesn't crash it.
- **Replay & Live Testing:** Replaying CIC's raw Friday pcap through the live pipeline gave 99.4% recall at 100% precision, after I found and fixed three extractor mismatches that had cut recall to 52%. This shows that my live features match the ones the models were trained on. It does not show detection of new attacks. On live floods from my own devices the ML models did not detect them, so I added a model-independent connection-rate rule that caught a real flood from my phone within 1 second.
- **Testing:** An automated pytest suite (284 tests, all passing) covers preprocessing, train/test leakage, fusion logic, flow scoring, route security and blocking behaviour.
- **Known Limits:** Latency is measured only from Redis to the dashboard (2.5 ms median), not end to end from capture to browser. The ML models do not detect attack types or traffic shapes they were not trained on; that's why the rate rule exists.

</details>

**Tech stack:** `Python 3.11` `Scapy` `Npcap` `TensorFlow/Keras` `scikit-learn` `Flask` `Redis Streams` `Socket.IO` `React` `Docker Compose`

---

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/trash-sea-still.webp" />
  <img src="./assets/trash-sea.webp" width="100%" alt="Pixel art underwater scene: a diving robot shines its lamp along the sea floor, and labelled detection boxes appear around a bottle, a can and a bag" />
</picture>

**[Repository →](https://github.com/visalsattar/Underwater_Trash_Detection_with_YOLOv8)** · Personal project, Feb 2024 to Dec 2024

A Flask web app that runs a YOLOv8s segmentation model, fine-tuned on the TrashCan underwater dataset, on an uploaded image and returns it with labelled bounding boxes.

<details>
<summary><b>Details: training, datasets and the web app</b></summary>
<br>

```mermaid
graph LR
    A((Uploaded Image)) --> B[Flask Upload <br> + Validation]
    B --> C{Fine-tuned <br> YOLOv8s-seg}
    C --> D[Bounding Boxes <br> + Class Labels]
    D --> G[Labelled Image <br> Output]

    classDef default fill:#23694f,stroke:#7fcfa4,stroke-width:2px,color:#ffffff;
    classDef highlight fill:#f2c879,stroke:#b9853a,stroke-width:2px,color:#141b24;
    class A,G highlight;
```

- **Model Fine-Tuning:** Fine-tuned YOLOv8s-seg on the TrashCan underwater dataset (22 classes: 14 trash types plus marine life, plants and ROVs to reduce false detections), reaching 0.712 box mAP@50 and 0.690 mask mAP@50 after a 10-epoch baseline run.
- **Dataset Comparison:** Compared four trash datasets (TrashCan, Trash-ICRA19, Drinking Waste, UAVVaste) in Colab, normalising bounding boxes into YOLO format with Python and OpenCV.
- **Web Service:** A Flask app that returns uploaded images with labelled detections and segmentation masks, with filename sanitisation and an image-type allowlist.

</details>

**Tech stack:** `Python` `YOLOv8` `PyTorch` `OpenCV` `Flask` `Google Colab`

---

### <img src="./assets/heading-small.svg" height="34" alt="Small projects" />

Security side projects, Oct to Nov 2026

<a href="https://github.com/visalsattar/phishing-triage-toolkit"><picture><source media="(prefers-reduced-motion: reduce)" srcset="./assets/card-phishing-still.webp" /><img align="left" src="./assets/card-phishing.webp" width="38%" alt="Phishing triage toolkit: an inbox is checked line by line, and the bad email hangs from a fishing hook" /></picture></a>

**Phishing triage toolkit**

Analysis of a four-email phishing campaign and a legitimate control, with a checklist for non-technical staff and a SOC decision tree. SPF and DKIM passed on the phishing email, but only for the attacker's own domain.

**[Repository →](https://github.com/visalsattar/phishing-triage-toolkit)**

<br clear="left"><br>

<a href="https://github.com/visalsattar/classical-cipher-breaker"><picture><source media="(prefers-reduced-motion: reduce)" srcset="./assets/card-cipher-still.webp" /><img align="left" src="./assets/card-cipher.webp" width="38%" alt="Classical cipher breaker: a board turns KHOOR into HELLO as the letter counts on a screen line up" /></picture></a>

**Classical cipher breaker**

A Caesar cipher cracker that recovers the key from ciphertext alone with frequency analysis. It tries all 26 keys and keeps the one whose letter counts are closest to normal English.

**[Repository →](https://github.com/visalsattar/classical-cipher-breaker)**

<br clear="left"><br>

<a href="https://github.com/visalsattar/password-strength-checker"><picture><source media="(prefers-reduced-motion: reduce)" srcset="./assets/card-password-still.webp" /><img align="left" src="./assets/card-password.webp" width="38%" alt="Password strength checker: 123456 is refused with an open red padlock, then a longer password closes a green one" /></picture></a>

**Password strength checker**

A command-line checker that rejects 10,000 known leaked passwords and gives specific tips. It also catches leaked words with swapped letters, such as `P@ssword1`.

**[Repository →](https://github.com/visalsattar/password-strength-checker)**

<br clear="left">

---

### <img src="./assets/heading-writeups.svg" height="34" alt="Writeups" />

<a href="https://visalsattar.github.io/writeups/cic-friday-ddos-wireshark/"><picture><source media="(prefers-reduced-motion: reduce)" srcset="./assets/writeup-ddos-still.webp" /><img align="left" src="./assets/writeup-ddos.webp" width="38%" alt="Writeup 1, finding a DDoS flood: three machines push red packets through a firewall until a web server overheats" /></picture></a>

**Finding the DDoS in CIC's Friday capture with Wireshark**

Analysis of 30 minutes of the public CIC-IDS2017 dataset, where I isolated 95,683 connection attempts to port 80 on one web server, about 81 every second.

**[Read this writeup →](https://visalsattar.github.io/writeups/cic-friday-ddos-wireshark/)**

<br clear="left"><br>

<a href="https://visalsattar.github.io/writeups/cic-friday-botnet-beaconing-wireshark/"><picture><source media="(prefers-reduced-motion: reduce)" srcset="./assets/writeup-botnet-still.webp" /><img align="left" src="./assets/writeup-botnet.webp" width="38%" alt="Writeup 2, finding botnet beaconing: an unattended computer calls a locked server on a timer while a white cat sleeps" /></picture></a>

**Finding botnet beaconing in CIC's Friday capture with Wireshark**

Analysis of the same 30 minutes, where I found five internal machines calling one outside server on port 8080, and measured one of them trying almost exactly every 101 seconds.

**[Read this writeup →](https://visalsattar.github.io/writeups/cic-friday-botnet-beaconing-wireshark/)**

<br clear="left">

---

### <img src="./assets/heading-experience.svg" height="34" alt="Experience" />

<picture><source media="(prefers-reduced-motion: reduce)" srcset="./assets/experience-still.webp" /><img src="./assets/experience.webp" width="100%" alt="Web Development and Database Intern, Bureau of Agriculture Information KP, June to December 2023: an office desk with a web page on a monitor and a phone, and a tractor in the field outside" /></picture>

**Web Development & Database Intern | Bureau of Agriculture Information KP, Peshawar, Pakistan**
*Jun 2023 to Dec 2023*
- Built responsive web pages for the Bureau with HTML5, CSS3, JavaScript, and Bootstrap so staff could use them on phones, tablets, and desktops.
- Designed relational SQL schemas and wrote the queries used for internal data extraction and reporting.
- Wrote a JavaScript time-tracking tool for internal use.

---

### <img src="./assets/heading-certifications.svg" height="34" alt="Certifications" />

<a href="https://www.credly.com/go/uoRYycZS"><picture><source media="(prefers-reduced-motion: reduce)" srcset="./assets/certifications-still.webp" /><img src="./assets/certifications.webp" width="100%" alt="Google Cybersecurity Professional Certificate, May 2026, done. CompTIA Security+, exam planned for early 2027." /></picture></a>

- **Google Cybersecurity Professional Certificate**, Google (Coursera), completed May 2026 · [Verify on Credly ↗](https://www.credly.com/go/uoRYycZS)
- **CompTIA Security+**, in progress, exam planned for early 2027
