This page contains the details of the example application based on the platform app.

##Short description
The example application is a simple lunch dishes order application for mobile phones, where you can select and order a main dish with side dishes. The login provider should be the company SSO, if it has an OAuth2 interface. The order period is closed on the lunch day at 10 o'clock.

In this application there are two user interfaces:
* for the kitchen employer to add the new dishes and list the orders
This interface will be used from a desktop computer or a larger screen touch device
* for the hungry EPAM colleagues, who can order lunch
This interface should be designed for mobile devices with smaller screens

##Example data for a day
* Main dish #1: Chicken with mozzarella
 * Side dish #1.1: steak potatoes
 * Side dish #1.2: Fresh green salad
* Main dish #2: Green pea stew with luncheon a la Stefania

##Use cases
###Administration

1. The kitchen employer set up the dishes for a day, then open the order period.
Idea: The already added dishes could be selected from a list. This list should be editable to correct misspellings.
2. The current state of the order could be checked during the order period.
3. The order period will be closed automatically or can be closed manually, if necessary.
4. The administrator can add new orders with every required personal data, if necessary. (_Second phase_)
5. The orders are available in a list with ordered meal and the ordering person’s data.
6. The orders can be marked as “delivered” when it is served.

###Meal order

1. The user log in when they start to use the system first or their session is expired.
2. The user can see every dishes orderable grouped by date.
Idea: The user can get a notification if the menu of a new day is available.
3. The user can select and send the order.
4. The user can pay the order using credit card. (_Second phase_)
5. The user gets an acknowledge of the order.
6. The user gets a notification that the meal can be picked up.
7. The user picks up the ordered dishes. They can pay at this time too.
