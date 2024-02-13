# Syntax

    TypeArguments :
       "<" TypeArgumentList ">"

    TypeArgumentList :
       TypeArgument {"," TypeArgument}

    TypeArgument :
       ReferenceType
       Wildcard