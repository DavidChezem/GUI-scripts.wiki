

There are two similar methods, StartsWith and EndsWith that also search for sub-strings in a string. 
These find a substring at the beginning or the end of the string. 

`string Food = "grapes, apples, and oranges";`
`Console.WriteLine(Food.StartsWith("rice"));`

`False`


`string Food = "grapes, apples, and oranges";`
`Console.WriteLine(Food.StartsWith("grapes"));`

`True`