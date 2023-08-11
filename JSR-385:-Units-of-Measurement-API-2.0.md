# Erstellen des Wertes einer physikalischen Größe
```
ServiceProvider provider = ServiceProvider.current();
QuantityFactory<Time> timeFactory = provider.getQuantityFactory(Time.class);
Quantity<Time> tQuantity = StandardGalileitransformationService.timeFactory.create(t, Units.SECOND);
```

# Aktuelle Version
```
<dependency>
    <groupId>tech.units</groupId>
    <artifactId>indriya</artifactId>
    <version>2.2</version>
</dependency>
```

# Links
* [Units of Measurement 2.1 Specification](https://jcp.org/aboutJava/communityprocess/mrel/jsr385/index.html)
* [Units of Measurement - API](https://unitsofmeasurement.github.io/unit-api/site/)
* [github-Seite der Referenzimplementierung indriya](https://github.com/unitsofmeasurement/indriya)