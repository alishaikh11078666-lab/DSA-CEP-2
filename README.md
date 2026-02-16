# DSA Complex Engineering Problem 2

**Course:** Data Structures & Algorithms  
**Author:** Abdul Qadeer 
**Institution:** DHA Suffa University  
**Language:** Python 3.x  

## 📌 Project Overview
This project is an optimized **Hospital Management System (HMS)** designed to process, store, and retrieve patient medical records efficiently. It reads patient data from a CSV file and organizes it using multiple advanced data structures to simulate real-world hospital operations, such as O(1) patient lookups and priority-based emergency triage.

## ⚙️ Algorithms & Data Structures Used
This system implements four core data structures to handle different aspects of patient management:

### 1. Hash Table (Patient Registry)
* **Purpose:** Acts as the primary database for fast patient lookups.
* **Implementation:** Uses a Python dictionary mapping `Patient_ID` to their demographic data, condition, and medical history. Provides **O(1)** average time complexity for searching.

### 2. Min-Heap Priority Queue (Emergency Triage)
* **Purpose:** Ensures patients with life-threatening conditions (e.g., Heart Disease, Stroke) are treated before less critical ones.

* **Implementation:** Uses Python's `heapq`. Patients are pushed into the queue with a severity score (1 being the highest priority). The `handle_emergency()` function always pops the most critical patient in **O(log N)** time.

### 3. Binary Search Tree (Appointment Scheduling)
* **Purpose:** Organizes patient IDs for sorted scheduling.
* **Implementation:** A custom iteratively-inserted BST (`AppointmentBST`). Iterative insertion was chosen specifically to prevent `RecursionError` when processing large or pre-sorted datasets.

### 4. Singly Linked List (Medical History)
* **Purpose:** Stores a chronological log of a patient's procedures and outcomes.
* **Implementation:** Each patient in the Hash Table has their own `HistoryLinkedList`. New records are inserted at the head, ensuring an **O(1)** time complexity for adding recent medical history.

## 📊 Complexity Analysis

Let **N** be the total number of patients processed from the dataset.

| Operation | Component Used | Time Complexity (Avg) | Time Complexity (Worst) | Space Complexity |
| :--- | :--- | :---: | :---: | :---: |
| **Add Medical Record** | Linked List | `O(1)` | `O(1)` | `O(M)` per patient* |
| **Schedule Appointment** | Binary Search Tree | `O(log N)` | `O(N)` (Unbalanced)| `O(N)` |
| **Register Patient** | Hash Table | `O(1)` | `O(N)` | `O(N)` |
| **Lookup Patient** | Hash Table | `O(1)` | `O(N)` | `O(1)` |
| **Queue Emergency** | Min-Heap | `O(log N)` | `O(log N)` | `O(N)` |
| **Call Emergency** | Min-Heap | `O(log N)` | `O(log N)` | `O(1)` |

> **Note:** *M represents the number of historical procedures for a single patient.*

## 🚀 How to Run

### 1. Prerequisites
You will need Python installed on your system along with the `pandas` library for reading the CSV data.
```bash
pip install pandas
