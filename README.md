# CLC-2026-Project-Proposal

#### Cloud Computing – Winter Term 2026

# Smart Workforce Management & Prediction Platform

## Team

- Fatemeh Aghaei
- Roman Iumatov

---

## 1. Goal of the Project

The goal of the **Smart Workforce Management & Prediction Platform** is to develop a **cloud-based platform** that helps companies analyze their workforce, predict potential employee turnover, and identify workforce-related risks.

The platform aims to support better workforce planning and decision-making through **data analytics, machine learning, and an interactive dashboard**.

## 2. Project Scope

We plan to develop a platform with the following features:

- **Employee Analytics:** Display employee statistics and department distributions.
- **Employee Attrition Prediction:** Predict the likelihood of employee turnover using Machine Learning.
- **Employee Satisfaction Analysis:** Analyze job satisfaction, work environment satisfaction, and work-life balance.
- **Career Development Analysis:** Analyze promotions, training, job roles, and career progression.
- **Workforce Insights:** Identify patterns and potential workforce-related risks based on employee data.
- **What-If Simulation:** Simulate changes in employee attributes and analyze how they affect the predicted attrition risk.
- **Interactive Dashboard:** Visualize workforce statistics, predictions, and analytical results.

### Dataset

We will use the publicly available **IBM HR Analytics Employee Attrition & Performance** dataset as the primary data source for this project.

The dataset contains employee-related information, including age, department, job role, salary, job satisfaction, work experience, and attrition status.

**Dataset Source:** [IBM HR Analytics Employee Attrition & Performance – Kaggle](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset)



### What Already Exists and What We Will Build

We will use existing technologies and frameworks such as **React, FastAPI, PostgreSQL, Scikit-learn, Docker, Kubernetes, Prometheus, Grafana, and GitHub Actions**.

Our team will develop the workforce management application, including its **interactive dashboard, backend API, database integration, data analytics, machine learning prediction model, and What-If simulation functionality**.

## 3. High-Level Cloud Architecture

The platform will consist of a **frontend, backend, database, and analytics components**.

The **React frontend** will communicate with the **FastAPI backend** through REST APIs. The backend will retrieve and process employee data stored in **PostgreSQL** and connect to the analytics and Machine Learning components. The results will be displayed in the dashboard.

The Machine Learning model will analyze employee information and predict potential attrition risk. The What-If Simulation component will allow users to change selected employee attributes and observe how the predicted risk changes.

The application components will be **containerized using Docker** and **deployed with Kubernetes**. **Prometheus and Grafana** will be used to monitor application performance.

### Architecture Diagram

```mermaid
flowchart TD
    A[User / Manager] --> B[React Dashboard]
    B --> C[FastAPI Backend]
    C --> D[(PostgreSQL Database)]
    C --> E[Employee Analytics]
    C --> F[Machine Learning Model]
    F --> G[Attrition Prediction]
    C --> H[What-If Simulation]
    E --> C
    G --> C
    H --> C
    C --> B
    C --> I[Prometheus]
    I --> J[Grafana]
    K[Docker Containers] --> L[Kubernetes]
    B -. deployed in .-> L
    C -. deployed in .-> L
```

## 4. Relation to Cloud Computing

The project demonstrates several **Cloud Computing concepts**:

- **Docker:** Containerization of application components.
- **Kubernetes:** Container orchestration and deployment.
- **Scalability:** Possibility to scale application components based on demand.
- **Database Management:** Centralized storage and access to employee data using PostgreSQL.
- **Monitoring:** Prometheus and Grafana for monitoring application performance.
- **CI/CD:** GitHub Actions for automated testing and deployment workflows.

These technologies will help us **deploy, manage, monitor, and scale** the application in a cloud environment.

## 5. Milestones

| Milestone | Description | Internal Deadline |
|:---:|---|:---:|
| 1 | Project proposal submission and architecture design | 14.12.2026 |
| 2 | Proposal acceptance | 22.12.2026 |
| 3 | HR dataset preparation and PostgreSQL database setup | 31.12.2026 |
| 4 | Machine Learning model and employee analytics development | 07.01.2027 |
| 5 | Frontend and dashboard implementation | 12.01.2027 |
| 6 | What-If Simulation and application integration | 15.01.2027 |
| 7 | Application testing, Docker and Kubernetes deployment | 19.01.2027 |
| 8 | Monitoring setup and project documentation | 22.01.2027 |
| 9 | Final presentation and live demo preparation | 25.01.2027 |

## 6. Distribution of Work and Responsibilities

| Team Member | Responsibilities |
|---|---|
| **Fatemeh Aghaei** | Frontend development, dashboard design, data visualization, Machine Learning model, and employee analytics |
| **Roman Iumatov** | Backend development, REST APIs, PostgreSQL database setup, data management, and backend integration |
| **Both** | What-If Simulation, system integration, Docker, Kubernetes, cloud deployment, monitoring, testing, and documentation |
