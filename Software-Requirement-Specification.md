# 1.Introduction
## 1.1 Purpose 
The purpose of this document is to build software to manage restaurant activities and to improve functionalities from the previous software.
## 1.2 Scope
Describe the scope of the software under consideration by
* The software product to be produced will be a website that is compatible with the Menufy system. 
* The website will allow customers to order food, to place reservations, to order gift certificates, and to sign up for an email-list.,
* The proposed website will improve the restaurant’s overall sales and help streamline the dine-in experience to meet the demands of an online world as well as performing within occupant capacity of the restaurant.
## 1.3 Product Overview
### 1.3.1 Product perspective
The website should be able to function with the Menufy ordering system to handle online orders. Without compatibility, there will not be functionality with the POS systems and will subject the website’s usage to dine-in or take-out only.

![dataflow](https://user-images.githubusercontent.com/119522861/235573195-5be86436-b19d-4157-a151-9e95a14f35d2.png)
### 1.3.2 Product functions
The website will allow customers to order food, to place reservations, to order gift certificates, and to sign up for an email-list.
### 1.3.3 User characteristics
#### Stakeholders
*Customers: people involved in ordering meals and setting up reservation.
*Wait staff: people aiding the customers in ordering meals.
*Cooks: people receiving orders to make.
*Owner: person involved in managing the menu and other duties of the restaurant staff.
*Receptionist: person aiding the customer in the reservation process:
#### User Characteristics
* Customers: general knowledge in operating the computer and following instructions. Ideally, customers have previously order food online before. 
* Disabilities will be meet according to ADA standards for restaurants.
* Owner: general knowledge in operating the computer as well as additional technical expertise provided by the software developer.
* Wait staff: general knowledge in operating the computer as well as addition technical knowledge in operating the POS supplied.
* Cook: knowledge in operating the POS from the order receiving section.
* Receptionist: general knowledge in operating the computer.
#### Elicitation Plan
##### Stakeholders interviews
Customers

* What are the types of food you enjoy?
* If you are offered deals, would you be willing to provide an email for it?
* How quickly you want to finish the order process?
* How would you get a reservation?
Owner

* How would you want to modify the menu?
* How frequently would you use the software?

Restaurant staff

* How likely are you willing to learn about the new software?
* What are ways to streamline the experience?
#### Prototypes
* Usage of wireframe as inspiration
* Elicit requirements by having a physical or virtual meetup with the client and go through the functionalities step by step.
#### User Stories
* Breakdown the wireframe to setup individual user stories as well as building scenarios.
* Gather information from customers and client to improve from previous software or adapt to new software.
* Establish which functions are necessary vs nice to have.
* Document by setting each story with a reference number.

### 1.3.4 Limitations
Anyone using the website should have knowledge of basic internet safety and computer competency, especially if any personal information is shared. The website should be reliable to run daily with the minimum operation hours slated within the restaurant’s hours. A sale made outside the hours of the restaurant will be required to be rescheduled to the latter day or will be canceled. There are no physical considerations and mental considerations involved for the software involved.  

## 1.4 Definitions
* Point of sale (POS): where the retail transactions takes place along with other functions belonging to the business.
* Search engine optimization (SEO): improving quality and quantity of website traffic to a website or web page from search engine.
* Sponsor: one of the co-owners of the restaurant and the main person to report for this project.

# 2. References
* Menufy: https://support.menufy.com/hc/en-us
* McDonalds: https://www.mcdonalds.com/us/en-us.html
* Olive Garden: https://www.olivegarden.com/home
* Red Lobster: https://www.redlobster.com/
* Florida's statues: http://www.leg.state.fl.us/statutes/
* Florida's laws: http://laws.flrules.org/

# 3. Specific requirements
* #19, Website Security: Website's connection security shall be verified by valid certificate and payment security is verified through a Level 1 Payment Card Industry Data Security Standard Compliant Service Provider. CON-1: Available technologies, tools, languages, and databases involved in the website must work alongside Menufy's platform. (Nonfunctional Requirement).
* #14, Website’s Page Load Time: Any page in the website must load within 2 seconds. Use Case: 001-0001: Customer using restaurant website to perform tasks. (Nonfunctional Requirement).
* #10, Customer Browser Menu (Functional): The system shall show items from cart after the customers add items from the menu. Use Case: 001-0003: Menu Browsing. (Functional Requirement).
* #9, Authenticate Owner: The website shall authenticate owner through Menufy through user/password login before access to restaurant information and changes. Use Case: 001-0004: Owner using the website to perform tasks with certain privileges. (Business Requirement).
* #11, Customer Order Checkout: If a customer clicks confirmation button for cart, website shall display labels and textboxes regarding financial information awaiting customer input. Use Case: 001-0002: Order Confirmation. (Functional Requirement).
* #12, Website Error: If the website is not functional, the website shall display the Error page. Use Case: 001-0001: Customer using restaurant website to perform tasks. (Functional Requirement)
* #18, Order Confirmation: If the customer provides the correct information to the Order Confirmation page, the website shall show a receipt to the customer. Else, customer will be required to input information again if the inputs are wrong. User Case: 001-0002: Order Confirmation. (Functional Requirements).
* #17, Email List Verification: If the customer signs up for the email list, the customer shall receive the standard introductory email sent to new mailing list recipients. User story: As a customer, I want to keep my information sent to the recipient private so I cannot worry about security issues. (Functional Requirements) (Nonfunctional Requirements).
* #16, Opt-in Email List: Customer may opt-in to the email list after inputting the first name, last name, and email from the website's Email popup. Use Case: 001-0003: Menu Browsing. (Functional Requirements).
* #20, Owner Website Login Attempts: The owner must not exceed 5 times to use special permissions on the website. If exceed, contact support involved. Use Case: 001-0004: Owner using the website to perform tasks with certain privileges. (Nonfunctional Requirements).
* #21, Customer’s Gift Certificate: Customer shall purchase gift certificates from the websites through popup form and is added to cart. CON-1. Maximum amount for per gift certificate issued by the restaurant can be only $100. CON-2. Each certificate includes recipient name and sender name. CON-3. Necessary physical copies of gift certificates are available for pickup at restaurants. (Functional Requirements) (Constraints).
* #22, Customer Reservation: Through the calendar functionality on the website, the customer shall set up a reservation by clicking the selected time, date, phone number, and/or email for notification. If there is a conflict, the customer will be notified and will set up another reservation. Use Case: 001-0004: Reservation. (Functional Requirements).
* #23, Website Map: The website shall redirect the customer to Google Maps in another tab after the customer clicks either the address or map. Use Case: 001-0001: Customer using restaurant website to perform tasks. (Functional Requirements).
* #24, Modify Menu: The website shall provide the updated version of the menu after the owner modifies the menu. Use Case: 001-0004: Owner using the website to perform tasks with certain privileges. (Functional Requirements).
* #25, Group Order: The website shall allow for multiple customers to browse the menu in their individual devices through a provided link from the organizer after clicking Group Order. Use Case: Menu Browsing: 001-0003. (Functional Requirements).
* #26, Special Considerations Meals: The website shall update the meal through confirmation page after allowing customers to write messages regarding the food preparation. Use Case: 001-0003: Menu Browsing. (Functional Requirements).
* #27, Save Financial Information: Customers shall save financial information to authorized third party platforms through the website after redirect to login to said platforms. Use Story: As a customer, I would like to save my financial information to streamline the ordering process. (Functional Requirements).
* #28, Reviewing: The website send confirmation message after user sends anonymous reviews or messages. User Story: As a customer, I want to voice my opinions so I can get better service. (Functional Requirements).

![usecasetry](https://user-images.githubusercontent.com/119522861/235573405-dc0042ef-080b-420e-a7e0-2045389d5e32.jpg)

# 4. Verification 
To check if we build the system right, we will test individual units, then integration testing, and lastly system testing. First, we check HTML and CSS to make sure the elements and webpage styles are shown and work. Interaction in the webpages will be done in JavaScript.
# 5. Appendices
## 5.1 Assumptions and dependencies
* The website must be compatible with Menufy ordering system. 
* User must have a device and connect to the internet.
## 5.2 Acronyms and abbreviations
* Point of sale (POS)
* Search Engine Optimization (SEO)


