If you want to add a new endpoint to HubSpot all you have to do is to add a new Class into the *HBSPT.java* file inside the HBSPT Class:

```java
	public Contacts contacts() {
		return new Contacts();
	}

	public class Contacts {
		// Insert new request methods here!
	}
```

To insert a new request method, take a look __[[HERE|How-to-add-a-new-request-method-type-to-an-already-existing-endpoint]]__, also you can find the HubSpot Contacts API documentation __[HERE](http://developers.hubspot.com/docs/methods/contacts/contacts-overview)__

If you change anything, fork this repo, commit a patch and open a __[pull request](https://help.github.com/articles/using-pull-requests/)__!

__If you have any problem you can open a [issue](https://github.com/ShangriLaFarm/hubspot-api-java-client/issues) or simply ask [HERE](http://hubs.ly/H01jTWh0)!__