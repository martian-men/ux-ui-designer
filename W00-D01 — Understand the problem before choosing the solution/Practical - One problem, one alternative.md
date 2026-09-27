## **Inspect booking screen**

![[original_booking_screen.png]]

### User's intended goal
The user's goal is to reserve a table at a restaurant for a certain number of guests on a specific date and time.

### One possible obstacle
The user has no clue whether there are tables available at the chosen restaurant, for the selected date and time, until  the confirmation email is received.

### What is directly visible or otherwise supported
To reserve a table, the user can register a full name, a phone number, an email address, choose a restaurant, pick a date, type a time, specify the number of guests and notify about a special occasion. In addition, a consent for data use may be provided and an confirmation email is sent to the user. 

### What you are assuming
- The confirmation email contains all the necessary information about the reservation.
- The data use consent is mandatory.
- Not all the fields in the form are required. 
- The availability checking process until the confirmation email is received is slow.

## **Frame the problem**
My provisional hypothesis is that a user might have a bad experience if the entire process ends with a notification about unavailable tables at the restaurant for the initially scheduled date and time. In this situation, to try to reserve a table again, the user is required to repeat the entire registration process, which could be perceived as a waste of time. 

## Sketch one alternative

![[alternative_booking_screen.png]]

- This change might help because the unavailable dates and times are visually registered in an interactive calendar. Therefore, when the user selects a date and time, they'll know in advance that is available. The confirmation email would only contain additional information about the reservation. 
- This could fail if the restaurant doesn´t have a digital registry of the already confirmed reservations.

## Explain and question it

1. Who is trying to do what?
	A user is trying to reserve a table at a restaurant branch for a specific date and time.
2. What obstacle have you identified?
	The user is unaware of the table availability before a branch, date and time are chosen. 
3. What supports that claim, and what remains uncertain?
	The obstacle is supported by the informational message above the registration form. I'm assuming that the availability checking process until the confirmation email is received is slow.
4. What change are you proposing, and why?
	I'm proposing to add a calendar, so the availability of tables can be confirmed by the user in advance. 
5. What finding would make you reconsider?
	If there is no digital source from which the confirmed reservations can be retrieved, the calendar would require much more technical effort than expected.
6. Things I would need to know to choose my solution:
	1. Digital registration of confirmed reservations
	2. Current user experience perception with the confirmation email process
	3. If the target audience of the restaurant may be affected by a visual representation of the table availability.


