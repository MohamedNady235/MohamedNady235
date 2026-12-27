# Mohamed Nady Mousa

Computer Science and Artificial Intelligence student, third year, graduating 2028. I work on data analysis and machine learning projects: cleaning and exploring a dataset, training and evaluating models, and writing up the results.

- Portfolio: [mohamednady235.github.io](https://mohamednady235.github.io/)
- LinkedIn: [mohamed-nady-36449b381](https://www.linkedin.com/in/mohamed-nady-36449b381/)
- GitHub: [@MohamedNady235](https://github.com/MohamedNady235)

## About

Third-year Computer Science and Artificial Intelligence student at Beni Suef National University, expected to graduate in 2028.

Most of my work so far is end-to-end data projects: taking a raw dataset, cleaning and preparing it, building and comparing models, then documenting what the numbers actually say, including where the model fails. Each repository below has its report.

Currently going deeper into big data processing with PySpark and into dashboarding with Power BI.

## Skills

**Programming:** Python, SQL, C++, Java

**Data analysis:** pandas, NumPy, Matplotlib, scikit-learn, Excel, Power Query

**Big data:** PySpark (RDD, DataFrame, Spark SQL), Spark MLlib

**Other:** Microsoft SQL Server, Power BI, HTML and CSS, Git and GitHub, Cisco Packet Tracer

## Projects

### [Online Retail II Customer Analytics](https://github.com/MohamedNady235/Online-Retail-II-Customer-Analytics)

Big data project on 1.07M transactions from a UK online gift retailer, in PySpark across seven stages: dataset selection, a cleaning funnel from 1,067,371 rows down to 775,543, RDD transformations, DataFrame analysis, Spark SQL, and a repeat-purchase model. Gradient-boosted trees reached 0.864 ROC-AUC on the hold-out and 0.773 on 3-fold cross-validation, and the README says plainly that the hold-out is the optimistic of the two. Customers are segmented twice, with SQL RFM (1,576 champions carrying about 70% of revenue) and with KMeans, so the two views can be compared.

`PySpark` `Spark SQL` `Spark MLlib` `scikit-learn`

### [Portuguese Student Performance Prediction](https://github.com/MohamedNady235/Portuguese-Student-Performance)

Data mining on 374 student records to flag students at risk of failing. Previous and final grades (G1-G3) are removed from the inputs to avoid leakage, and five classifiers are compared with 5-fold cross-validation. Logistic regression performed best: CV macro F1 0.606, test ROC-AUC 0.841, and 83% recall on the failing class, which is the class that matters here because the dataset is imbalanced at 344 pass against 30 fail. The repository includes permutation importance, ROC curves, a decision-threshold trade-off analysis and the project presentation.

`Python` `scikit-learn` `pandas` `Matplotlib`

### [Adidas US Sales Analysis](https://github.com/MohamedNady235/Adidas-US-Sales-Analysis)

Analysis of 9,644 US sales records, about $899.9M in total sales, using PySpark. The notebooks cover cleaning, RDD transformations, DataFrame aggregation, Spark SQL queries with window functions and ranking, and regression in Spark MLlib. Full written report included.

`PySpark` `Spark SQL` `Spark MLlib` `pandas`

### [Pharmacy Management Database](https://github.com/MohamedNady235/Pharmacy-Database-Project)

A ten-table T-SQL database for a pharmacy chain in SQL Server, rebuilt from a starting script that would not have held up in real use: orders split into a header and lines, the unit price copied onto each line so an old order keeps the price it was sold at, stock constraints added, and order totals moved into a view. Ships with an ERD, sample data, 60+ practice queries, 9 views and 12 stored procedures.

`T-SQL` `SQL Server` `Database design`

### [Water Jug Problem Solver](https://github.com/MohamedNady235/Water-Jug-Problem-Solver)

Water jug solver implementing Breadth-First Search, Depth-First Search, Iterative Deepening and Uniform Cost Search, with a Tkinter interface, water animation and a comparison of the four algorithms on expanded nodes, execution time, solution length and cost.

`Python` `AI search` `Tkinter`

### [CPU Scheduling Simulator](https://github.com/MohamedNady235/CPU-Scheduling-Simulator)

First Come First Served scheduler in Python with a Tkinter interface and a Gantt chart. Reports completion, turnaround and waiting time per process, plus the averages and any CPU idle time.

`Python` `Operating Systems` `Tkinter`

### [FCAI Campus Network](https://github.com/MohamedNady235/FCAI-Network-Project)

Cisco Packet Tracer design for a faculty campus and its head office: one /24 split into eight VLANs with FLSM subnetting, DHCP from a dedicated server and from the HQ router, DNS, EIGRP between the two sites, inter-VLAN routing through multilayer switch SVIs and router-on-a-stick, and SSH for remote management. The seven-page report and the topology diagram are in the repository.

`Cisco Packet Tracer` `VLAN` `EIGRP`

## Also on GitHub

- [**MISUO Sales Dashboard**](https://github.com/MohamedNady235/Misuo) — Excel analysis of a furniture retailer's orders: cleaned and reshaped table, pivot tables, and a one-page dashboard with KPI cards, charts and slicers.
- [**Shajarat Al-Durr Restaurant**](https://github.com/MohamedNady235/projectShajarat-Al-Durr-Restaurant) — Django website for a restaurant with menu browsing, online ordering, table reservations and a contact form, in an Arabic RTL interface.
- [**Introduction to AI**](https://github.com/MohamedNady235/Introduction-To-AI) — lab notebooks on intelligent agents and uninformed search (BFS and DFS), with step-by-step visualisations.

## Learning

- Digital Marketing, 120-hour summer training completed at 95%, NTI / ITIDA
- Artificial Intelligence, Big Data Analytics, Algorithms and Problem Solving, Cloud Computing and Computer Networks (university coursework)

## Contact

LinkedIn is the fastest way to reach me: [Mohamed Nady Mousa](https://www.linkedin.com/in/mohamed-nady-36449b381/)

Portfolio and project write-ups: [mohamednady235.github.io](https://mohamednady235.github.io/)
