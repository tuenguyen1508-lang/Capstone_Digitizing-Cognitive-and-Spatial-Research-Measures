# Digitizing Cognitive and Spatial Research Measures

A secure and scalable web-based assessment platform developed for the Centre for Advanced Studies in Education (CASE) at the University of Canberra to digitise cognitive and spatial reasoning assessments. The system modernises traditional paper-based testing through automated scoring, live data capture, and cloud deployment on AWS.

---

## Project Overview

Traditional cognitive and spatial assessments were previously conducted using paper-based methods, resulting in manual scoring, operational inefficiencies, and scalability limitations. Existing survey platforms such as Qualtrics lacked support for specialised spatial reasoning tasks and geometric interaction requirements.

This project delivers a dedicated digital platform that improves:
- Research efficiency
- Data accuracy
- Scalability
- Participant experience
- Automated scoring and data export

---

## Key Features

- Automated spatial scoring with angle deviation calculation
- Researcher dashboard for survey creation and distribution
- Participant-friendly assessment interface
- Practice mode and consent workflow
- Live-save backend infrastructure
- Consolidated CSV export for analysis
- Role-based access control (RBAC)
- Cloud deployment on AWS
- PC and tablet support

---

## Tech Stack

### Frontend
- HTML
- CSS
- JavaScript

### Backend
- FastAPI (Python)

### Infrastructure & Deployment
- AWS Cloud
- Docker
- CloudFormation
- Cloudflare R2

### Security
- JWT Authentication
- Bcrypt Password Hashing
- Role-Based Access Control (RBAC)

<img width="1166" height="942" alt="image" src="https://github.com/user-attachments/assets/0d84d990-974a-401f-8415-113fbe26e840" />

---

## System Workflow

<img width="2394" height="96" alt="AdobeExpressPhotos_c2715d1f775d44398c5f9ad534ac21ad_CopyEdited" src="https://github.com/user-attachments/assets/224c10cd-3d6e-4f94-a8dc-e8230cf15b1a" />


### Researcher Workflow
1. Login to researcher dashboard
2. Create and configure surveys
3. Distribute anonymous survey links
4. Monitor participant responses
5. Export consolidated CSV datasets

<img width="1172" height="1060" alt="image" src="https://github.com/user-attachments/assets/b4b40698-2e8b-4b0e-a2f4-961353f7f0ff" />

### Participant Workflow
1. Submit consent form
2. Enter participant details
3. Complete practice tasks
4. Finish cognitive/spatial/text-entry assessments
5. Submit responses for automated scoring for spatial assessments and storage

<img width="1592" height="1060" alt="image" src="https://github.com/user-attachments/assets/21738515-edd6-47d8-8758-51cbbe2aafa0" />

---

## Core Functionalities

- Spatial orientation assessments
- Mental rotation tasks
- MCQ and text-entry question support
- Configurable timers per question block
- Survey duplication functionality
- Multiple participant attempt tracking
- Single-row CSV export structure
- Automated angle deviation scoring

---

## Project Outcomes

- Successfully digitised cognitive and spatial assessments
- Reduced manual data handling and scoring workload
- Achieved accurate automated scoring validation
- Integrated frontend, backend, and database systems
- Enabled concurrent multi-user access
- Delivered a fully functional AWS-hosted MVP

---

## Security & Ethical Considerations

- Role-based access control for researchers and participants
- Informed consent integrated into assessment workflow
- Anonymised survey links to protect participant privacy
- Automated scoring to improve data integrity and reduce human error
- Secure authentication using bcrypt hashing

### Future Recommendations
- HTTPS encryption
- Audit logging
- University SSO integration
- WCAG accessibility compliance

---

## Future Improvements

- HTTPS support
- Audit logging implementation
- UC SSO integration
- Accessibility enhancements (WCAG compliance)
- Advanced analytics and reporting
- Larger-scale cloud scalability testing

<img width="1852" height="798" alt="AdobeExpressPhotos_7b6193f8c589433fb1d0ab8b188cad16_CopyEdited" src="https://github.com/user-attachments/assets/d0a1757d-cd38-4ee9-9c12-a82bb7d67da1" />

