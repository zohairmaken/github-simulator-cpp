<div align="center">

# GitHub Simulator

**A C++ console application that models GitHub's core features using hand-built data structures.**

C++17 · Visual Studio · No external libraries

</div>

---

## 📌 Overview

This Data Structures & Algorithms project simulates the fundamental building blocks of GitHub — accounts, social connections, repositories, files, and commits — implemented from scratch in C++ with no external libraries. Every GitHub concept maps to a classical data structure, and all state is persisted to CSV files between sessions.

## 🧩 Data Structure → Feature Mapping

| GitHub Feature | Data Structure | Source |
|---|---|---|
| **Followers / Following** | Adjacency-list graph (`Vertex` + `FollowerNode`) | `Graph.h`, `Vertex.h` |
| **Sign-in / Accounts** | Hash table with chaining (`User`, linked buckets) | `Sighin.h` |
| **Repositories** | Binary Search Tree (sorted by repo name) | `repositorymanager.h` |
| **Files & Commits** | Singly linked lists with generated commit IDs | `File.h`, `Commit.h` |
| **Commit history** | Stack (LIFO, newest-first) | `repositorymanager.h` |

## ⚙️ Features

- **User accounts** — sign-up and sign-in with hashed credential lookup
- **Social graph** — follow, unfollow, and display a user's follower network
- **Repository management** — create private/public repos, search by name via BST
- **Forking** — deep-copies a repository's files and commit history
- **Commits** — auto-generated commit IDs with timestamps, pushed onto a history stack
- **Persistence** — `social_network.csv`, `UserINFO.csv`, and `repo.csv` survive restarts

## 🚀 Build & Run

**Visual Studio (Windows)**

```
Open Data_project.sln → Build (Ctrl+Shift+B) → Run (F5)
```

**Command line (MSVC)**

```powershell
cl /std:c++17 /EHsc main.cpp Graph.cpp Vertex.cpp Sighin.cpp
Data_project.exe
```

## 📂 Project Structure

```
.
├── Data_project.sln        # Visual Studio solution
├── main.cpp                # Entry point + ASCII splash
├── Graph.{h,cpp}           # Follow-network graph
├── Vertex.{h,cpp}          # Graph vertices & follower lists
├── Sighin.{h,cpp}          # Hash-table authentication
├── repositorymanager.h     # BST-backed repo manager (fork, commit, persist)
├── Commit.h / File.h       # Linked-list nodes
├── FollowerNode.h          # Follower linked-list node
├── constructors.h          # Node constructors
├── MAIN1.cpp               # Alternate/demo entry
└── *.csv                   # Persisted state
```

## 🧠 Concepts Demonstrated

Graphs and adjacency lists, hash tables, binary search trees, linked lists, stacks, deep-copy semantics for forking, and file-based persistence — the entire DSA curriculum applied to one coherent system.

---

<div align="center">
<sub>Built by <a href="https://github.com/zohairmaken">Zohair Maken</a> · DSA Course Project</sub>
</div>
