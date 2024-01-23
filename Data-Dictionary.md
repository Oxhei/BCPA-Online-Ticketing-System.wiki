<html>
<body>
<!--StartFragment--><google-sheets-html-origin><style type="text/css"><!--td {border: 1px solid #cccccc;}br {mso-data-placement:same-cell;}--></style>
Data Element | Data Type | Description | Source | Usage Notes | Constraints | Relationships
-- | -- | -- | -- | -- | -- | --
Account ID | Integer | Unique identifier for a customer or agent account. | Customer registration form, Agent onboarding process. | Primary key for all other tables. | Not null, positive integer. | One-to-many with Customer and Agent tables.
Account Type | String | Indicates whether the account is for a customer ("customer") or agent ("agent"). | Customer registration form, Agent onboarding process. | Not null, either "customer" or "agent". |   | One-to-many with Customer and Agent tables.
Password | String (Hashed) | Secret code for user authentication. | Customer registration form, Agent onboarding process. | Not null, minimum length of 8 characters. | Must be stored securely using hashing and salting. | One-to-one with Customer and Agent tables.
First Name | String | Customer's first name. | Customer registration form. | Not null, alphabetic characters. | One-to-one with Customer table. |  
Last Name | String | Customer's last name. | Customer registration form. | Not null, alphabetic characters. | One-to-one with Customer table. |  
Email Address | String | Customer's email address for communication. | Customer registration form. | Not null, valid email format. | One-to-one with Customer table. |  
Phone Number | String | Customer's phone number for contact. | Customer registration form. | Valid phone number format. | One-to-one with Customer table. |  
Agent Name | String | Full name of the agent. | Agent onboarding process. | Not null, alphabetic characters. | One-to-one with Agent table. |  
Assigned Branch | String | Branch office location of the agent. | Agent onboarding process. | Not null, valid branch name. | One-to-one with Agent table. |  
Commission Rate | Decimal | Percentage of ticket price paid to the agent for sales. | Agent contract. | Not null, percentage between 0 and 100. | One-to-one with Agent table. |  
Event ID | Integer | Unique identifier for an event. | Event schedule system. | Not null, positive integer. | Primary key for Event table. | One-to-many with Event, Performance, and Order tables.
Event Title | String | Title or name of the event. | Event schedule system. | Not null, descriptive text. | One-to-one with Event table. |  
Event Description | Text | Detailed description of the event content. | Event schedule system. | Optional, rich text format. | One-to-one with Event table. |  
Event Genre | String | Category of the event (e.g., music, theater, dance). | Event schedule system. | Not null, valid genre category. | One-to-one with Event table. |  
Start Date | Date | Date of the event's first performance. | Event schedule system. | Not null, valid date format. | One-to-many with Performance table. |  
End Date | Date (Optional) | Date of the event's last performance (if multi-day). | Event schedule system. | Optional, valid date format. | One-to-many with Performance table. |  
Performance ID | Integer | Unique identifier for a specific performance of an event. | Event schedule system. | Not null, positive integer. | Primary key for Performance table. | One-to-many with Performance and Order tables.
Performance Date | Date | Date of this specific performance within the event. | Event schedule system. | Not null, valid date format. | One-to-one with Performance table. | Many-to-one with Event table.
Performance Time | Time | Start time of the performance. | Event schedule system. | Not null, valid time format. | One-to-one with Performance table. | Many-to-one with Event table.
Venue | String | Name of the venue where the performance takes place. | Event schedule system. | Not null, valid venue name. | One-to-one with Performance table. |  
Reserved Seat | Boolean | Indicates whether a seat has been purchased and cannot be purchased by another customer or agent. | Order table, Seating chart | Identifies unavailable seats for |   |  

<!--EndFragment-->
</body>
</html>