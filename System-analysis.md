Welcome to the FamilEat wiki!
# [Initiation Document](https://github.com/Segev955/FamilEat/files/10433698/default.pdf)
### Who is the system intended for
People who wish to stay or host a Shabbat/holiday dinner (single soldiers, military personnel...).
### Permissions:
host, hosted, developer. (Personal permission for each user for a personal profile).
### A short description of the proposed system (significant processes)
A system that will communicate between people.<br>
Individuals for families who want to host.<br>
Every holiday and sometimes on Saturdays we hear about lonely soldiers, people who have lost contact with family,
Or just people who are lonely for some reason.<br>
That's why we intend to create software that, according to a database, will cross-reference guest seekers with people
The lonely so that no one is left alone!<br>
### Significant processes:
• Registration in the system as a host/guest.<br>
• Connecting to the system as a host/guest.<br>
• Uploading a new meal to the host.<br>
• Showing the meals available to the guest.<br>
• Requests to join the meal, confirmation of guests, and communication between hosts and guests.<br>
### Possible problems:
* Security and user authentication.<br>
* Synchronize multiple requests to the database.<br>
* Privacy for personal information.<br>


# [Document of Requirements](https://github.com/Segev955/FamilEat/files/10433695/FamilEat.pdf)

The rest of the data is managed in a real-time database, each user, dinner, and request receives a unique identifier for them. User information is saved under the "Users" category, meals are saved under the "Dinners" category, and joining requests are saved under the "Requests" category.
<img src="https://user-images.githubusercontent.com/86108478/212865802-18176433-eaa1-4ef9-8120-8a6555791487.png" width="800" height="250"><br>
<img src="https://user-images.githubusercontent.com/86108478/212866184-757b188d-9442-4f5c-be95-49432ba31691.png" width="800" height="400"><br>
<img src="https://user-images.githubusercontent.com/86108478/212866732-3c892988-4331-4eb4-a116-bbfc433cc04c.png" width="800" height="350"><br>
<img src="https://user-images.githubusercontent.com/86108478/212867091-0088fd6b-1ce3-4a74-90b9-e92e5fa31f8e.png" width="800" height="350"><br>
<img src="https://user-images.githubusercontent.com/86108478/212867301-c95bdfb1-5c3f-4761-be1a-05c36cdd71fa.png" width="800" height="150"><br>

