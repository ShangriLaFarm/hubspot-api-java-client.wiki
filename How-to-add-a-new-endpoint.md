If you want to add a new endpoint to HubSpot all you have to do is to add a new Class into the HBSPT.java file inside the HBSPT Class:


   `public Contacts contacts() {`
   	`return new Contacts();`
   `}`
   
   `public class Contacts {`
   
   	`// Insert new request methods here!`
   
   `}`


To insert a new request method, take a look here : ***
You can also find the HubSpot Contacts API documentation here: http://developers.hubspot.com/docs/methods/contacts/contacts-overview