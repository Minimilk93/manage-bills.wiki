## Managing Bills in Shared Households: The Integration of the User Registration System

Time: 9:30am

Location: University of Leeds School of Computing

### Larvel Helps With This One!

Thankfully, Laravel comes pre-packaged with a user authentication system. This made the development of this area much easier. The client had been previously told if I couldnt finish the issues with the review system that I would move on to this feature. However, with some more understanding of the controller system I got this to work successfully.

### How to do it?

Thinking about the database design (shown in the report) the initial idea was to have a house as part of a user (house->belongs to->user). So I did think of ways in which this could be done. I thought of having this data input as being in the same form. However, in the end I decided to have it separate to make the development a bit easier and to fragment the different pieces of code.

### Benefits of Auth

Implementing this feature showed me the usefulness of the Auth class. This class allows me to get the currently signed in user's status. As a result I decided to try this out with some features on the master page which were shown to the client. At the moment I have the Auth class testing whether a user is a guest or not which changes a greeting on the master page of the product.

### What next?

We need to attach a house to the user model. I told the client I would be using Eloquent to integrate this feature which would allow us to control the data model effectively.