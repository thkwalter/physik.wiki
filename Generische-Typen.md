* **Generische Typen** besitzen einen formalen **Typparameter**. Beispiel:
    
    List<E>

* Ein **parametrisierter Typ** entsteht, indem man den formalen Typparameter eines generischen Typs durch ein konkretes **Typargument** ersetzt. Beispiel

      List<String>

      public static final <T> List<T> emptyList()
      public static <T> List<T> singletonList(T o)
      public static <T> boolean replaceAll(List<T> list, T oldVal, T newVal)