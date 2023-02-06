# Tariff  
### Tariff is Artemis's module that maintains Airfare.
-------------------
## Tariff creation   

## General section 

## Parameters in the General section
* __Airline__ - Dropdown that configures Airline registers tariff.
* __Tariff Name__ - Free text format that sets Tariff's name for easy searching.
* __Tariff Category__ - Dropdown that categorizes as Draft/Any/Final mode. e.g., if you save a tariff as the final mode, it will be considered as the final version of the tariff.
* __Cabin Class__ - Dropdown that configures cabin class. You can choose economy/Premium Economy/Business/First class as of now. 
* __Ticketing POS__ - POS means the point of sales. The dropdown configures which sales office(EIHON in ASIS system). You can choose Kanto/Fukuoka/Nagoya/Osaka as of now.
* __Trip type__ - Radio button to choose One way or Round trip.
* __PAX Type Exclusive__ - Dropdown that sets the specific condition in fares. You can choose Youth/Student/Student Studying Abroad/Nationality as of now.
e.g., If you choose a student, this tariff will be shown only for students. 
* __Nationality__ - Dropdown to specify nationality. You can choose Iceland/India/Japan/Korea for now.
e.g., If you choose Indian, this fare will not be shown other than Indian. 
* __Minimum pax__ - Set minimum number of the person 
* __Booking Start Date__ - Set the range of the booking date. It has dd-mm-yyyy input format, appears a calendar to choose a date.  
* __Booking End Date__ -  Set the range of the booking date. It has dd-mm-yyyy input format, appears a calendar to choose a date.
* __Status__ - Radio button to choose Active or Inactive status. e.g., if you don't want to use tariff, you can set the status as inactive. The fate will be inactivated. 
* __Remarks__ - Memo. Free text format. 
* __Evidence__ - You can upload the evidence of fare agreement with suppliers such as PDF, word files, etc.
----------------------
## Fare section
   
## Parameters in the Fare section 
* __Currency__ - Dropdown that configures currency used in airfare. You can choose Japanese Yen/Dollar/Euro/Rupee.
* __Fare Calculation Rule__ - Radio buttons that choose either International Rule or LCC Rule.
* __Fare Pattern__ - Radio buttons that choose either Date or Season Code.
* __Fare configuration__ - Table that sets the booking class and rate based on the date range.
  * You can set Adult/Child/Infant as separate taps.
  * Select the dates range "Date From" and "Date to."
  * You can input the booking class and how much the rate will be.　
  * You can also set the airfare for children and infants as a percentage of the adult fare.
  * You can add multiple booking classes and airfare if you click   **+**   button.
----------------------
## On-Day section

## Parameters in the On-day section 
* __Currency__ - Dropdown that configures currency used in airfare. You can choose Japanese Yen/Dollar/Euro/Rupee.
* __Going on-day__ - Checkbox for going on-day. It is kind of active/inactive flag for going on day section.
* __Going On-day configuration__ - Table configures additional charges for a specific date. 
  * e.g., You can set Adult/Child/Infant as separate taps.
  * Select the dates range "Date From" and "Date to."
  * Select DOW from Monday to Sunday　
  * You can put on-day charge. 
  * You can add multiple settings to click   **+**   button.
  * You can delete settings to click  **-** button 
  * You can also set the airfare for children and infants as a percentage of the adult fare.
* __Return on-day__ - Checkbox for return on-day. It seems that this sets additional charges on the return trips for active/inactive flag.         
* __Return on-day configuration__ - Table configures additional charges for a specific date. 
  * e.g., You can set Adult/Child/Infant as separate taps.
  * Select the dates range "Date From" and "Date to."
  * Select DOW from Monday to Sunday　
  * You can choose date apply on on-day charge from Date applied dropdown.
  * You can put on-day charge. 
  * You can add multiple settings to click   **+**   button.
  * You can delete settings to click  **-** button 
  * You can also set the on-day charge for children and infants as a percentage of the adult fare.      
----------------------
## Sector charge section     
##### Definition of the sector - The section from a flight's departure until it stops at another location. The same meaning as leg. 

## Parameters in the Sector charge section  
* __Currency__ - Dropdown that configures currency used in airfare. You can choose Japanese Yen/Dollar/Euro/Rupee.
* __Airline__ - Dropdown that configures airline.
* __Sector charge configuration__ - The table configures details of the sector charge
  * e.g., You can set Adult/Child/Infant as separate taps.
  * Able to add origin and destination.
  * Able to configure booking class and sector charges.
  * You can add multiple settings to click   **+**   button.
  * You can delete settings to click  **-** button 
  * You can also set the sector charge for children and infants as a percentage of the adult fare.  
------------------------------------
## Add-on section     
##### Definition of Add-on - HIS's commission setting.

## Parameters in the Add-on section 
* __Currency__ - Dropdown that configures currency used in airfare. You can choose Japanese Yen/Dollar/Euro/Rupee.
* __Airline__ - Dropdown that configures airline for Add-on charges. 
* __Add-on configuration__ - The table configures details of the Add-on 
  * e.g., You can set Adult/Child/Infant as separate taps.
  * Able to add origin and destination.
  * Able to configure booking class and Add-on charges.
  * You can add multiple settings to click   **+**   button.
  * You can delete settings to click  **-** button 
  * You can also set the sector charge for children and infants as a percentage of the adult fare. 
-----------------------------------------------
## Cover City Charge
##### Definition of the cover city - Some cities require charge City charges like tax when you pass through your itinerary.

