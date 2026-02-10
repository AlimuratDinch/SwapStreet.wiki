Our deployment plan is designed to ensure smooth delivery, testing, and scaling of the application as it moves from development to production. The system is built with Next.js for the frontend and containerized using Docker, which allows consistent deployments across environments.

# Deployment Infrastructure

Containerization: Docker is used to package the application and its dependencies for reliable execution across different environments.

Hosting: The application can be deployed on a container-friendly platform (e.g., cloud-based service or self-hosted server).

CI/CD Pipeline: A basic continuous integration and deployment workflow will automate builds, testing, and releases.

Scalability: Future infrastructure planning allows for horizontal scaling of containers and integration with load balancers if usage grows.

# Release Strategy

Since SwapStreet is being developed as a startup project, our release approach follows staged rollouts:

Internal Release – The development team tests deployments to ensure functionality and stability.

Family & Friends Release – A small, trusted group is invited to try the platform and provide feedback on usability.

Alpha Release – A controlled set of early users test critical workflows and provide real-world feedback.

Beta Release – A wider audience is invited, allowing us to uncover performance, usability, and scalability issues.

Full Release – Once the system is stable and refined, the application will be made publicly available.

# Deployment Record

Each release will be documented, noting:

Deployment version and date

Environment details (infrastructure, hosting, and configurations)

Key changes or features introduced

Feedback collected and action items for improvement

# Release Strategy Abridged

### R1: Internal/friends and family

### R2: Private server hosted with cloudflare ( alpha-beta ) following the diagram below:

<img width="1241" height="709" alt="image" src="https://github.com/user-attachments/assets/2c9fbe31-fc92-46c1-96e9-2b62e6f667d4" />

Will require performance testing using K6 to determine how much it can handle. Can always be used as a test production environment even during Release 3 if we do move over to a cloud based service.

### R3: Possible integration with cloud services such as AWS depending on needs.