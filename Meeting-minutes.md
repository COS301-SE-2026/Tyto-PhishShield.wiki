## Minutes of the Meeting (internal)
1. Meeting Details
	Project Name: 
	Client: Tyto/DNS
	Meeting Number: 06
	Meeting Type: Standup meeting
	Date: 11/05/2026
	Time: 14:00
	Location: Chemistry 2-1 (Orbital)
2. Attendees
	FiveGuys (all members present)
3. Apologies
	None.
4. Discussion summary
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
5. Next Meeting
	- 14 May 2026 (Catchup with Industry Mentors)

## Minutes of the Meeting (internal)
1. Meeting Details
	Project Name: 
	Client: Tyto/DNS
	Meeting Number: 05
	Meeting Type: Catchup meeting
	Date: 11/05/2026
	Time: 13:30
	Location: Chemistry 2-1 (Orbital)
2. Attendees
	FiveGuys (all members present)
3. Apologies
	None.
4. Discussion summary
	- Discussion of branching strategy – use parentheses to indicate source for branching.
	- Get started with installation and setup (see previous meeting notes).
	- Distribute use case implementations for Demo 1.
	- Thoughts about database design (i.e. tables required for Demo 1, microservice-dependent).
	- Frikkie + Nico: Get started on wireframes (Figma) for several role-dependent pages that need to be rendered.
	- Heindrich + Darius: Get started on backend (register, login, auth implementation) where mocking could be used where necessary.
	- Josua indicated that we need to try and separate logic and rendering (on the frontend) for testing purposes later.
5. Next Meeting
	- 13 May 2026 (standup)

## Minutes of the Meeting (internal)

1. Meeting Details
	Project Name: 
	Client: Tyto/DNS
	Meeting Number: 04
	Meeting Type: Catchup meeting
	Date: 10/05/2026
	Time: 13:00
	Location: Online (Google Meets)
2. Attendees
	FiveGuys (all members present)
3. Apologies
	None.
4. Discussion summary
	- Josua indicated that he is busy setting up the CI/CD pipeline for the repository. All pull requests to dev and main branches will undergo CI/CD testing. Discussion of the layout/structure, as well as the API Gateway that is set up for API development.
	- Each should install Outlook and have a “test” account ready.
	- Pnpm + NestJS should be installed (Globally), and then inside each relevant folder (i.e. backend, frontend) pnpm install again.
	- Use Obsidian to view docs (live changes) including scrum files.
	- Create sub-issues where appropriate, each member should update and create new issues as appropriate. Demo 1 is fast approaching.
	- The group needs to focus on the implementation of 3 identified use cases.
	- Design and Specifications document – Frikkie and Nico: Finalise and upload.
5. Next Meeting
	- 11 May 2026 (internal)
## Minutes of the Meeting (internal)

1. Meeting Details
	Project Name: 
	Client: Tyto/DNS
	Meeting Number: 03
	Meeting Type: Architecture and design decisions
	Date: 02/05/2026
	Time: 13:00
	Location: Online (Discord)
2. Attendees
	FiveGuys (all members present)
3. Apologies
	None.
4. Discussion summary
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
5. Next Meeting
	- 11 May 2026 (internal)
	- 20/21 May 2026 (Industry mentors; to be confirmed)

## Minutes of the Meeting (internal)
1. Meeting Details
	Project Name: 
	Client: Tyto/DNS
	Meeting Number: 02
	Meeting Type: Catchup meeting
	Date: 29/04/2026
	Time: 11:00
	Location: Online (Google Meets)
2. Attendees
	FiveGuys (all members present); Michael Horwitz
3. Apologies 
	None.
4. Discussion summary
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
5. Next Meeting
	- 13/20/21 May 2026 (Industry mentors; to be confirmed)
---
## Minutes of the Meeting 
1. **Meeting Details**
	Project Name:
	Client: Tyto/DNS
	Meeting Number: 01
	Meeting Type: Introduction/Requirements
	Date: 23/04/202
	Time: 15:00
	Location: Regus, Lynnwood Bridge (In-person)
2. Attendees
	FiveGuys (all members present); Mark Botros; Inge Odendaal
3. Apologies
	None.
4. Discussion summary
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
5. Next Meeting
	TBA
---
