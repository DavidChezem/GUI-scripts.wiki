

Writing text to the screen

using System;
public class C {
    public void M() 
    {
        System.Console.WriteLine("hello everyone") ;
        System.Console.WriteLine("this is my begnning attempts in C#");

-----------------------------------------------------------------------------







Working with Strings


> using System;
> public class C {
>     public void M() 
>     {
>         System.Console.WriteLine("hello everyone") ;
>         System.Console.WriteLine("this is my begnning attempts in C#");
>         System.String MyName = "Chez";
>         System.String DadName = "Steve";
>         Console.WriteLine("hello" + DadName);
>         Console.WriteLine ("me" + MyName);
>         Console.WriteLine ($"my friends are {MyName} and {DadName}");
>     }
> }