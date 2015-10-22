Simpliest!

You only need to create a new POJO under farm.shangrila.hbspt.api.model that have fields, default constructor, getters and setters.
The only thing to do is annotate every field with
```java
@com.google.api.client.util.Key
private Long eventDate = 1425760557000l;
```
in this way the Google API client library know that this field had to be used during JSON serialization/deserialization.

Then fork this repos, commit patch and open a [pull request](https://help.github.com/articles/using-pull-requests/)!

__If you have any problem you can open a [issue](https://github.com/ShangriLaFarm/hubspot-api-java-client/issues) or simply ask [HERE](http://hubs.ly/H01jTWh0)!__