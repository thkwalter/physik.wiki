* Die Controllerklasse wird mit `@RestController` annotiert.
* Die Methode, mit welcher der Response generiert wird, wird im Falle eines GET-Requests mit `@GetMapping` annotiert. Die Annotation bekommt den Pfad, an den der Service gebunden wird, als String-Argument übergeben. Beispiel: 
```
@RequestMapping("/transformiere")
```