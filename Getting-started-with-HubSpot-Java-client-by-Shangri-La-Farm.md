We wait for are whitelisted on Maven Central: https://issues.sonatype.org/browse/OSSRH-18421

Until we aren't on Maven Central, or if you don't use Maven, follow these steps

1. Setup all dependecies https://developers.google.com/api-client-library/java/google-api-java-client/setup
2. Download our latest jar release https://github.com/ShangriLaFarm/hubspot-api-java-client/releases
3. Add dependencies and our jar to the buildpath (you know how to do that!)
4. Build the client!

### Build the client!
In this case we use ApacheHttpTransport because we're on a standalone Java app. There are some others [HttpTransport](https://developers.google.com/api-client-library/java/google-http-java-client/reference/1.20.0/com/google/api/client/http/HttpTransport) and [JsonFactory](https://developers.google.com/api-client-library/java/google-http-java-client/reference/1.20.0/com/google/api/client/json/JsonFactory) for any case.

```java
HttpTransport transport = new ApacheHttpTransport();
JsonFactory jsonFactory = new GsonFactory();
HttpRequestInitializer httpRequestInitializer = new HBSPTHttpRequestInitializer("hapikey", "yourhbsptapikey", jsonFactory);

HBSPT client = new HBSPT.Builder(transport, jsonFactory, httpRequestInitializer).build();
```

Now you can explore with the autocomplete the client methods, like that.
```java
Owners[] owners = client.owners().get().setEmail("user@my.domain").execute();
```

Notice that at this time we aren't able to map all HubSpot API endpoint and/or payloads, for time reasons, read the rest of this wiki if you need to add endpoint and/or payloads that are missing.

__If you have any problem you can open a [issue](https://github.com/ShangriLaFarm/hubspot-api-java-client/issues) or simply ask [HERE](http://hubs.ly/H01jTWh0)!__