## Parameters in the Cover city charge section 
* __Currency__ - Dropdown that configures currency used in airfare. You can choose Japanese Yen/Dollar/Euro/Rupee. 
* __Cover city charge configuration__ - The table configures details of the Cover city charge
  * e.g., You can Add cities and set cover city charge for ADT/CHD/INF.
  * You can add multiple settings to click   **+**   button.
  * You can also set the sector charge for children and infants as a percentage of the adult fare.
-----------------------------------------------
## Specific Flight Charge
##### Definition of the specific flight charge - Some flights require a charge when you use them.

## Parameters in the Specific Flight Charge section 
* __Currency__ - Dropdown that configures currency used in airfare. You can choose Japanese Yen/Dollar/Euro/Rupee. 
* __Specific Flight Charge configuration__ - The table configures details of the Specific Flight Charge
  * e.g., You can Add cities and set the specific flight charge for ADT/CHD/INF as separate tabs.
  * You can set the date range as "Date from" and "Date to". 
  * You can configure Flight numbers(flight numbers without carrier code) and Charges. 
  * You can add multiple settings to click   **+**   button.
  * You can also set the sector charge for children and infants as a percentage of the adult fare.
-----------------------------------------------
## Stopover Charge
##### Definition of the Stopover charge - Charges for a short stay(usually more than 24 hours) in some place while your itinerary. 

## Parameters in the Stopover charge section 
* __Currency__ - Dropdown that configures currency used in airfare. You can choose Japanese Yen/Dollar/Euro/Rupee. 
* __Stopover Charge configuration__ - The table configures details of the Stopover Charge.
  * Radio buttons as Enable or Disable for stopover charge
  * You can set the Time, ADT/CHD/INF
  * You can add multiple settings to click   **+**   button.
  * You can also set the sector charge for children and infants as a percentage of the adult fare.
-----------------------------------------------------
## BuyUp Charge
##### Definition of the Buyup charge - charges to upgrade the seat.
       
## Parameters in the Buyup charge 
* __Currency__ - Dropdown that configures currency used in airfare. You can choose Japanese Yen/Dollar/Euro/Rupee. 
* __Stopover Charge configuration__ - The table configures details of the Stopover Charge.
  * Radio buttons as Enable or Disable for stopover charge
  * You can set the Time, ADT/CHD/INF
  * You can add multiple settings to click   **+**   button.
  * You can also set the sector charge for children and infants as a percentage of the adult fare.
-----------------------------------------------------
## Rule


--------------------------------------------
## Black Out
##### Definition of the Black out - Specific dates when rates will not be sold. 

## Parameters in the Black out
* __Radio buttons to configure whether it is going or returning way.__ 
* __Configuration of Booking class with text form. You can put the booking class.__
* __You can set the Date range for a blackout as a calendar form.__
* __Dropdown to configure Arrival at Rogin/XX/XX/XX as of now.??????????????__ 
  * You can add multiple settings to click   **+**   button.
-------------------------------------------------
## Ticketing Limit
check details later

----------------------------------------------------
## Change
##### Usage of change section - configuring rules between employees

## Parameters in the Black out 
* __Enable/Disable__ - Radio buttons to configure whether it is enabled or disabled.
* ??Free text format to communicate with other employees.

---------------------------------------------------
## Cancel

## Parameters in the Cancel section
* __Currency__ - Dropdown that configures currency used in airfare. You can choose Japanese Yen/Dollar/Euro/Rupee. 
* __Refundable/Non-refundable__ - Radio buttons to configure whether it is refundable or Non-refundable. If a tariff is non-refundable, you cant configure details here. 
* __Booking Class__ - you can put booking class here
* __Cancel configuration__ - The table configures cancellation policies and charge details. Also, You can set it whether it is before or after departure. 
  * e.g., If you want to set a policy that 50% of cancellation fee before 3 days of departure.  You can put number "3" in the before departure table and put the amount of the cancellation charge.
  * e.g., If you want to set a policy after departure, you can set it as two different cases separately. 
      1. Contact - The Customer contact wherever flight ticket-related places(the airline, HIS, etc) and notify to cancel the ticket after departure.    
      2. No Show - The customer didn't show up at the airport and was never contacted. 
  * Children/Infant - You can also set the cancellation charge for children and infants as a percentage of the adult fare.
--------------------------------------------------------
## Route

## Parameters in the Route section　
* __Origin__ - Dropdown to add departure city. You can set it via a template to add multiple cities at once.
* __Connect__ - Dropdown to add transfer city for transfers. You can set it via a template to add multiple cities at once. Also, you can add more cities through  ** + ** button.   
* __Destination__ - Dropdown to add Arrival(destination) city. You can set it via a template to add multiple cities at once.. 
* __Max connection__ - The number of transfers you can put here.
* __International booking class/Onto booking class__ - need to check later.
---------------------------------------------------------------
## Open Jaw
##### Definition of the open jaw - open-jaw flights are variations on multi-city flights. For example, an open-jaw itinerary could go from NYC to London, and then from Paris back to NYC. Open-jaw flights allow travelers to see two destinations in one trip without backtracking to the initial destination to catch their flight home. There are similar cases called double open jaw, and destination open jaw. 

## Parameters in the Open jaw section
* __Origin__ - Dropdown to add departure city. You can set it via a template to add multiple cities at once.
* __Destination Grop__ - Dropdown to add destination city. You can set it via a template to add multiple cities at once.
--------------------------------------------------------------








 
 


　

     
 

   
  
  
      