# [Analysis Document](https://github.com/Segev955/FamilEat/files/10433796/default.pdf)
### Use case Diagram<br>
<img src="https://user-images.githubusercontent.com/86108478/212871824-485474e5-5f7b-4843-a2d1-2103afd06aea.png" width="450" height="800"><br>
### Class Diagram<br>
<img src="https://user-images.githubusercontent.com/86108478/212872592-776bf6da-3530-4c5d-8946-998cf93e3d1f.png" width="500" height="500"><br><br>
Dinner Class includes information about the meal, such as ID, host user ID, title, rating, quantity, image,
Details, kosher and address. <br>The request class includes information about the request, such as ID, host user ID, ID
Guest user and date and time of the request. <br>The user class includes information about the user, such as their full name, email,
Date of birth, gender, user type, rating and number of rates.<br>
Dinner Class has methods for getting and setting the ID, host user ID, title, rating, quantity, image, details,
Kosher and address. <br>It also has methods for checking the title, date and time and the number of available seats for the meal
tonight, as well as methods for checking whether the meal is available, relevant to a specific date, requested or accepted by a user
specific and graded. by a specific user. <br>The Dinner class also has methods for sending group messages, clearing the chat,
Request, accept or remove a user and delete the dinner according to his ID card or his photo.<br><br>
The Request class has methods for receiving and setting the ID, the host user ID, the guest user ID,
and date and time of the request. <br>It also has methods for deleting requests by dinner ID and guest ID, or by ID
Dinner only.<br><br>
The User class has methods to receive and determine the full name, email, date of birth, gender, user type, rating
and the number of rates. <br>It also has methods for checking the user's full name, email, password and date of birth,
and to receive the full name of the user according to his ID card. <br>The User class also has a user rating method.<br>
### Object Diagram<br>
<img src="https://user-images.githubusercontent.com/86108478/212872808-57c3d1da-1bde-4702-9ffa-9b93035bfb66.png" width="800" height="300"><br>
This object diagram shows a user object named "user1" with the corresponding attributes and values for a full name,
email, date, gender, type, rating and rates. <br>It also displays a meal object named "dinner" with the properties and values
Suitable for hostUid, ID, title, rating, quantity, image, details, kosher and address. <br>Finally, it displays an object
A request named "request1" with the appropriate attributes and values for hostUid, requestId, and guestUid. <br>The diagram shows
Also the relationships between the objects, when the user object is connected to the request object and the dinner object
is also attached to the request object.<br>
The Dinner object is connected to the Request object because the Request object usually includes a Dinner object
In other words, the Request object represents a request to join a specific dinner, so it would make sense to include an object connection
Request for a dinner object.<br>
### Activity Diagram<br>
<img src="https://user-images.githubusercontent.com/86108478/212872999-87a66fd6-ade9-4562-a064-3c96efd11790.png" width="500" height="400"><br>
This activity diagram shows the process of searching for available meals in FamilyEat, selecting a meal, and editing the details
If the user is the host or sending a request to join the meal if the user is a guest. <br>If the search results do not
were found or the edit or request was not successful, the user is presented with an error message and asked to try again.<br> 
After completion process, the user is returned to the home screen.<br>
### Sequence Diagram<br>
<img src="https://user-images.githubusercontent.com/86108478/212873183-ca1d0efd-b7e4-4401-bd49-ec330f9bb5cc.png" width="800" height="300"><br>
This sequence diagram shows the process of creating a dinner party, sending a request to join that dinner party
and receiving approval for the request.<br>The user initiates the process by creating a dinner and specifying its details.<br>Dinner class
Accepts this request and creates a request object with the necessary information.<br>The Request class adds the request to the list
The requests for the appropriate dinner.<br>Dinner class (confirms the request and sends a confirmation to the user.<br>department
Request sends a message to the user indicating the status of the request.<br>
### State Machine Diagram<br>
<img src="https://user-images.githubusercontent.com/86108478/212873509-cd4b7dbd-d6ba-41f3-87d7-77ce027559e6.png" width="400" height="500"><br>
To create a State Machine diagram for FamilEat, we will consider the "Booking" entity as an object
variable. This is because the invitation can be in different states depending on the actions taken by the host and the guest.<br>
For example, an invitation can be in a "pending" state when the guest has sent a request to join dinner, but the host
Has not yet approved or rejected the request. An invitation can also be in a "confirmed" state when the host has accepted the request and the guest
confirmed his presence. And a reservation can be in "cancelled" state when the host or guest decides to cancel the reservation.<br>
This diagram shows that a request can go from a "pending" state to a "confirmed" state when the host approves the request.<br>
It can also switch from "confirmed" mode to "confirmed" mode when the guest confirms their presence.<br> 
And he can switch from "confirmed" mode to the "cancelled" state when the host rejects the request.<br>
Finally, it can go from "confirmed" state to "cancelled" state when the host or guest cancels the reservation.<br>

### ERD<br>
<img src="https://user-images.githubusercontent.com/86108478/212873942-68d4962a-1ee6-46e9-9199-51799a9f9819.png" width="300" height="800"><br>
This ERD is in NF3 because all attributes in tables depend on the primary key of that table, and there are no dependencies
Transitive (ie, no non-primary key attribute depends on another non-primary key attribute).<br> 
Otherwise, each table contains only the necessary information about a particular entity (for example, the user rating and rates are stored
in the user table, instead of depending on another attribute such as the user type. This ensures that the data is organized
efficiently and avoid redundancy.<br>
In the original three classes, dinner and request both had attributes that referenced the user class. In order to
To normalize the ERD to NF3, we split the dinner rates and requests into multiple tables and removed the references
directly to the user class.<br>
We added two more tables, Availability and Order, to represent the relationships between Dinner, Request and Form User
more normalized.<br>
The availability table represents the dates and times when dinner is available, and is attached to the dining table
Using the foreign key dinnerId .this allows each dinner to have multiple availability times, and for users to see
What dinners are available on a certain date and time.<br>
The requests table now only contains the requestId and the hostUid, which represents the user who made the request. Future
guestUid passed to the reservation table, which connects the request table to the dining table using the foreign key
dinnerId, and the user table through the guestUid foreign key. This allows multiple users to request to join
for the same dinner, and each request will be uniquely identified by the requestId.<br>
By separating the attributes and relationships into multiple tables, the ERD is now in third normal form (NF3), meaning that all
The attributes in the tables depend on the primary key, and there are no transitive dependencies between non-key attributes.<br>


