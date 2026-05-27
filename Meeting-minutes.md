## Minutes of the Meeting (internal)
1. **Meeting Details** <br>
	Project Name: Tyto-PhishShield <br>
	Client: Tyto/DNS <br>
	Meeting Number: 11 <br>
	Meeting Type: Sprint planning meeting <br>
	Date: 26/05/2026 <br>
	Time: 12:30 <br>
	Location: online <br>
2. **Attendees**<br>
	FiveGuys (all members present) <br>
3. **Apologies**<br>
	None. <br>
4. **Discussion summary**<br>
	- Josua spoke with Darius about the emailing system on what steps need to be done next.
	- Darius said that he will work on the mailing service to make sure it has all the required functionality. He will also merge the current scheduling endpoint into the backend branch.
	- Josua showed the team on the next few steps that the team will need to work on in the current sprint.
	- Nico said he will work on the frontend page for the scheduling of campaigns to work with Darius's scheduling endpoint. Nico also said he will continue working on the outlook add-in component so that it can work for other outlook versions etc.
	- Heindrich said he will work on the accounts service to make sure it does all that it needs to especially focusing on returning email and roles of users. 
	- Frikkie will work on the frontend design and begin connecting API-gateway endpoints to the frontend so that the two systems can begin to be more dynamic.
	- Josua explained how one can just make API-gateway endpoints without implementing them currently so that the frontend and backend developers can just have an idea on all the data needed for the frontend.
	- Josua also said he will begin setting up new services and do research for the event system. He will also continue working on the docker files to make sure that the containers are secure as well as looking into deploying the current accounts service so that CD can begin to be setup.
	- At the end of the meeting Darius and Josua spoke on some potential questions that can be asked with the industry mentors on how to have a proper CD line and project file management.
5. **Next Meeting**<br>
	- 27 May 2026 (standup) <br>

## Minutes of the Meeting (Industry Mentors; Academic Mentor)
1. **Meeting Details** <br>
	Project Name: Tyto-PhishShield <br>
	Client: Tyto/DNS <br>
	Meeting Number: 10 <br>
	Meeting Type: Follow up meeting <br>
	Date: 20/05/2026 <br>
	Time: 12:30 <br>
	Location: Orbital (Chemistry 2-1) <br>
2. **Attendees**<br>
	FiveGuys (all members present); Martin xx; Gilles Leuwin; Avinash Singh <br>
3. **Apologies**<br>
	None. <br>
