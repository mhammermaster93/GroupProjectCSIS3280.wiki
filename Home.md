Welcome to the GroupProjectCSIS3280 wiki!
## 1.	Project description
Responsibilities of group members:
Ewa Ferens: Database design, SQL file, UML diagrams



##  2. Database
### 2.1. EER  Modeling Diagram

### 2.2. ER-Model Mapping to Database Relational Schema:
User(userId, password, userType, name, address, postalCode, city, country, dob, email, phone),
Reservation (reservationNr, userId*,  startDate, endDate, paymentDate)
Room (roomNr, type)
Service (serviceNr, type, price)
Reservation _involves_room (roomNr*, reservationNr*)
Reservation_includes_service (serviceNr*, reservationNr*)
Notes: primary key , * foreign key
### 2.2	 Data Types (Domain) and Constraints:
      userId : TINYINT(6) 
      password: VARCHAR(20) 
      userType: VARCHAR(20)     
      name: VARCHAR(40)  
      address: VARCHAR (50)   
      postalCode: VARCHAR(8)  
      city VARCHAR(20)
      country: VARCHAR(20)   
      email: VARCHAR(20)  
      phone: VARCHAR(20)
      dob: DATE
      reservationNr: INT()
      startDate: DATE
      endDate: DATE
      finalPrice: DECIMAL (4,2)
      paymentDate: DATE
      roomNr VARCHAR(4)
      Room.type: VARCHAR(20)
      ServiceNr: VARCHAR (4)
      Service.type: VARCHAR(20)
      Service.price: DECIMAL (4,2)
      Notes:  All data constrained: NOT NULL
## 3. UML diagrams for Hotel Booking Application
### 3.1. Use case diagram
See Documentation.
### 3.2. Class diagram with navigability arrows 
See Documentation.
### 3.3. Class diagrams with attributes and methods
See Documentation.
## 4. Meeting minutes

## 5. User manual


## References
