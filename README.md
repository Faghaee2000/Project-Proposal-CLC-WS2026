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
- **What-If Simulation:** Simulate changes in selected employee attributes and analyze how they affect the model's predicted attrition risk.
- **Interactive Dashboard:** Visualize workforce statistics, predictions, and analytical results.

### Dataset

We will use the publicly available **IBM HR Analytics Employee Attrition & Performance** dataset as the primary data source for this project.

The dataset contains employee-related information, including age, department, job role, salary, job satisfaction, work experience, and attrition status. The dataset consists of fictional employee records created by IBM data scientists.

**Dataset Source:** [IBM HR Analytics Employee Attrition & Performance – Kaggle](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset)


### What Already Exists and What We Will Build

We will use existing technologies and frameworks such as **React, FastAPI, PostgreSQL, Scikit-learn, Docker, Kubernetes, Prometheus, Grafana, and GitHub Actions**.

Our team will develop the workforce management application, including its **interactive dashboard, backend API, database integration, data analytics, machine learning prediction model, and What-If simulation functionality**.

## 3. High-Level Cloud Architecture

The platform will follow a **cloud-based architecture** consisting of a frontend, backend, database, analytics components, and monitoring services.

Users will access the application through a web browser. The **React frontend** will communicate with the **FastAPI backend** through secure HTTPS-based REST API requests.

The backend will retrieve employee data from **PostgreSQL** and coordinate the application's main functionalities:

- The **Employee Analytics** component will process employee data and generate workforce statistics.
- The **Machine Learning Model**, developed using Scikit-learn, will predict employee attrition risk based on selected employee attributes.
- The **What-If Simulation** component will allow users to modify selected input attributes and observe how the model's predicted attrition risk changes.

The application components will be packaged into containers using **Docker** and deployed and managed through **Kubernetes** in a cloud environment.

For application monitoring, **Prometheus** will collect relevant application metrics, while **Grafana** will visualize these metrics through monitoring dashboards.

### Architecture Diagram

```mermaid
flowchart TD
    U[User / Manager] -->|HTTPS| FE[React Frontend]

    subgraph CLOUD["Cloud Environment"]
        subgraph K8S["Kubernetes Cluster"]
            FE
            BE[FastAPI Backend]
            ML[Machine Learning Model]
            AN[Employee Analytics]
            WF[What-If Simulation]

            BE --> ML
            BE --> AN
            BE --> WF
        end

        DB[(PostgreSQL Database)]
        BE <--> DB

        subgraph MON["Monitoring"]
            P[Prometheus]
            G[Grafana]
            P --> G
        end

        BE -. Application Metrics .-> P
    end
```

## 4. Relation to Cloud Computing

This project demonstrates several important **Cloud Computing concepts** through the deployment, management, and monitoring of a data-driven web application.

- **Docker – Containerization:** Package the frontend and backend application components into containers to ensure consistent execution across environments.
- **Kubernetes – Container Orchestration:** Deploy and manage application containers, services, and replicas within a Kubernetes cluster.
- **Scalability:** Demonstrate how application components, particularly the backend, can be scaled by increasing or decreasing the number of running replicas.
- **Database Management:** Use PostgreSQL as a centralized database for storing and accessing employee data.
- **Monitoring and Observability:** Use Prometheus to collect application metrics and Grafana to visualize system performance.
- **CI/CD:** Use GitHub Actions to automate testing and support the application build and deployment workflow.

By combining these technologies, the project demonstrates how a cloud-based application can be **deployed, managed, monitored, and scaled**.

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

---


