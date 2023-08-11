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
* [Units of Measurement - API](https://github.com/thkwalter/physik/blob/57401320ac8a2bafad178a99716cd2070efee006/galileitransformation-service/src/test/java/de/thkwalter/galileitransformation/StandardGalileitransformationServiceTest.java#L46)
* [github-Seite der Referenzimplementierung indriya](https://github.com/unitsofmeasurement/indriya)