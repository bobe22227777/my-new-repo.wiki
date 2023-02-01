# Inventory Management
### Inventory Management is Artemis's module that maintains seat inventory.
-------------------
## Create Inventory   
* You can choose Real or Dummy inventory with the radio button.          
  * Real - Creating actual existing seats inventory agreed upon with suppliers.          
  * Dummy - Creating dummy inventory for long-term use before actual agreement based on trust and assumption with suppliers.           
    System users can create Block ID and link it with a dummy inventory after an actual agreement.

## Parameters in the Create inventory section
* Carrier Code - Dropdown that configures carrier code.
* Supplier Code - Dropdown that configures supplier code. What is the difference between carrier code? Check this later. 
* Cabin Class - Dropdown that configures cabin class as Economy/Premium Economy/Business/First. 
* Reservation GDS - Dropdown that configures GDS used for booking.   
* Trip type - Dropdown that configures Round-trip/One-way/Pattern.
>
>
* Flight Infor - Table configures inventory details as below.   
    * Trip type - Automatically select the same trip type that you specified in the trip type parameter. 
    * Day - you can put day details. e.g. first day of flight, you can put as 0.  Need to check more details later.    
    * Segment No. - Text form to configure segment number.    
    * Flight No. - Text form to configure segment number.         
    * Origin - Dropdown that configures origin city.         
    * Destination - Dropdown that configures destination city.         
    * Next day Arrival - If the arrival date is different from the departure date, you can select -1/0/1/2.              
    * Add row - you can add a row to put more flight details.         
> 
>
* Selling Date Range - Calendar form to set the date range for sale as "From" and "To".
> 
>
* Departure Date Range - Calendar form to configure the exact dates have flights. You can set the date range, Days as Mon-Fri, and multiple dates here.  
    * From, to - Calendar form to set the date range.
    * Days - Configures flight schedule with days.
    * Multiple dates - You can set multiple dates, not just range. 
>
>
* Inventory Info - The parameter to configure physical capacity and release days.
    * Physical Capacity - You can put the number of seats
    * Release Days - The date on which the seats specified in Physical Capacity will be available for sale. Calculate and enter the number of days before departure. For example, if sales begin 28 days before departure, enter 28.
    * Excluding weekends & Holidays - You can exclude weekends and holidays when you put the calculated number in release days if you check this.


 
