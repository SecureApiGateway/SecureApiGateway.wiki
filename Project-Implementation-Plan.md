# Contents 
* [Project Goals and Objectives](Project-Implementation-Plan#project-goals--objectives)  
* [Project Management Plan](Project-Implementation-Plan#project-management-plan)
  - [Team Roles & Responsibilities](Project-Implementation-Plan#Team-Roles--Responsibilities)
  - [Key Milestones](Project-Implementation-Plan#Key-Milestones)


# Project Goals & Objectives 
The project aims to provide a toolkit that can be used to provide strongly secured APIs for a range of secure banking standards. Initial development will focus on the UK Open Banking standard. This choice has been made due to the maturity of the UK Open Banking specification and the experience of the core development team. The aim is to develop the toolkit in such a way as;
- There is a clear separation of concerns, both from an architectural and from a deployment perspective, between the security profile (the mechanisms by which the APIs are secured, and the APIs themselves. This is so that it is simple to use the toolkit to protect custom API endpoints as well as the APIs provided with the toolkit. 
- It is possible for an institution to follow the devops guides published with the toolkit, and deploy the toolkit's published artifacts into their own Kubernetes cluster having configured it to use an instance of the [ForgeRock Identity Cloud](https://www.forgerock.com/platform/identity-cloud) and very quickly start using the Open Banking APIs. 

# Project Management Plan

The project is run according to agile scrum principals as outlined in the [scrum guide](https://scrumguides.org/scrum-guide.html). We will run sprints of 2 week duration initially, but will use retrospectives to ensure we have the right balance of oversight and management/planning to development. 

## Team Roles & Responsibilities
### Product Owner (Jamie Bowen)

**Why?**  
The Product Owner is accountable for maximizing the value of the product resulting from the work of the Scrum Team.   

**How?**  
The Product Owner is accountable for effective Product Backlog management, which includes:
* Developing and explicitly communicating the Product Goal;
* Creating and clearly communicating Product Backlog items;
* Ordering Product Backlog items; and,
* Ensuring that the Product Backlog is transparent, visible and understood.  

**What?**  
By monitoring the channels via which backlog items can arise. These will include (but not be limited to);
* Discussions with customers
* New releases of specifications from Open Banking for example, or a new version of the FAPI specification
* The scrum team members (e.g. the need for refactoring or infrastructure work etc)
* The sponsoring organization (ForgeRock) - there could well be changes to the business priorities that affect the projects aims and goals.

The Product Owner may do the above work or may delegate the responsibility to others. Regardless, the Product Owner remains accountable.

For Product Owners to succeed, the entire organization must respect their decisions. These decisions are visible in the content and ordering of the Product Backlog, and through the inspectable Increment at the Sprint Review.

Those wanting to change the Product Backlog can do so by trying to convince the Product Owner.

### Scrum Master (Jorge Sanchez-Perez)

**Why?**  
The Scrum Master is accountable for establishing Scrum as defined in the Scrum Guide. They do this by helping everyone understand Scrum theory and practice, both within the Scrum Team and the organization.

The Scrum Master is accountable for the Scrum Team’s effectiveness. They do this by enabling the Scrum Team to improve its practices, within the Scrum framework.

**How?**  
Scrum Masters are true leaders who serve the Scrum Team and the larger organization.

The Scrum Master serves the Scrum Team in several ways, including:
* Coaching the team members in self-management and cross-functionality;
* Helping the Scrum Team focus on creating high-value Increments that meet the Definition of Done;
* Causing the removal of impediments to the Scrum Team’s progress; and,
* Ensuring that all Scrum events take place and are positive, productive, and kept within the timebox.

The Scrum Master serves the Product Owner in several ways, including:
* Helping find techniques for effective Product Goal definition and Product Backlog management;
* Helping the Scrum Team understand the need for clear and concise Product Backlog items;
* Helping establish empirical product planning for a complex environment; and,
* Facilitating stakeholder collaboration as requested or needed.

The Scrum Master serves the organization in several ways, including:
* Leading, training, and coaching the organization in its Scrum adoption;
* Planning and advising Scrum implementations within the organization;
* Helping employees and stakeholders understand and enact an empirical approach for complex work; and,
* Removing barriers between stakeholders and Scrum Teams.

**What?**  
  
### Key Milestones

**Accounts API Journeys working**
We currently have these journeys working

**Deployment artifacts published**
We have a published and documented deployment artifacts that can be used to customize and deploy the Secure Api Gateway Open Banking artifacts into a kubernetes cluster. 

**Payments API Journeys working**
All payment API Journeys are working

**Variable Recurring Payment Journeys working**
All the Variable recurring payment journeys are working

**Events API Journeys working**
Events journeys implemented.

**FAPI 2.0 Conformance**
We aim to achieve FAPI 2.0 conformance. This will be an important milestone for customers, giving assurance that the Secure Api Gateway provides the required level of API security.

## Risk Analysis
Use a risk assessment tool like a SWOT analysis or risk register. There are different tools with different levels of detail for your risk analysis.

## Implementation Timeline
Currently, we're building the backlog and will soon be entering an estimation phase and will publish an implementation plan soon. 

    
## Implementation Plan Metrics
You’ll need KPIs, OKRs or any other performance metrics you can use to control the progress of your implementation plan.
