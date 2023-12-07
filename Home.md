### Starten der Spring-Boot-Anwendung
`java -jar galileitransformation-service-0.1.jar`

### Aufrufen des Galileitransformation-Service
`http://localhost:8080/transformiere?tMasszahl=1&tEinheit=s&xMasszahl=2&xEinheit=m&vMasszahl=3&vEinheit=m/s`

### Der Galileitransformation-Service antwortet im JSON-Format
`{"t":1.0,"x":-1.0}`