# Spacezilla

A desktop application built for space communication to simplify **CFDP** file operations over Delay-Tolerant Networks.

> **Note:** This is an academic software engineering project built upon [NASA's ION-DTN & PyION].

## Overview & Architecture
Spacezilla turns complex command-line space networking into a simple desktop app using three main layers:
* **Frontend (PySide6):** A desktop interface where users configure node settings, pick files, manage contacts, and monitor live transfer progress.
* **Dockerized ION Node:** An isolated container that automatically builds an `ionstart.rc` config file at launch to run NASA's **ION** space-networking engine and `ion_server.py`.
* **PyION, CFDP & DTN:** **PyION** translates GUI actions into commands for ION. **CFDP** then slices outgoing files into smaller packets (PDUs) with integrity checks, while **DTN** wraps those packets into bundles that are stored and forwarded once a connection is active.


## Prerequisites
* **Docker Desktop** (or Docker Engine)
* **Python 3.9+**

## Setup & Installation
1. **Clone the repository:**
   ```bash
   git clone <repository-url>
   cd spacezilla
   ```
2. **Build the ION/PyION Docker image:**
   ```bash
   docker build -t spacezilla-ion .
   ```
3. **Install host Python dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

## Usage
1. Install and start Docker, then launch Spacezilla (`python main.py`).
2. In the **Node Picker**, enter the node number, Entity ID, BP endpoint (e.g., `ipn:1.1`), and peer address (e.g., `<IP>:<port>`).
3. Wait for the container to start. The **Main Window** opens when the node is ready.
4. Add or select a contact as the destination.
5. Choose a file in the file explorer and click **Send**.
6. Watch the transfer queue (`Queued`, `Running`, `Completed`, `Failed`) and the status log. Use **Pause**, **Resume**, or **Cancel** as needed.
7. Close the window to shut down and remove the node container.

## Jira
https://calstatela-team-lmejv5q7.atlassian.net/jira/software/projects/SPAC/boards/67?filter=&groupBy=none

## Presentation
https://www.youtube.com/watch?v=nHtd3uF0AQk
