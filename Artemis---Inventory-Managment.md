# Inventory Management
### Inventory Management is Artemis's module that maintains seat inventory.
-------------------
## Create Inventory   
*You can choose Real or Dummy inventory with the radio button.
Real - Creating actual existing seats inventory agreed upon with suppliers.
Dummy - Creating dummy inventory for long-term use before actual agreement based on trust with suppliers. 
System users can create Block ID and link it with a dummy inventory after an actual agreement.

## Parameters in the Create inventory section
* Carrier Code - Dropdown that configures carrier code.
* Supplier Code - Dropdown that configures supplier code. what is difference from carrier code? Check this later. 
* Tariff Category - Dropdown that categorizes as Draft/Any/Final mode. e.g., if you save a tariff as the final mode, it will be considered as the final version of the tariff.
* Cabin Class - Dropdown that configures cabin class. You can choose economy/Premium Economy/Business/First class as of now. 
* Ticketing POS - POS means the point of sales. The dropdown configures which sales office(EIHON in ASIS system). You can choose Kanto/Fukuoka/Nagoya/Osaka as of now.
* Trip type - Radio button to choose One way or Round trip.
* PAX Type Exclusive - Dropdown that sets the specific condition in fares. You can choose Youth/Student/Student Studying Abroad/Nationality as of now.
e.g., If you choose a student, this tariff will be shown only for students. 
* Nationality - Dropdown to specify nationality. You can choose Iceland/India/Japan/Korea for now.
e.g., If you choose Indian, this fare will not be shown other than Indian. 
* Minimum pax - Set minimum number of the person 
* Booking Start Date - Set the range of the booking date. It has dd-mm-yyyy input format, appears a calendar to choose a date.  
* Booking End Date -  Set the range of the booking date. It has dd-mm-yyyy input format, appears a calendar to choose a date.
* Status - Radio button to choose Active or Inactive status. e.g., if you don't want to use tariff, you can set the status as inactive. The fate will be inactivated. 
* Remarks - Memo. Free text format. 
* Evidence - You can upload the evidence of fare agreement with suppliers such as PDF, word files, etc.
----------------------
## Fare section
   
## Parameters in the Fare section 
* Currency - Dropdown that configures currency used in airfare. You can choose Japanese Yen/Dollar/Euro/Rupee.
* Fare Calculation Rule - Radio buttons that choose either International Rule or LCC Rule.
* Fare Pattern - Radio buttons that choose either Date or Season Code.
* Fare configuration - Table that sets the booking class and rate based on the date range.
##### e.g., You can set Adult/Child/Infant as separate taps.
##### Select the dates range "Date From" and "Date to."
##### You can input the booking class and how much the rate will be.　
##### You can also set the airfare for children and infants as a percentage of the adult fare.
##### You can add multiple booking classes and airfare if you click   **+**   button.
----------------------