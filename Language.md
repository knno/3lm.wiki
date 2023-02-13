# Language

## Structure

The following is the basic structure of the 3lm language:

```3lm
Class my_name ; Comment
	attribute = <expression>
	body = <expression>
	SubClass my_sub_name
	End
End
```

Extended version:

```3lm
Import relative/path/to/extra.3lm

Class my_name
	attribute = <expression>
	---
	    Body in markdown text.
	---
    	SubClass my_sub_name
    	End
End
```

Tips:

> --- are opening of the body and optionally closing the body.
>
> Notice that the language has different contexts. For imports, for expressions, for body and the general layout.
