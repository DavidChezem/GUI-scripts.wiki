


        Console.WriteLine("Chez's giveaway game");

        Console.Write("Choose a number and win a prize: 1,2 or 3: ");
        string userValue = Console.ReadLine();
        string message = "";

        //the users selects 1 and gets a message
        if (userValue == "1")
        {
            message = "you have won a dog!";

        }
        //or the user selects two and gets a different message
        else if (userValue == "2")
        {
            message = "you have won a cat";

        }
        //or the user selects three and gets a different message again
        else if (userValue == "3")
        {
            message = "you have won a pig";
        }
        else
        {
            message = "didnt understand what you typed";

        }
        Console.WriteLine(message);
        Console.ReadLine();