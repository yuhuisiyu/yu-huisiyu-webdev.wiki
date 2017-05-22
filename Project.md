Web Development Project Description


Provide a 300 to 500 word description of your project


    For our web development project, we want to design a food delivery system based on the current restaurant database from Yelp api. This delivery system will contain three users: Restaurant, Customer and Delivery Man. After customer send an order to restaurant, delivery man will start the delivering process when the order is ready to pick up. Only customers and restaurants are able to comment or rank. 


    Users will be able to search for their favourite restaurants, view the menu, order dashes provided by the restaurant they selected. To order dashes, they are able to add dashes into cart and edit the amount of dishes, delete one specific dishes, or clear the cart. After selecting dashes, users can place order, then an order review will be shown. At this time, users are allowed to edit their information or their current order. After confirming order, delivery process can be tracked by users. The order history won’t show until the orders are completed. After enjoying dashes, users can rank or comment the restaurants. Users also can reorder the dashes if they want. 


    All the restaurants data will be fetched from Yelp api. By acquiring users’ GPS coordinate, restaurants in a certain range will be shown on the user’s interface. Restaurants are able to edit their menus posted online. When customer send order to them, they are able to accept or cancel the order. When the dashes are ready, orders will be posted online and wait for delivery man to pick up. After completing the order, restaurants are able to rank or comment the delivery man.


    Delivery men are able to see orders posted by restaurants in a certain range and decide which order to pick up. While picking up the order, delivery men are able to update their status as On the way”; After the delivery, delivery men are able to update their status as “Delivered”.

Include a problem statement


For this project we will design a food delivery system to enable users order dash remotely on the phone or on the computer. People used to order dashes delivery by phone with the paper manu got from advertisement. However it’s inconvenient because users have no idea of some important information like operating hours, the best dashes produced from the restaurant and the pricing. Using our system will provide users all the information they need to order a delivery as well as a range of choices of the restaurants based on the user’s location.


Describe at least 3 potential domain objects


Ordering dishes with selected restaurants.


Rank the dish and the restaurant.


Track orders’ geometry location to see how long will the dishes be delivered.


Describe at least 3 potential human users for your domain


	Restaurant Manager, Delivery Man and Customer


For each human user, list at least 3 goals the user could accomplish using your Website


	Restaurant Manager: View the orders from Customers; Confirm or Cancel orders; Rank and Comment Delivery Men.


      Delivery Man: Edit the menu; Accept order from Restaurant; Update current location; Confirm Delivery.


Customer: Search Restaurant; View Restaurant Menu; Add items into cart; Edit/clear cart; Place/Review/Edit/Cancel order; Rank and Comment Delivery Man and Restaurants..


For each human user, list at least 2 relations with other users


Users will get the latest delivery status information updated by the delivery man. Also users are able to rank both the delivery man and the restaurant for the service.


Delivery man will get the information for each delivery order from restaurant manager (Address, phone or email) Also they have a rank point based on the users this man had served. They will get a higher salary if the service is outstanding. They will be fired if they got enough complaints.


Restaurant manager receivers order from the user. He will cook this dish and forward the dash and all the delivery information to the delivery guy. He could also review the ranks and comments given by the users for improving the service.


For each human user, list at least 2 relations with domain objects


User: Comment and rank the restaurant and the delivery man. 

 
User: Order dash.


Delivery man: Review comment and rank from the user.


Delivery man: Get order delivery information and sent the order safely to the destination along with updated geometry information.


Restaurant Manager: Review comment given by the users.


Restaurant Manager: Publishing new dashes or changing information(address, pricing)


For each domain object, list at least 2 relations with other domain objects


Order the dish with selected restaurant: the dishes in the selected restaurant  can be ranked based on the popularity or user’s usual order.  


Order the dish with selected restaurant: can check the rank of average food preparing time of the selected restaurant.


Rank the dish and the restaurant：both the delivery man and the restaurant manager will be able to see the comment and the ranks


Track orders’ geometry location to see how long will the dishes be delivered：Delivery man sharing this information with the user.

