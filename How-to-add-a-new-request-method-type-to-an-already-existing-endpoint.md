To create a new request method like, for example, a __[Get method](http://developers.hubspot.com/docs/methods/contacts/get_contact)__, you have to add it inside the correspondant class calling the correct __HubSpot REST path__:

```java
public class Contacts {

	public Get get(String contactId) throws java.io.IOException {
		Get result = new Get(contactId);
		initialize(result);
		return result;
	}

	public class Get extends HBSPTRequest<com.hbspt.api.model.ContactsResponse> {

		private static final String REST_PATH = "contacts/v1/contact/vid/{contactId}/profile";

		@com.google.api.client.util.Key
		private java.lang.String contactId;

		protected Get(String contactId) {
			super(HBSPT.this, "GET", REST_PATH, null, com.hbspt.api.model.ContactsResponse.class);
			this.contactId = ((String) Preconditions.checkNotNull(contactId,
					"Required parameter dealId must be specified."));
		}

	}

}
```


If you change anything, fork this repo, commit a patch and open a __[pull request](https://help.github.com/articles/using-pull-requests/)__!

__If you have any problem you can open a [issue](https://github.com/ShangriLaFarm/hubspot-api-java-client/issues) or simply ask [HERE](http://hubs.ly/H01jTWh0)!__