# Help Desk Management Expert System

A production-ready, console-based Python application that utilizes an **Inference Engine** with **Forward Chaining** to diagnose and suggest solutions for common IT Help Desk issues.

Developed using the **Waterfall Model**, this project serves as a comprehensive expert system for 3rd-year AI academic requirements.

---

## 🚀 Features

- **Knowledge Base (125+ Rules)**: Over 125 hardcoded logical checks covering Cloud, Hardware, Network, Security, Performance, and Software issues.
- **Inference Engine**: Implements Forward Chaining logic to match symptoms to predefined diagnosis categories.
- **Intelligent Diagnosis Wizard**: A menu-driven UI that narrows down symptoms based on problem categories to provide precise solutions.
- **Priority-Based Handling**: Automatically sorts resolutions by severity (High, Med, Low).
- **Data Persistence**: Automatic saving and loading of rules and ticket history using JSON.
- **Explanations System**: Provides a "Root Logic" trace for every diagnosis, showing exactly which symptoms led to the conclusion.
- **Admin Portal**: Secure password-protected access (Password: `ai123`) to add new rules to the knowledge base dynamically.

---

## 🛠️ Technology Stack

- **Language**: Python 3.8+
- **Libraries**: Pure Python (Standard Libraries only)
- **Data Format**: JSON (for `rules.json` and `tickets.json`)
- **UI**: ANSI Color-coded Console Interface

---

## 📖 Installation & Usage

1. **Clone the repository**:
   ```bash
   git clone https://github.com/[YOUR-USERNAME]/help-desk-expert-system.git
   cd help-desk-expert-system
   ```

2. **Run the application**:
   ```bash
   python helpdesk_expert.py
   ```

3. **Admin Credentials**:
   - Menu password: `ai123`

---

## 🏗️ Project Structure

- `helpdesk_expert.py`: The single-package core containing the Inference Engine and UI logic.
- `rules.json`: Persistent storage for the Expert Knowledge Base.
- `tickets.json`: Database for historical ticket tracking and AI performance audits.

---

## ⚖️ License

This project is licensed under the MIT License - see the LICENSE file for details.

---

## 🎓 Academic Summary (Waterfall Model)

1. **Requirements Analysis**: Domain defined as IT Help Desk issues. 125 logical checks specified.
2. **System Design**: Modular OOP architecture consisting of `KnowledgeBase`, `InferenceEngine`, `TicketManager`, and `UIHandler`.
3. **Implementation**: Coding the forward-chaining logic and data persistence layers.
4. **Testing**: Logic verification using hardcoded test cases and user validation.
5. **Deployment**: Prepared for cross-platform execution on any Python environment.
