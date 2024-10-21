SDV Training Program Overview
1. Onboard
E/E Architecture Deep Dive
Software Defined Vehicle (SDV) Fundamentals
This section covers the essential concepts of SDV, exploring how the automotive industry is transitioning from traditional hardware-focused designs to software-defined architectures.
Prerequisite: Automotive experience.
Topics Covered:
Evolution of Hardware Architecture: Understanding how vehicle architectures have progressed over time.
Distributed Architecture: Exploring architectures where functions are distributed across multiple modules.
Domain-Oriented Architecture: Examining the shift towards functionally grouped domains within vehicles.
Central Zonal Architecture: Insight into the newest trends where vehicle functions are centrally controlled by zonal controllers.
Vehicle Architecture Trends: Overview of current and future trends in automotive electrical and electronic architecture.
Operating System (Yocto Linux)
Prerequisite:
Basic knowledge of Linux/RTOS, familiarity with embedded boards, and an Ubuntu or Linux host PC for development.
Topics:
What is Yocto? Why Yocto?: Introduction to Yocto and its role in building custom embedded Linux distributions.
Yocto Basics: Overview of Yocto layers, recipes, and build process.
Yocto Image: Understanding the components of a Yocto image and its applications in embedded systems.
Recipe Example: How to write a basic recipe for building C code within Yocto.
Kernel Module Development: Introduction to writing and compiling a new Linux kernel module using Yocto.
Middleware
Overview:
Explanation of middleware in the SDV context, focusing on the software layer that enables communication between applications and vehicle hardware.
Benefits of Middleware:
How middleware simplifies integration, promotes scalability, and supports various communication protocols across vehicle domains.
Embedded System
Basic Embedded Architecture:
Overview of how embedded systems operate, focusing on the architecture's different layers.
Difference between Embedded Systems vs AUTOSAR Systems:
Understanding the key distinctions between standard embedded systems and those using AUTOSAR, the global standard for automotive software.
Cloud
Overview of Cloud Integration:
Insight into the growing role of cloud technology in SDV, focusing on data management, telematics, and remote diagnostics.
Topics:
Cloud Services for SDV: Overview of cloud-based services used in SDV development.
Security and Scalability: Best practices for securing cloud-connected vehicles and optimizing cloud services for large-scale deployment.
Real-Time Data Processing: Using cloud platforms for real-time analytics and decision-making.
Hybrid and Multi-Cloud Strategies: Understanding the advantages of combining multiple cloud services for redundancy and flexibility.
CI/CD Usage
Overview:
Continuous Integration (CI) and Continuous Deployment (CD) are crucial for the rapid development of SDV software. This section covers their significance and implementation.
Topics:
Automated Testing: Leveraging automated tools to ensure the reliability of vehicle software updates.
Configuration Management: Best practices for managing configurations in a multi-developer environment.
Security in CI/CD Pipelines: Securing the software development lifecycle in SDV through automated security checks and robust version control practices.
OTA/FOTA Environment
Overview:
Over-the-air (OTA) and firmware-over-the-air (FOTA) updates are essential for modern vehicles. This section explains their importance and the various approaches used.
Topics:
OTA vs FOTA: Differences between software and firmware updates.
Architecture and Market Analysis: Exploring global trends in OTA updates.
Cloud Providers: How cloud platforms (AWS, Azure, IBM) support OTA services.
Fail-Safe Strategies: Ensuring vehicle safety during updates through techniques like dual banking.
Microservices Architectures
Overview:
Microservices architecture, where each function runs as a separate service, is increasingly adopted in SDV. This section explores its benefits over traditional monolithic architectures.
Topics:
Service Resilience and Fault Tolerance: Designing systems that recover gracefully from service failures.
Service Discovery and Load Balancing: Mechanisms to efficiently manage microservices in a dynamic environment.
Service-Oriented Approach
Overview:
Service-Oriented Architecture (SOA) in SDV provides flexibility through the use of services and microservices for various vehicle functions.
Topics:
REST vs SOAP: A comparison of web service protocols used in SOA.
Service Lifecycle Management: Best practices for managing the lifecycle of SDV services.
Communication Protocols and Interfaces
Automotive Ethernet:
An introduction to Ethernet's growing role in vehicle networking.
UDS Over CAN/Ethernet:
Explanation of how the Unified Diagnostic Services (UDS) protocol is used for diagnostics and flashing over CAN and Ethernet networks.
Agile Development Methodologies
Overview:
This section discusses the Agile methodology's application to SDV development, including how teams transition to Agile and manage backlogs, epics, and user stories.
Topics:
Scrum Ceremonies: Key Scrum activities such as sprint planning, reviews, and retrospectives.
Introduction to SAFe Agile: Scaling Agile practices across large development teams.
Classic AUTOSAR
Overview:
Introduction to Classic AUTOSAR, covering its layered architecture and its relevance in the current automotive landscape.
Adaptive AUTOSAR
Overview:
Explains why the industry is shifting towards Adaptive AUTOSAR, including its advantages and drawbacks.
Topics:
Layer Overview: Detailing the various layers within Adaptive AUTOSAR.
Android Auto OS
Overview:
Introduction to Android Auto and RTOS, providing an example-based explanation of RTOS use in automotive systems.
Standards, Alliances, and Bodies for SDV
Overview:
Discusses the key standards, alliances, and regulatory bodies shaping the future of SDV. This section is developed based on client and trainer discussions.
2. Offboard
Virtual Workbench Setup
Overview:
Virtual workbench is a crucial tool in SDV development for simulating and testing vehicle systems in a controlled environment.
Topics:
Virtualization Platforms: Tools and platforms that enable the creation of virtual environments for testing SDV components.
CI/CD and Testing: How virtual environments integrate with CI/CD pipelines and testing frameworks to enable rapid iteration.
Setting up DevOps
Overview:
Discusses the requirements and setup processes for creating a DevOps environment specific to SDVs.
Topics:
Version Control: Best practices for Git or SVN usage in automotive development.
Infrastructure as Code: Automating infrastructure creation and management using tools like Terraform.
CI/CD
Overview:
Continues from the onboard section, focusing on the offboard-specific aspects of CI/CD, such as deployment pipelines and continuous monitoring.
Topics:
Similar to onboard topics but with a focus on remote deployment and monitoring.
Container Frameworks (Docker/Kubernetes)
Overview:
Containers are used to package and deploy applications efficiently in SDVs. This section covers both Docker and Kubernetes for container orchestration.
Topics:
Advanced Kubernetes Concepts: Including networking, storage, and security practices in Kubernetes.
Asynchronous Technologies (MQ/MQTT/Kafka)
Overview:
Asynchronous technologies like message queues are essential for managing real-time data in SDVs.
Topics:
Security and Monitoring: Best practices for securing and monitoring message queues in a distributed system.
Cloud-Native Application Development
Overview:
Cloud-native development involves building applications specifically for cloud platforms. This section focuses on SDV use cases and integration patterns.
Topics:
Edge Computing: How cloud-native applications extend to edge devices such as in-vehicle computers.
Agile Development Methodologies
Overview:
Same as onboard, focusing on Agile practices in the context of offboard development and cloud integration.

