Welcome to the CoolRepoName wiki!

# Meeting Minutes
All the meetings minutes are logged [here](https://github.com/AlimuratDinch/CoolRepoName/wiki/Meeting-Minutes)

# Risks

# User Consent and End-user License Agreement

# Legal and Ethical issues

## User Collaboration
The application aims to create a collaborative environment for all users. This platform expects clients and sellers to cooperate appropriately. A rating system for both buyers and sellers ensures to reinforce this collaboration. This system allows users to indicate which actors are disruptive in the user ecosystem. We understand that some users can abuse this system however. A group of users can direct bad ratings to the same user without justification. This situation would be unfair for the target of these attacks. Human intervention is necessary to understand the nuances at play in such cases. That is why we will rely on a moderation team to regulate our userbase. A report system is also available to inform the team of potential bad actors. Regardless, the rating system may put pressure on sellers to compete with others. This competition drives fair pricing and respect between parties in a transaction. We understand that external factors can influence this competition. Some sellers may feel excessive pressure to out-perform their peers. This situation may cause sellers to attack their peers via sending bad ratings. Sellers may also post dummy listings as effectively advertisements for their themselves. We hope that the team can notice and warn users engaging in such behaviors. Some sellers may even use inappropriate photos in the thumbnails of their listings. Such photos include vulgar or sexually explicit clothing articles. That is why the platform requires sellers to request their authentication. The moderation team will be responsible for verifying that potential sellers follow platform rules. In exchange, sellers will receive an authenticity badge after their authentication is successful.

## Artificial Intelligence
This project will make use of artificial intelligence for one of its features. The feature using this technology for trying out articles on some preset human models. We understand that this technology can reflect some biases according to training data. This data may lack uncommon ways of wearing clothing articles. Such methods includes male models wearing more feminine clothing. We strive to design a model that is as inclusive to users as possible. It is still possible for technology to generate unexpected or inappropriate results, however.

## User-generated Content
The platform relies on users to drive the main user experience. As such, the platform cannot be responsible for any harm to its users. Users must agree to accept a legal contract acknowledging this non-responsibility. See the [User Consent and End-user License Agreement](https://github.com/AlimuratDinch/SwapStreet/wiki#user-consent-and-end-user-license-agreement) section for more details.

# Economic

# Budget

# Personas

# Wireframes

# Diversity statement

# [Overall Architecture and Class diagrams](https://github.com/AlimuratDinch/SwapStreet/wiki/Overall-Architecture-and-Class-diagrams)

# Infrastructure and tools

# Naming Conventions

## [Branch Naming Conventions](https://github.com/AlimuratDinch/SwapStreet/wiki/Naming-Conventions)

## TypeScript Naming Conventions
The application developers will build the application's frontend using TypeScript. All TypeScript code adheres to the [Google TypeScript Style Guide](https://google.github.io/styleguide/tsguide.html). This set of rules includes naming conventions for all identifiers in code.

## C# Naming Conventions
The application's backend will be in C#. Developers must be consistent with Google's coding style guides. All code adheres to the [C# at Google Style Guide](https://google.github.io/styleguide/csharp-style.html). This guide includes naming conventions for identifiers in code.

# Testing Plan and Continuous Integration

There are several  tasks that should be taken in order to improve the code quality and the structure it self such as `CICD` practices.
- First, we have included the vercel production that helps us to understand if our code works correctly
- Second, we have to integrate the the linters checks
- Third, we should have a SonarQube to mintiage any security and code duplication problems
- Fourth, we should include the test coverage check that should only pass if the test coverage is only above 80%

## Task Breakdown:

### CICD:
- https://github.com/AlimuratDinch/SwapStreet/issues/117
- https://github.com/AlimuratDinch/SwapStreet/issues/119

# Security
With our application consisting of a three-container architecture (frontend, backend, database), we will implement multiple layers of protection in each for maximum security. The frontend built on Next.js will use HTTPS authentication to protect user sessions and will ensure input validation across the application to protect against any possible injection attacks. The backend will handle authentication, authorization and all the application logic which will send information between containers over a private Docker network. Additionally, it will ensure that the virtual try-on feature as well as the chats are prevented from misuse. The Postgres database will be secured with role-based permissions paired additionally with sensible information encryption and possible anonymisation. 

# Performance

# Deployment Plan and Infrastructure

# [Missing knowledge and Independent Learning](https://github.com/AlimuratDinch/SwapStreet/wiki/Missing-knowledge-and-Independent-Learning)