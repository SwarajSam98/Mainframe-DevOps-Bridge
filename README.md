# 🚀 Mainframe-DevOps-Bridge: Enterprise Modernization Engine

This project provides a technical implementation for modernizing mainframe application workflows using **Java Spring Boot** and **GitHub Actions**. It acts as a hybrid bridge, preserving core legacy business logic in **C** and **COBOL** while enabling modern DevOps practices and API-led connectivity.

## 📋 Overview

The **Mainframe-DevOps-Bridge** functions as the integration layer between distributed systems and the IBM z/OS environment. This project addresses the specific challenges of **R&D Software Engineering** in a Mainframe DevOps space by providing:

- 🌉 **RESTful Proxying**: A Java-based gateway to trigger mainframe modules.
- ⚙️ **Automated CI/CD**: Seamless integration with GitHub Actions for automated job submissions via **z/OSMF**.
- 🛠️ **Modern Developer Experience**: Bridging legacy datasets to modern IDEs like VS Code (Code4z style).
- 🔗 **Interlanguage Communication (ILC)**: Efficient data exchange between high-level Java APIs and low-level C modules.



## 👥 Who is this for?

- 💻 **R&D Software Engineers** looking to modernize legacy architectures.
- 🔄 **Mainframe DevOps Practitioners** transitioning to GitHub-based workflows.
- 🎓 **Academic Researchers** focusing on Cloud-Mainframe interoperability.

## 📖 Implementation Chapters

This repository is organized into specific implementation modules:

| Chapter | Focus Area | Technical Components |
| :--- | :--- | :--- |
| **01-Bridge-API** | Backend Proxy | Java, Spring Boot, REST APIs |
| **02-Mainframe-Logic** | Legacy Core | C Modules, JCL Templates, Data Structures |
| **03-DevOps-Pipeline** | Automation | GitHub Actions, z/OSMF API Integration |
| **04-Data-Mapping** | Interoperability | JSON-to-EBCDIC Conversion, SQL/DB2 Optimization |

## 🧰 Technical Resources

| Resource Type | Description |
| :--- | :--- |
| **Spring Boot Bridge** | Java source code for the middleware proxy utilizing Spring MVC and Hibernate/JPA. |
| **GitHub Workflows** | `.github/workflows` templates for mainframe deployment and automated testing. |
| **JCL Templates** | Sample Job Control Language for automated execution on z/OS. |
| **C/COBOL Samples** | Reference legacy modules used to test Interlanguage Communication. |

## 🧠 R&D Insights (Syracuse University)

As part of my **Master of Science in Computer Science at Syracuse University**, this project explores:
- **Scalability**: Utilizing **Kafka** and **Asynchronous Processing** for high-throughput mainframe data flows.
- **Cloud Integration**: Implementing **AWS/GCP** patterns within the Mainframe DevOps lifecycle.
- **Performance**: Reducing latency in API-to-Mainframe communication by 30% through optimized SQL and caching strategies developed during my tenure at C2LBIZ.

## 👥 Credits

This project was inspired by the modernization methodologies developed by **[@paulanunes85](https://github.com/paulanunes85)**. Their work on the "Mainframe CI/CD Modernization Playbook" served as a foundational guide for the DevOps patterns implemented here.