---

## Team Contributions

| Team Member | Contributions |
|---|---|
| Manh Khiem Quach | Back-end development, testing |
| Minnie Nguyen (Sub-Leader) | Front-end/back-end development, testing, UX/UI design |
| Tuong Huy Nguyen | Front-end development, testing |
| Darshan Sharma Phuyal (Sub-Leader) | Front-end/back-end development, testing |
| Tong Minh Quan | Front-end development, testing, UX/UI design |

---

## UI

# Researcher View
- Home Page
<img width="2876" height="908" alt="image" src="https://github.com/user-attachments/assets/33d2c233-e7bd-4c15-a3e4-dbc425d6d981" />

- Survey Builder
<img width="2840" height="1470" alt="image" src="https://github.com/user-attachments/assets/ad25b56b-b4ad-48ca-9ebd-2b9e66592491" />
<img width="2814" height="624" alt="image" src="https://github.com/user-attachments/assets/8bda7165-6dbc-480b-b2ed-0b2f209eb475" />

- Survey Distribution
<img width="2874" height="732" alt="image" src="https://github.com/user-attachments/assets/95d35737-55ce-44e3-902e-4be95adfd65a" />

- Data & Analysis Page
<img width="2404" height="620" alt="image" src="https://github.com/user-attachments/assets/f87cbdfc-50db-4906-8e4c-3e4d025dbe93" />

# Participant View
- Consent Form
<img width="1326" height="782" alt="image" src="https://github.com/user-attachments/assets/ac49ad0e-98e5-4e5f-9cf7-0058c69904fb" />

- Participant Entering Personal Information
<img width="1220" height="1422" alt="image" src="https://github.com/user-attachments/assets/dccf19b3-ac64-44f3-97d7-14325c0b2b94" />

- Spatial Orientation Tasks
<img width="1826" height="1502" alt="image" src="https://github.com/user-attachments/assets/d4552cf0-07c8-4e01-8ad7-f7e2cb0d7593" />
<img width="1830" height="1458" alt="image" src="https://github.com/user-attachments/assets/4577dbe4-a87d-482e-b8d4-5c0f8b714677" />

- Mental Rotation Tasks
<img width="1838" height="1272" alt="image" src="https://github.com/user-attachments/assets/5fc79998-f9e4-4dc6-966b-984bc6698c8c" />
<img width="1844" height="1264" alt="image" src="https://github.com/user-attachments/assets/7ace7a3a-979d-403c-a3a4-db3581caac45" />
<img width="1836" height="1264" alt="image" src="https://github.com/user-attachments/assets/9f5191b1-f751-4f5e-8cd1-51cdfd5bb251" />
<img width="1884" height="832" alt="image" src="https://github.com/user-attachments/assets/9e413dde-61e4-45d3-9a05-23b5b1d087c7" />
<img width="1852" height="1052" alt="image" src="https://github.com/user-attachments/assets/a68fb842-c1cc-4e2e-a46d-8a822de359a0" />

- Text-Entry Tasks
<img width="1850" height="1512" alt="image" src="https://github.com/user-attachments/assets/67d6fe15-4158-4521-a9ae-280636d0945b" />

- Submission
<img width="1186" height="698" alt="image" src="https://github.com/user-attachments/assets/8f408a43-379b-4a25-9636-9acc2e51ba62" />

# Demo CSV Exported Data Result
<img width="2840" height="134" alt="image" src="https://github.com/user-attachments/assets/f93e4e49-a529-4994-81e3-e88bf8e290ea" />

---

## Project Status

Completed and successfully deployed as a functional MVP for CASE research operations.

## Attachments
All frontend and backend code were included, along with instructions for local setup and a demonstration of the exported CSV data results.

---

## Acknowledgements

Developed in collaboration with the Centre for Advanced Studies in Education (CASE) at the University of Canberra as part of the ICT Project UG9785 Capstone Project. The website was successfully deployed on AWS, with access restricted to the project sponsors; however, the deployed demo link serves as proof that the system is fully functional: http://3.24.100.55:8001/admin_login.html?error=Could%20not%20validate%20credentials 