4. **Discussion summary**<br>
	- The purpose of this meeting was for the team to refine their demo strategy and technical presentation where specific approaches such as the inclusion of user story narratives. 
	- The team demonstrated the preliminary implementation of a microservices architecture using Docker and an Application Programming Interface (API) gateway. They established a sandwich testing methodology with an acceptable coverage across the integrated tool stack.
	- The focus of Demo 1 would be more on the documentation side, while also monitoring general system progress. In terms of the documentation, specifics mentioned included: the Github repo - documentation loaded, a link to the Wiki and integrated README's, link to use cases and other specification documents, user stories, and test cases.
	- Avinash mentioned that he is in general satisfied with the progress made. He advised on also looking at the non-functional requirements (i.e. that more needs to be done on this end; in addition to each requirement we would need some sort of metric to measure how "usable" the feature/system is. We need to make a decision on which "tools" to use, and which metrics would be appropriate.
	- Avinash also required clarification on the use of the queue in the Architecture Diagram; it decided that renaming it to accounts events queue for clarity would be better.
	- Design specifications: Avinash advised the inclusion of pictures of actual colours, the cards, modals, toasts, etc. used in the frontend to feature in the documentation. This then needs to be linked in md formmat on Github.
        - Nico then proceeded to demonstrate parts of the system fuctionality.
        - The group proceeded to do a mock presentation using prepared pptx slides and a live demo of what currently was available in order to receive feedback for Demo 1 (Friday, 22 May 2026).
        - The industry mentors and academic mentor were all satisfied with what the group had to present at the moment and advised on specifics to improve during Demo 1. Gilles indicated that as an important point, the team will need to clearly distinguish between mocked and functional data and outline planned future features during the demo to properly manage marker expectations. Complete rehearsals were also suggested to help improve the flow and instill more confidence of the speakers. We would also need to provide a technical explanation for the specific use of Jest and Vitest in the development stack. The latest working version would also need to be merged to the main branch as soon as possible. The use of user stories to demonstrate how the system components fit together cohesively according to the user that uses is was also recommended.
5. **Next Meeting**<br>
	- 26 May 2026 (internal) <br>

## Minutes of the Meeting (internal)
1. **Meeting Details** <br>
	Project Name: Tyto-PhishShield <br>
	Client: Tyto/DNS <br>
	Meeting Number: 09 <br>
	Meeting Type: Follow up meeting <br>
	Date: 20/05/2026 <br>
	Time: 12:30 <br>
	Location: Orbital (Chemistry 2-1) <br>
2. **Attendees**<br>
	FiveGuys (all members present) <br>
3. **Apologies**<br>
	None. <br>
4. **Discussion summary**<br>
	- Darius indicated in order to complete a core use case, he requires a fage on the front end that would enable a user (later only an admin) to create and send an email (as an existing draft) to start a campaign. He also indicated that the endpoints need to exist for the requests that would need to be made (POST, GET). 
	- Darius also indicated that we would need to implement the ability to view users' XP live as the user successfully reports an email as spam, such that the XP update feature is dynamic and not based on mock data. We also would need some sort of notification feature.
	- Josua worked on finalizing any outstanding documentation required for Demo 1 (this included an updated Architecture diagram, migration of sprint-related documents to the repository's Wiki page, etc.).
	- Nico indicated that he needs to work on adding Darius' custom add-in notifications with XP updates related to when a user successfully flags an email as spam. He also had success with the Outlook add-in (along with isolated testing that also works). He then said he will continue to work on viewing individual user XP from the frontend side - where it should update dynamically as updates occur.
	- Heindrich assisted with issues related to the integration of front-end and back-end.
	- Frikkie finalised the addition of missing front-end pages, and then also helped with the front-end and back-end integration specifically for registration and login.
5. **Next Meeting**<br>
	- 21 May 2026 (Industry mentor; Academic mentor) <br>

## Minutes of the Meeting (internal)
1. **Meeting Details** <br>
	Project Name: Tyto-PhishShield <br>
	Client: Tyto/DNS <br>
	Meeting Number: 08 <br>
	Meeting Type: Standup meeting <br>
	Date: 18/05/2026 <br>
	Time: 14:00 <br>
	Location: Colabs <br>
2. **Attendees**<br>
	Josua, Darius, Nico, Heindrich <br>
3. **Apologies**<br>
	Frikkie excused himself since he needed to attend a graduation <br>
4. **Discussion summary**<br>
	- Nico shared on how the frontend development is going. The design specifications website is being set up and that Frikkie has set up a few of the pages for the frontend website view.
	- Heindrich said that the auth service should be good and that the accounts service will be seen to as well as the api-gateway.
	- Darius said that the mailing service should be almost done and that he will also work on the api-gateway.
	- Josua shared that the last weeks work will be soon integrated into the dev branch and that integration should soon start taking place.
5. **Next Meeting**<br>
	- 20 May 2026 (standup) <br>

## Minutes of the Meeting (Industry mentors)
1. **Meeting Details** <br>
	Project Name: Tyto-PhishShield <br>
	Client: Tyto/DNS <br>
	Meeting Number: 07 <br>
	Meeting Type: Standup meeting <br>
	Date: 18/05/2026 <br>
	Time: 14:00 <br>
	Location: Colabs <br>
2. **Attendees**<br>
	FiveGuys (all members present); Michael Horwitz; Gilles Teuwen  <br>
3. **Apologies**<br>
	None <br>
4. **Discussion summary**<br>
	- Technical progress updates and architectural guidance facilitate finalizing the primary vertical slice for the upcoming demo.
	- The team decided to implement the Remote Procedure Call (RPC) pattern for managing event-driven dependencies that require request-response feedback.
	- Backend services and Outlook add-ins are deployed. Unit testing for account services is currently underway.
	- The team prioritized a functional vertical slice for the demo. Continuous deployment was mandated to mitigate integration risks.
	- Mockups were reviewed with additions requested for event tracking. A practice demo is scheduled for next Thursday.
	- The team decided to include a granular email reporting feature in the project scope to allow users to track specific email event statuses and outcomes.
	- The team decided to use the GitHub Container Registry for storing and managing container images for the project.
	- More meeting details:
(i) Josua reports that the team has focused on documentation and initial setup, including the frontend project files and Figma designs. Nico is developing the Outlook add-in, while the team has successfully deployed the account service, email service, and API gateway on the backend.
(ii) Heindrich confirms that the basic account service, specifically the login and registration functionality required for the first demo, is complete and utilizes Auth0 for authorization. He is currently transitioning to writing unit and end-to-end tests for this service.
(iii) Darius has established the emailing service for saving and sending emails and has created the necessary Docker file templates and configuration files to support the service.
(iv) Nico has the Outlook add-in working on the web version of Outlook and is currently resolving mobile manifest issues. Frikkie and Nico have completed extensive Figma wireframes and design work, with plans to begin React development after upcoming tests to ensure backend-to-frontend endpoint integration. 
(v) Michael and Gilles emphasize that for the demo scheduled for next Friday, the team should prioritize a functional "vertical" slice of the system rather than focusing solely on design polish. They highlight that demonstrating a working use case is more valuable for this stage than having multiple unfinished components. Gilles strongly advises the team to implement continuous deployment immediately. He notes that identifying and fixing individual deployment errors as they occur is significantly more efficient than attempting to resolve a large stack of integration issues at the end of the project. Gilles explains the technical distinction between HTTP and event-driven systems, noting that event-driven architectures do not provide request-response behavior by default. He recommends that the team use Remote Procedure Calls for operations requiring confirmation—such as user creation—while confirming that standard publish-subscribe patterns are appropriate for "fire-and-forget" events like XP updates or general email notifications.
(vi) Michael intends to coordinate with the DevOps team regarding the DNS records. Additionally, they instruct the team to test SSH access to the server using port 24822 to verify VPN requirements. Gilles suggests that the team utilize the GitHub Container Registry for Docker builds, as the project repository is public.
5. **Next Meeting**<br>
	- 18 May 2026 (standup) <br>

## Minutes of the Meeting (internal)
1. **Meeting Details** <br>
	Project Name: Tyto-PhishShield <br>
	Client: Tyto/DNS <br>
	Meeting Number: 06 <br>
	Meeting Type: Standup meeting <br>
	Date: 11/05/2026 <br>
	Time: 14:00 <br>
	Location: Chemistry 2-1 (Orbital) <br>
2. **Attendees**<br>
	FiveGuys (all members present) <br>
3. **Apologies**<br>
	None. <br>
4. **Discussion summary**<br>
	- Frikkie + Nico: Display and discuss wireframes (Figma) currently available, and features to be added on selected frames.
	- Nico mentioned certain difficulties conntected to the insert of the "Report Phishing" add-in in Outlook - specifically across the different
          platforms. It was decided to use the web-based version for Demo 1 as this is currently working.
	- Heindrich mentioned that Auth0 is set up and ready to use (backend, stores passwords securely). Mention of type ORM is useful since it does not
          formally require a set up DB, it allows for (pseudo) mock ups. Login and Registration is almost set up.
	- Josua: Documentation update - move some to github Wiki (i.e. Scrum Documents). Test cases for Demo 1 (use cases) to be set up. Josua also 
          mentioned that the Architecture diagram is to be finalised by him, and that he started with the construction of the Domain Model. 
	- Frikkie + Nico: Get started on several role-dependent React pages that need to be rendered (especially for Demo 1).
	- Darius: Succeeded in the setting up of the env file (also mentioned that there will be several adjustments/versions) in the future. He also has 
          succeeded in the setup of Docker (template), and that the Mail Service is currently being set up.
        - All of the above features mentioned is in relation to the specific use cases that is to be implemented for Demo 1.
5. **Next Meeting**<br>
	- 14 May 2026 (Catchup with Industry Mentors) <br>

## Minutes of the Meeting (internal) 
1. **Meeting Details** <br>
	Project Name: Tyto-PhishShield <br>
	Client: Tyto/DNS <br>
	Meeting Number: 05 <br>
	Meeting Type: Catchup meeting <br>
	Date: 11/05/2026 <br>
	Time: 13:30 <br>
	Location: Chemistry 2-1 (Orbital) <br>
2. **Attendees**<br>
	FiveGuys (all members present) <br>
3. **Apologies**<br>
	None. <br>
4. **Discussion summary** <br>
	- Discussion of branching strategy – use parentheses to indicate source for branching.
	- Get started with installation and setup (see previous meeting notes).
	- Distribute use case implementations for Demo 1.
	- Thoughts about database design (i.e. tables required for Demo 1, microservice-dependent).
	- Frikkie + Nico: Get started on wireframes (Figma) for several role-dependent pages that need to be rendered.
	- Heindrich + Darius: Get started on backend (register, login, auth implementation) where mocking could be used where necessary.
	- Josua indicated that we need to try and separate logic and rendering (on the frontend) for testing purposes later.
5.** Next Meeting** <br>
	- 13 May 2026 (standup)

## Minutes of the Meeting (internal)

1.** Meeting Details** <br>
	Project Name: Tyto-PhishShield <br>
	Client: Tyto/DNS <br>
	Meeting Number: 04 <br>
	Meeting Type: Catchup meeting <br>
	Date: 10/05/2026 <br>
	Time: 13:00 <br>
	Location: Online (Google Meets) <br>
2. **Attendees**<br>
	FiveGuys (all members present) <br>
3. **Apologies**<br>
	None. <br>
4.** Discussion summary** <br>
	- Josua indicated that he is busy setting up the CI/CD pipeline for the repository. All pull requests to dev and main branches will undergo CI/CD testing. Discussion of the layout/structure, as well as the API Gateway that is set up for API development.
	- Each should install Outlook and have a “test” account ready.
	- Pnpm + NestJS should be installed (Globally), and then inside each relevant folder (i.e. backend, frontend) pnpm install again.
	- Use Obsidian to view docs (live changes) including scrum files.
	- Create sub-issues where appropriate, each member should update and create new issues as appropriate. Demo 1 is fast approaching.
	- The group needs to focus on the implementation of 3 identified use cases.
	- Design and Specifications document – Frikkie and Nico: Finalise and upload.
5.** Next Meeting** <br>
	- 11 May 2026 (internal) <br>
## Minutes of the Meeting (internal)

1. **Meeting Details** <br>
	Project Name: Tyto-PhishShield <br>
	Client: Tyto/DNS <br>
	Meeting Number: 03 <br>
	Meeting Type: Architecture and design decisions <br>
	Date: 02/05/2026 <br>
	Time: 13:00 <br>
	Location: Online (Discord) <br>
2. **Attendees**<br>
	FiveGuys (all members present) <br>
3. **Apologies**<br>
	None. <br>
4. **Discussion summary** <br>
    - Each member presented research topics assigned to them (Github project board) in the following order:
    - Heindrich Jansen: LLM fall back & LangChain orchestration (including NestJS implementation); Auth0 vs Firebase for RBAC and Outlook SSO; Architecture (authentication and authorization)
    - Nico Theron: Tailwind CSS; Office.js APO capabilities and Outlook add-in lifecycle; Data anonymisation and POPIA/GDPR compliance
    - Darius Erasmus: Mail technologies (problems and solutions, use of Resend and Mailu – choice of architecture first needs to be considered)
    - Frikkie Malan: Tailwind CSS; Office.js APO capabilities and Outlook add-in lifecycle; Auth0 vs Firebase for RBAC and Outlook SSO (in all cases, coherence with what Heindrich and Nico presented)
    - Josua Louw: Architecture style (Service-Oriented (SO) versus Microservices (MS)) – with each incorporating an event bus feature; Docker and CI/CD setup; Real-time gamification and websocket architecture
    - Josua elaborated on the proposed architecture diagrams for both SOA and MS architectures.
    - The group voted for a preferred architecture: SOA vs MS. Outcome: MS (5 out of 5 votes)
    - The group voted for a preferred Agile methodology: Scrum vs Extreme Programming. Outcome: Extreme Programming (4 out of 5 votes).
    - Use case prioritization for implementation was discussed. The proposed traceability matrix was consulted, along with the revised functional requirements and use cases. It was decided to focus on UC1, UC6, and UC10 (with UC13 as a fallback) for the first demonstration (Demo 1, have it implemented).
    - The research documents (Word and PDF) also to be converted to its md version for loading/linking to GitHub. 
5. **Next Meeting** <br>
	- 11 May 2026 (internal)
	- 20/21 May 2026 (Industry mentors; to be confirmed) <br>

## Minutes of the Meeting (internal)
1. **Meeting Details** <br>
	Project Name: Tyto-PhishShield <br>
	Client: Tyto/DNS <br>
	Meeting Number: 02 <br>
	Meeting Type: Catchup meeting <br>
	Date: 29/04/2026 <br>
	Time: 11:00 <br>
	Location: Online (Google Meets) <br>
2. **Attendees**<br>
	FiveGuys (all members present); Michael Horwitz <br>
3. **Apologies**<br>
	None. <br>
4. **Discussion summary** <br>
    - Michael opened the meeting to catch up, review functional requirements and architecture, and plan for Demo 1, including bi-weekly meeting schedules.
    - Meeting reviewed project requirements and architecture with decisions regarding team methodology and development timelines.
    - Functional requirements and microservices architecture were reviewed for granularity and atomicity. Teams gained flexibility to switch to Service Oriented Architecture.
    - Michael expressed overall satisfaction with the team's functional requirements, noting that they had the "right idea for the most part," though one or two items needed adjustment or to be more granular. The architecture was also described as a "good microservices" approach that would benefit from more grouping and elaboration.
    - Josua asked if justifications for non-functional requirements should be included in the document for the demo. Michael advised that having the justifications written down, even if not strictly in the document, is important for the team to understand the reasoning behind their choices and to be prepared to justify them during marking or demos.
    - Update Architecture: Review microservices versus service-oriented architecture; finalize the chosen architecture; elaborate component grouping in the diagram.
    - Michael cautioned the team about ensuring the microservices remain atomic and modular, suggesting that if the architecture becomes too complicated or involves a central orchestrating API gateway, it moves away from a true microservices model.
    - Josua noted that the API gateway handling data from multiple services felt like it was performing business logic, expressing curiosity about switching to a Service-Oriented Architecture (SOA). Michael confirmed that the team is allowed to switch architectures, especially if they find that forcing a microservices model is making things too complicated, and stressed that the ability to justify the chosen architecture is the key requirement.
    - Document NFR Justifications: Write down reasons supporting selected non-functional requirements for team understanding.
    - Team considers shifting from Extreme Programming to Scrum methodology. Development is scheduled to commence after test week for the 22 May demo.
    - Start Development: Initiate project development immediately, setting up the repository; ensure basic landing pages are functional.
    - Choose Use Cases: Decide on 3 project-specific use cases for Demo 1 implementation; use the system requirement specification document for selection.
    - Michael urged the team to begin development as soon as possible after test week, as early development often reveals necessary changes to requirements.
    - Josua asked if switching from Extreme Programming to Scrum would be acceptable for their team management, particularly given the potential move away from microservices. Michael supported the move, stating that the team should modify their process to fit their specific needs as university students, and encouraged them to still utilize continuous delivery even with a Service-Oriented Architecture
    - VPN access for servers will be investigated for demo day simplification. Strategic project goals focus on Capstone awards and career advancement.
    - Resolve VPN Access: Follow up with Mark and DevOps to obtain the WGO configuration file. Negotiate moving server access outside the VPN requirement later.
    - Michael explained that the VPN is necessary because the servers are housed securely and confirmed they will follow up with Mark to obtain the WGO configuration file, while also investigating the possibility of moving the server out of the VPN completely to simplify demo day access.
    - Josua opted to send a preliminary meeting schedule: Finalize the consistent schedule for team and client meetings; send the finished schedule to Michael later.
    - Capstone Goals and Awards: The team shared their goals, which included completing the project and aiming to secure some of the Capstone awards. Michael provided an overview of potential awards, such as those for excellence in software engineering, security, DevOps, and agile development, suggesting that aiming for a specific award can help guide their development and documentation practices.
    - Michael proposed that for the next meeting, the team should have revisited and decided on their final architecture, cleaned up the diagram, and ideally begun development work, even if only setting up the basic repository structure and landing pages.
    - The meeting concluded with both sides expressing satisfaction and agreeing to meet again in two weeks.
5. **Next Meeting** <br>
	- 13/20/21 May 2026 (Industry mentors; to be confirmed) <br>
---
## Minutes of the Meeting 
1. **Meeting Details** <br>
	Project Name: Tyto-PhishShield <br>
	Client: Tyto/DNS <br>
	Meeting Number: 01 <br>
	Meeting Type: Introduction/Requirements <br>
	Date: 23/04/202 <br>
	Time: 15:00 <br>
	Location: Regus, Lynnwood Bridge (In-person) <br>
2. **Attendees**<br>
	FiveGuys (all members present); Mark Botros; Inge Odendaal <br>
3. **Apologies **<br>
	None. <br>
4. **Discussion summary**<br>
	- Project stakeholders were introduced (Tyto, DNS)
    - Team FiveGuys was introduced
    - Mark stated:
    - Dedicated servers will be provided for the project (8 GB RAM initially, with possible expansion if needed; a domain will also be provided)
    - Installation and use of WireGuard was recommended
    - The team is permitted to use OCR and other cloud-based APIs/services (e.g., OpenAI). The client will provide the required API key.
    - For phishing-email processing, the client suggested considering a local model to clean/remove sensitive employee data. Human validation should remain part of the workflow to verify responses to AI-generated phishing attacks.
    - SMS smishing system can be ignored for now due to possible expenses. May potentially send phishing attacks over WhatsApp or Telegram.
    - The client enquired on the group’s role allocation; it was confirmed that the group already has a working internal structure where Josua (team lead and integration roles); Darius and Heindrich (backend role); Nico and Frikkie (UI/design roles) have dedicated roles to play, with some overlap as needed
    - Bi-weekly meetings were recommended
    - Communication channels were established (Discord, Whatsapp, regular meetings – in-person preferred)
    - Client also recommended the codification/automation of documentation as an important note to focus on (also consider using Swagger) during the course of the project
    - Client was asked to confirm the suitability of the proposed technology stack and whether there are any other recommendations/suggestions:
    - Mostly acceptable and suitable to proceed (based on what is currently proposed)
    - shadcn/ui was recommended for UI components/templates.
    - Use pnpm as the package manager
    - Client stated that flexibility on architecture changes is permissible if the project requires such changes
    - Use of more advanced AI models such as GPT-5 was recommended
    - Use of Puppeteer as a frontend testing tool was recommended
    - Use of Zustand as state management tool was recommended
    - Use of ORM in database management was recommended
    - Both the client and the FiveGuys team expressed enthusiasm and confidence regarding the proposed project
5. **Next Meeting** <br>
	TBA <br>
---
