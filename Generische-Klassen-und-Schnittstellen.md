# Einleitung
* Die allgemeine Syntax einer Klassendeklaration lautet

      NormalClassDeclaration :
         {ClassModifier} "class" TypeIdentifier [TypeParameters] [ClassExtends] [ClassImplements] [ClassPermits] 
            ClassBody

  Die Produktionsregeln für das Element `TypeParameters` lauten dabei

      TypeParameters :
         "<" TypeParameterList ">" 

      TypeParameterList :
         TypeParameter {, TypeParameter }

   Die Produktionsregeln für das Element `TypeParameter` finden sich auf der Wiki-Seite "[Typparameter](Typparameter)".

* Enthält eine Klassendeklaration [Typparameter](Typparameter), so spricht man von einer **generischen Klasse**.

* Die allgemeine Syntax einer Schnittstellendeklaration lautet

      NormalInterfaceDeclaration :
         {interfaceModifier} "interface" TypeIdentifier [TypeParameters] [InterfaceExtends] [InterfacePermits] 
            InterfaceBody

* Enthält eine Schnittstellendeklaration [Typparameter](Typparameter), so spricht man von einer **generischen Schnittstelle**.

* **Generische Typen** besitzen einen formalen **Typparameter**
    
      List<E>

  oder eine kommaseparierte Aufzählung von Typparametern

      Map<K,V>

* Ein **parametrisierter Typ** entsteht, indem man die formalen Typparameter eines generischen Typs durch konkrete **Typargumente** ersetzt. Beispiel

      List<String>
      Map<String, Integer>

* Als Typargument sind alle Referenztypen erlaubt, also z.B. auch Schnittstellen und Felder.
* Parametrisierte Typen können in der gleichen Art verwendet werden wie alle anderen Typen.

# Definition generischer Typen

* Beispiel der Definition eines generischen Typs:

      public class MyGenericBean<T>
      {
      private T object;
      
      public T getObject()
         {
         return this.object;
         }
      
      public void setObject(T object)
         {
         this.object = object;
         }
      }
  &nbsp;

      public class Example1
      {
      public static void main(String[] args)
         {
         MyGenericBean<String> bean = new MyGenericBean<>();
         bean.setObject("Hello World!");

         System.out.println(bean.getObject());
         }
      }

* Manchmal muss man einschränken, welche Typargumente für einen bestimmten Typparameter eingesetzt werden dürfen. Dies erreicht man mit Hilfe einer sog. Bounds-Klausel in der Typparameterangabe. Beispiel:

      public class MyCharSequenceBean<T extends CharSequence>
      {
      private T object;

      public T getObject()
         {
         return this.object;
         }

      public void setObject(T object)
         {
         this.object = object;
         }

      public String toString()
         {
         return "Die Zeichenfolge besteht aus " +  object.length() + " Zeichen.";
         }
  &nbsp;

      public class Example2
      {
      public static void main(String[] args)
         {
         MyCharSequenceBean<String> bean = new MyCharSequenceBean<>();
         bean.setObject("Hello World!");

         System.out.println(bean.getObject());
         System.out.println(bean);
         }
      }


  In diesem Beispiel soll die Methode `length()` der Schnittstelle `CharSequence` aufgerufen werden, daher muss das Typargument die Schnittstelle `CharSequence` implementieren.

* Manchmal ist der Typ in der Bounds-Klausel selbst ein generischer Typ.
