* Typparameter können in der Deklaration von
    * generischen Klassen
    * generischen Schnittstellen
    * generischen Methoden
    * generischen Konstruktoren

  auftreten. 

# Syntax

    TypeParameter : 
       {Annotation} TypeIdentifier [TypeBound]

    TypeBound : 
       "extends" TypeVariable
       "extends" ClassOrInterfaceType {AdditionalBound}

    AdditionalBound :
       "&" InterfaceType