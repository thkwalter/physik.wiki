# Syntax

    TypeArguments :
       "<" TypeArgumentList ">"

    TypeArgumentList :
       TypeArgument {"," TypeArgument}

    TypeArgument :
       ReferenceType
       Wildcard

    Wildcard :
       {Annotation} "?" [WildcardBounds]

    WildcardBounds :
       "extends" ReferenceType
       "super" ReferenceType