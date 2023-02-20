# General Requirement Statement Notes
Requirements are specific descriptions of the client's needs. There are 5 activities for requirements: elicitation, expressing, prioritizing, analyzing, and managing requirements. Elicitation is about getting requirements from the client. Expressing is framing the requirements in a usable form for the development team. Prioritizing is about focusing on the important parts and leave the less important parts for later. Managing requirement is to group and organize requirements in a way to ensure the project's success. 
## Product and Process Requirements
A product requirement is a need or constraint on the software to be developed. A process requirement is essentially a constraint on the development of the software. For example, a product requirement is "The software shall allow users to add items to cart." while a process requirement is "The software shall be developed using C++.".
## Functional and Nonfunctional Requirements
Functional requirements describes what is the software is used for. Nonfunctional requirements describes the properties or qualities of the system. A functional requirement is "User shall input in English words and output in numbers." while a nonfunctional requirement is "System shall respond to input within 5 seconds.".
## Requirements Construct
How is a well-formed requirement made? It should be one of the following:
* meets the the system to solve a problem or achieve an objective;
* qualified by measurable conditions;
* bounded by constraints;
* defines performance of system when used by stakeholder or capability of the system;
* can be verified (ISO/IEC/IEEE, pg.10, 2018).

A requirement is a statement that express a need with constraints and conditions (ISO/IEC/IEEE, pg.11, 2018). It follow the order of the subject of the requirement, the action that shall be done or the constraint (ISO/IEC/IEEE, pg.11, 2018). The common way of writing one would be: 

* usage of 'shall';
* non-requirements like descriptive text should not use 'must' to make mistake it as a requirement;
* goals or preference are non-mandatory provisions and use 'should' and are not requirements;
* suggestions are non mandatory provisions and use 'may;
* use positive statements;
* use active voice;
* avoid terms similar to 'shall be able to' (ISO/IEC/IEEE, pg.11, 2018).
In requirements, constraints are restrictions while conditions are measurable attributes.
## Characteristics of individual requirements
A requirement shall possess these characteristics:
* necessary as in the requirement defines an essential capability;
* appropriate as in the requirement should be consistent to the level it refers to and not creating unnecessary;
* unambiguous as in the requirement is easy to understand and read one way;
* complete as in the requirement describes everything without need to elaborate;
* singular as in the requirement states only one capability, characteristic, constraint, or quality factor (ISO/IEC/IEEE, pg.12, 2018).
* feasible as in requirement can be done within the constraint;
* verifiable as in the requirement can be proven to customer's satisfaction;
* correct as in the requirement is the accurate need required;
* conforming as in the requirement must follow the standards set earlier (ISO/IEC/IEEE, pg.13, 2018).
## Requirements language criteria
Requirement is about 'what is needed' rather than 'how' (ISO/IEC/IEEE, pg.14, 2018). Requirements cannot be vague and must avoid the following:
* superlatives (such as 'best', 'most');
* subjective language (such as 'user friendly', 'easy to use', 'cost effective');
* vague pronouns (such as 'it', 'this', 'that');
* ambiguous terms such as adverbs and adjectives (such as 'almost always', 'significant', 'minimal') 
and ambiguous logical statements (such as ‘or’, ‘and/or’);
* open-ended, non-verifiable terms (such as 'provide support', 'but not limited to', 'as a minimum');
* comparative phrases (such as 'better than', 'higher quality');
* loopholes (such as 'if possible', 'as appropriate', 'as applicable');
* terms that imply totality (such as ‘all’, ‘always’, ‘never’, and ‘every’) (ISO/IEC/IEEE, pg.14, 2018).
All assumptions about requirements must be validated and documented (ISO/IEC/IEEE, pg.14, 2018).
## Requirements attributes
Requirements written well should have descriptive attributes to help identify relevant requirements, and to understand and manage requirements (ISO/IEC/IEEE, pg.14, 2018). Important requirement attributes include the following: 
* identification in how the requirement is unique and links relationships;
* version number as in the requirement is the correct version;
* owner as in the person hold accountable about the requirement;
* stakeholder priority as in requirements should be identified based on urgency on a scale 1-5 or High, Medium, or Low; 
* risk as in the risk value for the requirement that determine if the requirement fails leading to failure in system verification and validation;
* rationale as in the requirement needs reasons to support it;
* difficulty as in the labeling requirements by ranking how difficult;
* type as in organizing and categorizing requirement with relevant information (ISO/IEC/IEEE, pg.14-15, 2018).
Requirements type attribute include the following:
* functional/performance as in describing the system or system element functions or tasks to be performed by the system/attribute of the function;
* interface as in requirement defined by how the system interacts with external system, within the system, or with each other;
* process requirements as in the stakeholder requirements imposed such as compliance with laws;
* quality requirements as in the measuring the 'how' of the requirement like security;
* usability/quality-in-use requirements as in the basis for design and evaluation of the system to meet user needs;
* human factor requirements as in characteristics requirement for outcome of interaction with human user (ISO/IEC/IEEE, pg.14-15, 2018).
# Sample Requirement Statement
The system shall allow the admin user to add and remove standard users from the database along with the relevant alphabetical order for name, age, and gender.
## Characteristics of this individual requirement
* necessary since the requirement expresses the action needed: add and remove standard users;
* appropriate since there is no unnecessary constraints, just alphabetical order;
* unambiguous as the type of user;
* complete as in sufficient information in describing the database;
* singular as in single action of adding and removing;
* feasible as in requirement can be realized within the constraint;
* verifiable as in the customer would understand the requirement;
* correct as in the usual entity need;
* conforming as in specific language such as using 'shall'.
## Requirements language criteria
There is no ambiguous language, no vague terms, and no generalization. 
##  Requirements attributes
* Identification: Database.AddAndRemove.
* Stakeholder Priority: High since needed functionality.
* Type: The requirement is a product requirement since the database interacted with should have name, age, and gender. It is a functional requirement since it shows what the system shall do for the admin user to the standard users.