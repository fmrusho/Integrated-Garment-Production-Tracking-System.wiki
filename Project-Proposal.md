[Integrated Garment Production Tracking System_Proposal.pdf](https://github.com/user-attachments/files/21210365/Integrated.Garment.Production.Tracking.System_Proposal.pdf)

# Title: 
Integrated Garment Production Tracking System: RFID Attendance with Real-Time Dashboard Monitoring.

# Introduction
Bangladesh's ready-made garment (RMG) sector, which employs over 4 million people and accounts for more than 80% of the nation's exports, is the foundation of the economy. Nevertheless, operational inefficiencies still impede shop floor productivity in spite of this importance. A lot of factories continue to keep their attendance and production records on paper, which causes errors, delays, and a lack of real-time visibility. Supervisors spend up to 30% of their time manually recording attendance, a process that is susceptible to human error and time theft, including problems like buddy punching, according to the BGMEA 2023 industry review. Furthermore, production flaws are frequently reported hours after they happen, which delays remedial measures and adds to the 15% production loss attributed to delayed interventions.
The BGMEA Apparel Story (January–February 2024) highlighted the industry's continuous shift toward automation, digitization, and sustainable practices, building on this background. The 2024 report emphasized a strategic shift toward adopting digital tools, real-time monitoring systems, and Industry 4.0 readiness—highlighting the need for scalable, cost-effective innovations in workforce and production management—even though it did not specifically address RFID deployments.

As a result, this project suggests creating an Integrated Garment Production Tracking System that uses RFID technology to track attendance and a real-time digital dashboard to track efficiency, quality control, and production. The system, which is intended to be inexpensive, paperless, and mobile-friendly, uses RC522 USB RFID readers for employee check-ins and PHP, MySQL, Bootstrap 5, and Chart.js for web implementation. To guarantee accessibility for all user groups, it has bilingual (English/Bangla) support.

## The system aims to:
•	Automate attendance with 99.7% accuracy,

•	Digitize QC defect reporting based on A1–D8 codes to reduce defect resolution time by 25%,

•	Track SMV, OEE, and hourly output in real time to achieve a 15% improvement in efficiency,

•	And ensure high usability through a worker-friendly interface targeting a 90% user adoption rate.


Ultimately, this project aligns with the RMG sector’s vision of embracing cost-effective digital transformation without requiring full-scale ERP deployment. The system’s hybrid model—combining RFID with manual QC input—serves as a practical solution for factories seeking gradual, measurable improvements in productivity, transparency, and workforce accountability. 

# Background and Justification
Bangladesh's garment manufacturing sectors suffer from severe operational inefficiencies brought on by antiquated manual procedures. Supervisors spend almost 30% of their time manually recording attendance, which lowers productivity and increases the risk of payroll disputes and human error (BGMEA, 2023). Furthermore, the use of paper-based production logs slows down the identification of flaws, which frequently leads to up to 15% production loss from delayed corrections. Furthermore, process optimization and well-informed decision-making are hampered by the lack of real-time visibility into important efficiency metrics like Standard Minute Value (SMV) and Overall Equipment Effectiveness (OEE). These issues are addressed by the suggested Integrated Garment Production Tracking System, which includes a digital dashboard for real-time production tracking and RFID-based attendance monitoring. This solution eliminates buddy punching, streamlines payroll accuracy, and enables instant access to production data and defect analytics. Notably, the system is highly cost-effective, making it a practical alternative to costly enterprise resource planning (ERP) systems, particularly for small and medium-sized garment manufacturers.

## Current Challenges in Garment Manufacturing
•	Manual attendance tracking wastes 30% of supervisors' time (BGMEA 2023) and is prone to errors.

•	Paper-based production logs delay defect detection, causing 15% production loss due to late corrections.

•	No real-time visibility into efficiency metrics like SMV (Standard Minute Value) or OEE (Overall Equipment Effectiveness). Why This Solution?

•	RFID automates attendance, reducing payroll disputes and buddy punching.

•	Dashboard replaces paper logs, providing instant analytics on defects and output.

•	Cost-effective (under $200 per line) compared to expensive ERP systems.


# Aims and Objectives
## Primary Aim
Develop a low-cost, paperless, semi-automated tracking system to improve workforce management and production monitoring in garment factories.

# Methodology
System architecture design is the first step in the methodical process of developing the Integrated Garment Production Tracking System. PHP 8.2 and MySQL are used in the backend for effective data processing and storage, while Bootstrap 5 and Chart.js are used in the frontend to guarantee a responsive, mobile-friendly dashboard. Attendance data is recorded using RFID readers (RC522) that are USB-based. In order to understand operational needs, a requirements analysis was conducted at the beginning of the development process using user interviews and factory surveys. The system design process included making dashboard UI/UX mockups and a relational database schema that covered workers, production, and defects. During the implementation phase, a real-time production analytics dashboard, an intuitive QC defect logging interface, and an RFID-based attendance module were developed. Finally, the system was pilot tested over four weeks, during which performance and usability were benchmarked to validate its effectiveness.

## 4.1 System Architecture
•	Frontend: Bootstrap 5, Chart.js (Mobile-friendly dashboard)

•	Backend: PHP 8.2, MySQL (Data processing & storage)

•	Hardware: USB RFID readers (RC522) for attendance


## 4.2 Development Approach
1.	Requirements Analysis
o	Factory survey

o	User interviews


2.	System Design
o	Database schema (Workers, Production, Defects)

o	Dashboard UI/UX mockups


3.	Implementation
o	RFID attendance module

o	QC defect logging interface

o	Production analytics dashboard


4.	Testing & Evaluation
o	Pilot deployment (4 weeks)

o	Performance benchmarking


## Potential Barriers:
•	Worker resistance to new technology → Mitigation: Training sessions

•	Intermittent WiFi in factories → Offline data sync feature

# Expected Outcomes and Significance
It is anticipated that the project will result in a fully functional web-based dashboard that combines real-time production monitoring, quality control (QC) logging, and attendance tracking. The interface, which was created with mobility in mind, will be responsive and work with both laptops and tablets, allowing supervisors and floor managers to easily access data from anywhere in the factory. Comprehensive technical documentation, such as user manuals and API documentation, will be supplied in addition to the core system to facilitate system adoption, training, and future scalability. By offering real-time insights, this solution seeks to improve decision-making, decrease manual errors, and increase operational transparency—all of which will ultimately lead to more productivity and efficiency in clothing manufacturing operations.

## 5.1 Deliverables
✔ Web-based dashboard (Attendance, QC, Production)

✔ Mobile-responsive interface (Tablet/laptop compatible)

✔ Technical documentation (User manuals, API docs)

## 5.3 Academic & Industry Significance
•	First hybrid system (RFID + manual entry) for garment factories

•	Empirical validation of cost-effective Industry 4.0 solutions

•	Template for digital transformation in labor-intensive sectors


# References
[1]	BGMEA, Industry Overview & Efficiency Insights, Internal Report, 2023. [Online]. Available: https://bgmea.com.bd/page/newsletter/pdf/59#book/

[2]	BGMEA, Apparel Story – January–February 2024. [Online]. Available: https://bgmea.com.bd/page/newsletter/pdf/61#book/66

[3]	H. Tokola, C. Gröger, E. Järvenpää, and E. Niemi, “Designing manufacturing dashboards on the basis of a Key Performance Indicator survey,” Procedia CIRP, vol. 57, pp. 619–624, 2016, doi: 10.1016/j.procir.2016.11.107.

[4]	H.-n. Wang, Q.-q. He, Z. Zhang, T. Peng, and R.-z. Tang, “Framework of automated value stream mapping for lean production under the Industry 4.0 paradigm,” J. Zhejiang Univ. Sci. A, vol. 22, no. 5, pp. 329–344, May 2021, doi: 10.1631/jzus.A2000480.



