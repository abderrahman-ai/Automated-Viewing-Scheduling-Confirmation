<div align="center">

# 🏠 Automated Property Viewing Scheduling & Confirmation

**An end-to-end, AI-powered real estate automation built in n8n to eliminate phone tag, coordinate agent/landlord availability via Telegram, and execute automated calendar booking and reminder cascades.**

[![n8n](https://img.shields.io/badge/n8n-%23FF6584.svg?style=for-the-badge&logo=n8n&logoColor=white)](https://n8n.io/)
[![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white)](https://openai.com/)
[![Telegram](https://img.shields.io/badge/Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white)](https://telegram.org/)
[![Google Calendar](https://img.shields.io/badge/Google%20Calendar-4285F4?style=for-the-badge&logo=google-calendar&logoColor=white)](https://workspace.google.com/)
[![HubSpot](https://img.shields.io/badge/HubSpot-%23ff7a59.svg?style=for-the-badge&logo=hubspot&logoColor=white)](https://hubspot.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)

</div>

---

## 📌 System Architecture & Process Flow

This automated pipeline handles inbound prospect messages, classifies intent via AI, checks real-time calendar availability, coordinates key-holders, manages booking confirmations, and executes a full pre- and post-viewing reminder sequence.

```mermaid
graph TD
    A[Telegram Trigger] --> B[Viewing Details Set]
    B --> C[Classify Intent OpenAI]
    C --> D{Viewing Interest?}
    D -- No --> E[Acknowledge Message]
    D -- Yes --> F[Fetch Agent Availability]
    F --> G[Compute Slots]
    G --> H{Requires Landlord?}
    H -- Yes --> I[Poll Landlord Telegram]
    H -- No --> J[Offer Slots To Prospect]
    I --> J
    J --> K[Parse Choice]
    K --> L[Book Google Calendar]
    L --> M[Log Viewing In CRM HubSpot]
    M --> N[Wait Until 48h Before]
    N --> O[48h Reminder]
    O --> P[Wait Until 2h Before]
    P --> Q[2h Reminder]
    Q --> R[Wait Until 1h After]
    R --> S[Post-Viewing Follow-up]

```

---

## ⚡ Core Capabilities

* **🧠 AI-Powered Intent Classification:** Leverages **OpenAI GPT-4o-mini** to parse inbound Telegram messages, verify viewing interest, extract property references, and check if landlord coordination is required.
* **📅 Automated Availability Synchronization:** Connects directly with **Google Calendar** to compute open business slots and filter out scheduling conflicts dynamically.
* **🔑 Intelligent Stakeholder Polling:** Automatically polls tenanted property landlords or key-holders via **Telegram** with a timeout mechanism to ensure smooth property access coordination.
* **🔄 Seamless CRM Logging & Reminders:** Automatically books calendar events with all attendees, logs deals in **HubSpot**, and executes automated **48-hour**, **2-hour**, and **post-viewing** reminder cascades.

---

## 📂 Repository Structure

```plaintext
📦 n8n-workflows
├── 📄 workflow.json                                      # Complete n8n workflow export
└── 📄 README.md                                          # Documentation & setup guide

```

---

## ⚙️ Installation & Configuration

Follow these steps to deploy the workflow in any self-hosted or cloud-managed n8n instance:

1. **Import Workflow Blueprint**

* Download the workflow JSON file from this repository.
* Import the JSON file directly into your n8n workspace.

2. **Configure Credentials & Parameters**

* **Telegram Bot:** Link your Telegram API credentials for both triggers and messaging nodes.
* **OpenAI API:** Connect your OpenAI account to power the intent classification node.
* **Google Calendar:** Configure your OAuth2 credentials and specify your target calendar email.
* **HubSpot CRM:** Set up your HubSpot OAuth2 credentials to log qualified viewing deals.
* **Viewing Details Node:** Populate the placeholder parameters with your property address, Google Maps link, agent details, landlord contacts, and parking instructions.

3. **Activate Pipeline**

* Enable the Telegram trigger node and test an inbound message to verify the workflow execution.

---

## 🤝 Project Contribution

Contributions, issues, and feature requests are welcome! Feel free to open an issue or submit a pull request via the project repository.

```

```
