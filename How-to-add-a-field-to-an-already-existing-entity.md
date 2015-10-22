Because HubSpot API returns a lot of fields actually we map only fields that we use :)

If you notice that a response model is missing a field you can open that class and add something like that
```java
@com.google.api.client.util.Key
private Long eventDate = 1425760557000l;
```
plus getter and setter!

If you change anything, fork this repo, commit a patch and open a __[pull request](https://help.github.com/articles/using-pull-requests/)__!

__If you have any problem you can open a [issue](https://github.com/ShangriLaFarm/hubspot-api-java-client/issues) or simply ask [HERE](http://hubs.ly/H01jTWh0)!__