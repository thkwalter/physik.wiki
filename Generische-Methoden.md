* Generische Methoden ermöglichen die Verwendung von Typparametern in der Parameterliste und im Rückgabewert.
* Die Syntax schreibt vor, dass die Liste der Typparameter in spitze Klammern eingeschlossen werden muss. Dieses Konstrukt aus spitzen Klammern muss vor dem Rückgabewert in die Methodensignatur eingefügt werden. z.B.

    * `public static <T> Iterator<T> emptyIterator()`
    * `public static <T> List<T> singletonList(T o)`
    * `public static <T> boolean replaceAll(List<T> list, T oldVal, T newVal)`
