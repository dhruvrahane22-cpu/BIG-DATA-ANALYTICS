# MDS571A – Big Data Analytics Lab Assignments (Units 1–3)

![Hadoop](https://img.shields.io/badge/Apache%20Hadoop-3.x-yellow?logo=apachehadoop&logoColor=black)
![Environment](https://img.shields.io/badge/Environment-Ubuntu%20WSL2-E95420?logo=ubuntu&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-MapReduce-007396?logo=openjdk&logoColor=white)

A complete collection of ten hands-on Big Data Analytics lab reports completed for **MDS571A – Big Data Analytics** (MSc Data Science, AY 2025–2026) at **Christ University, Pune (Lavasa)**. All exercises were executed on an Ubuntu Linux (WSL2) terminal running **Apache Hadoop 3.x** in pseudo-distributed mode with HDFS, YARN, Java MapReduce, and Hadoop Streaming.

---

## Lab Environment & Tech Stack

* **OS & Shell:** Ubuntu Linux (WSL2 on Windows), Bash, Unix Pipelines (`awk`, `grep`, `cut`, `sort`, `uniq`, `diff`, `dd`, `xxd`)
* **Distributed Framework:** Apache Hadoop 3.x (Pseudo-Distributed Mode — NameNode, DataNode, SecondaryNameNode, ResourceManager, NodeManager)
* **Programming & Processing:** Java (`WordCount`, Hadoop `FileSystem` API), Python 3 (Hadoop Streaming Mappers/Reducers)
* **Monitoring & Utilities:** HDFS Web UI (`:9870`), YARN ResourceManager Web UI (`:8088`), `hdfs fsck`, `hdfs dfsadmin`, `hadoop distcp`, `yarn logs`

---

## Assignment Index

Each report includes verified terminal screenshots with timestamps, configuration outputs, Web UI views, and analytical responses to the conceptual questions.

### Unit 1 – Introduction to Big Data & Linux Foundations

| # | Topic | Key Tools & Concepts | CO | Report |
| :-: | :--- | :--- | :-: | :--- |
| **A1** | Linux Command-Line Toolkit for Big Data | `grep`, `cut`, `sort`, `uniq`, `awk`, `chmod`, process monitoring | CO1 | [MDS571A_A1_25122017_DhruvaRahane.docx](./MDS571A_A1_25122017_DhruvaRahane.docx) |
| **A2** | Installing & Configuring Hadoop (Pseudo-Distributed Mode) | Passwordless SSH, XML configs, NameNode format, `start-dfs.sh`, `jps`, Web UIs | CO1, CO2 | [MDS571A_A2_25122017_DhruvaRahane.docx](./MDS571A_A2_25122017_DhruvaRahane.docx) |
| **A3** | Case Study – Identifying Data Characteristics (4Vs) | Structured/Semi-structured/Unstructured data, `stat`, `watch`, veracity checks | CO1 | [MDS571A_A3_25122017_DhruvaRahane.docx](./MDS571A_A3_25122017_DhruvaRahane.docx) |

### Unit 2 – Big Data Architecture & HDFS Internals

| # | Topic | Key Tools & Concepts | CO | Report |
| :-: | :--- | :--- | :-: | :--- |
| **A4** | HDFS Shell Commands | `hdfs dfs` (`put`, `getmerge`, `appendToFile`, `setrep`, `checksum`, `.Trash`) | CO2, CO3 | [MDS571A_A4_25122017_DhruvaRahane.docx](./MDS571A_A4_25122017_DhruvaRahane.docx) |
| **A5** | Inside HDFS – Blocks, Replication & Master-Slave Design | 300 MB block splitting (128 MB vs 64 MB), `fsck`, `dfsadmin`, `fsimage`/`edits` | CO2 | [MDS571A_A5_25122017_DhruvaRahane.docx](./MDS571A_A5_25122017_DhruvaRahane.docx) |
| **A6** | Moving Local Files Into and Out of HDFS | `put -f`, `moveFromLocal`, `md5sum` integrity checks, quotas, Java `FileSystem` API | CO2, CO3 | [MDS571A_A6_25122017_DhruvaRahane.docx](./MDS571A_A6_25122017_DhruvaRahane.docx) |
| **A7** | Data Streams, File Types, DistCp & YARN | Streaming `put -`, `gzip`/`bzip2`, `xxd` magic headers, `hadoop distcp`, `yarn` CLI | CO2, CO3 | [MDS571A_A7_25122017_DhruvaRahane.docx](./MDS571A_A7_25122017_DhruvaRahane.docx) |

### Unit 3 – Parallel Processing with MapReduce

| # | Topic | Key Tools & Concepts | CO | Report |
| :-: | :--- | :--- | :-: | :--- |
| **A8** | Running & Writing MapReduce WordCount | Built-in JAR, multi-reducer partitioning, custom Java `WordCount.java`, case-insensitivity | CO3 | [MDS571A_A8_25122017_DhruvaRahane.docx](./MDS571A_A8_25122017_DhruvaRahane.docx) |
| **A9** | MapReduce with Hadoop Streaming, Testing & Failure Handling | Python `mapper.py`/`reducer.py`, local Unix pipe test, `reduces=0`, `yarn logs`, `-kill`, custom counters | CO3 | [MDS571A_A9_25122017_DhruvaRahane.docx](./MDS571A_A9_25122017_DhruvaRahane.docx) |
| **A10** | Analysing a Large Dataset – Linux vs. Hadoop | 1M-row synthetic dataset (~21 MB), store revenue, top products, map-only DQ, `awk` vs Hadoop benchmark | CO1, CO3 | [MDS571A_A10_25122017_DhruvaRahane.docx](./MDS571A_A10_25122017_DhruvaRahane.docx) |

---

## Key Highlights

* **End-to-End Cluster Setup:** Configured single-node pseudo-distributed HDFS and YARN from scratch with passwordless SSH, custom XML properties, and live Web UI verification.
* **Storage & Fault-Tolerance Analysis:** Demonstrated physical block splitting (128 MB vs. 64 MB), replication mechanics, namespace/space quotas, and compressed stream ingestion (`gzip`, `bzip2`) with `distcp`.
* **Java & Python MapReduce Engineering:** Compiled custom Java MapReduce JARs, built executable Python Streaming jobs validated locally via Unix pipes, simulated task retries/failures (`mapreduce.map.maxattempts=2`), killed live YARN jobs, and emitted custom `stderr` counters.
* **Performance Benchmarking:** Compared single-machine Linux `awk` against distributed Hadoop Streaming on a 1,000,000-row dataset (plus 10× scaling analysis) to evaluate JVM/YARN startup overhead versus horizontal parallelism.

---

## Repository Structure

```text
.
├── README.md
├── MDS571A_A1_25122017_DhruvaRahane.docx
├── MDS571A_A2_25122017_DhruvaRahane.docx
├── MDS571A_A3_25122017_DhruvaRahane.docx
├── MDS571A_A4_25122017_DhruvaRahane.docx
├── MDS571A_A5_25122017_DhruvaRahane.docx
├── MDS571A_A6_25122017_DhruvaRahane.docx
├── MDS571A_A7_25122017_DhruvaRahane.docx
├── MDS571A_A8_25122017_DhruvaRahane.docx
├── MDS571A_A9_25122017_DhruvaRahane.docx
└── MDS571A_A10_25122017_DhruvaRahane.docx
```

---

## Author

* **Name:** Dhruva Rahane
* **Roll No:** 25122017
* **Program:** MSc Data Science (2025–2027), Christ University, Pune (Lavasa)
* **Course:** MDS571A – Big Data Analytics
