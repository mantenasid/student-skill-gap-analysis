Student Outcome Prediction & Skill-Gap Analysis
Overview
This repository documents a data-driven analytical framework developed to identify student skill gaps and assess placement readiness using academic and extracurricular indicators. The work focuses on interpretable analysis and decision support, rather than black-box prediction.
The framework was validated through a peer-reviewed publication at IEEE ICCCNT.
Problem Statement
Traditional placement preparation methods rely heavily on academic scores and late-stage training, often missing specific technical and communication skill deficiencies. This project aims to detect skill gaps early and support targeted interventions that improve employability outcomes.
Data Description
The analysis was conducted on structured student-level data, including:
CGPA and backlog information
Internship participation
Competition and extracurricular involvement
Self-assessed technical and communication skill ratings (ordinal scale)
Course and category metadata
Methodology (High-Level)
Cleaned and preprocessed raw student data for consistency
Applied normalization to numerical features while preserving ordinal handling for skill ratings
Used threshold-based classification to categorize students by severity of skill gaps
Performed exploratory and correlation analysis to identify actionable patterns
The emphasis was on transparent logic and interpretability, aligned with real-world institutional decision-making.
Key Insights
Academic performance alone is not a strong indicator of employability readiness
Internship experience is associated with reduced technical skill gaps
Skill deficiencies vary across courses and require targeted interventions
Outcome
The framework enables institutions to:
Identify at-risk students early
Design focused skill development programs
Improve placement planning using data-driven insights
Publication
Identifying Gaps in Students’ Skills to Improve Placement Using Threshold-Based Classification
IEEE ICCCNT (Peer-Reviewed)
Notes
This repository focuses on methodology, analytical reasoning, and outcomes.
Source code is not included, as the work was conducted in an academic research setting.
