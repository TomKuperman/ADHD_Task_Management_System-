[project_readme.md](https://github.com/user-attachments/files/36215199/project_readme.md)
# AI-Based Task Management System for Supporting Executive Functions in Individuals with ADHD

**Capstone Project – Phase A (Course 61998) | Department of Software Engineering & Information Systems, Braude College of Engineering**

## 📌 Project Overview

This project focuses on developing an intelligent, AI-driven task and time management software system specifically tailored to the cognitive needs of individuals with Attention-Deficit/Hyperactivity Disorder (**ADHD**).

The system is designed to serve as an **Assistive Technology (Cognitive Scaffold)** that compensates for executive function deficits—such as planning, prioritization, time management, and task initiation—across both daily routines and long-term planning, **without claiming to provide clinical diagnosis**.

## 🎯 Core Objectives & System Components

1. **Zero-Friction Multi-Channel Ingestion & Adaptive Task Decomposition:**

   * Enables effortless capture of tasks, events, and deadlines across diverse interfaces to minimize cognitive friction: manual text entry, voice input (Speech-to-Text), image and screenshot processing (OCR), and passive synchronization with external communication channels such as email and WhatsApp.

   * An AI processing pipeline analyzes unstructured input, extracts actionable entities and deadlines, and recursively decomposes overwhelming tasks into atomic, actionable micro-tasks (5–15 minutes).

2. **Cross-Platform Synchronization & Smart Scheduling:**

   * Integrates in real time with existing time-management, development, and storage platforms (including **Google Calendar**, Outlook, and GitHub) to achieve bidirectional synchronization and centralize all user commitments into a unified workspace.

   * Automatically schedules decomposed micro-tasks into available time slots on the user's calendar while respecting temporal constraints and preferences.

3. **Guilt-Free Dynamic Rescheduling & Neuro-Inclusive UI:**

   * When schedule deviations, incomplete tasks, or unexpected disruptions occur, the scheduling engine silently re-optimizes and shifts tasks to the next available time window—mitigating **Cognitive Overload** and Rejection Sensitive Dysphoria (**RSD**).

   * Features a minimalist, distraction-free user interface (**Focus View**) that anchors user attention exclusively on the immediate actionable step.

4. **Hybrid Local–Cloud AI Architecture & Context Memory:**

   * Combines a lightweight local Small Language Model (SLM/Local LLM) that learns behavioral patterns, preserves data privacy, and maintains a personalized **User Context Profile**, alongside a high-capacity cloud LLM invoked selectively for complex semantic reasoning and task decomposition.

## 🏗️ System Architecture (4-Layer Modular Design)

* **Plugins & Ingestion Layer:** Browser extensions, messaging bots, email parsers, and multimodal adapters (voice/OCR) that normalize raw user inputs into a unified schema.

* **Hybrid AI Processing Pipeline:** A local model managing personal context memory and routing, paired with a cloud LLM for Named Entity Recognition (NER) and adaptive micro-task decomposition.

* **Sync & Scheduling Engine:** A constraint-aware time-blocking and dynamic rescheduling algorithm integrated bidirectionally with Google Calendar API.

* **Neuro-Inclusive Web UI:** A minimalist "Focus View" interface designed to reduce extraneous cognitive load and provide immediate positive reinforcement.

## 📚 Literature Review & Core References (`Literature_Review_Articles/`)

The `Literature_Review_Articles/` directory contains **9 foundational academic papers** supporting the four architectural pillars of the system:

### 1. Executive Function Support in ADHD & Cognitive Load Reduction

* **Shah et al. (2026)** – *Extending LLM-based support for software engineers with ADHD* (Tether 2.0)

* **Weisberg et al. (2014)** – *TangiPlan: Designing an Assistive Technology to Enhance Executive Functioning Among Children with ADHD*

* **Oviatt (2006)** – *Human-Centered Design Meets Cognitive Load Theory: Designing Interfaces that Help People Think*

### 2. Multi-Channel Action Extraction & Adaptive Task Decomposition

* **Motahari Nezhad et al. (2017)** – *eAssistant: Cognitive Assistance for Identification and Auto-Triage of Actionable Conversations*

* **Prasad et al. (2024)** – *ADAPT: As-Needed Decomposition and Planning with Language Models*

* **Liu et al. (2025)** – *Select-Then-Decompose: From Empirical Analysis to Adaptive Selection Strategy for Task Decomposition in LLMs*

### 3. Dynamic Personal Task Scheduling

* **Refanidis (2007)** – *Managing Personal Tasks with Time Constraints and Preferences*

### 4. Hybrid Edge–Cloud AI & Cognitive Memory Mechanisms

* **Li et al. (2027)** – *Collaborative Inference and Learning between Edge SLMs and Cloud LLMs: A Survey of Algorithms, Execution, and Open Challenges*

* **Zhou et al. (2024)** – *Cognitive Personalized Search Integrating Large Language Models with an Efficient Memory Mechanism (CoPS)*

## 🔑 Keywords

`ADHD Assistive Technology` · `Executive Functions` · `Adaptive Task Decomposition` · `Zero-Friction Capture` · `Dynamic Calendar Scheduling` · `Hybrid Local-Cloud LLM` · `Cognitive Load Reduction`

## 👥 Project Team (Capstone Project – Phase A)

* **Developers:** Tom Kuperman, Tehila BD

* **Advisors:** Dr. Elena Kramer, Dr. Dan Lemberg

* **Institution:** Braude College of Engineering – Software Engineering Department
