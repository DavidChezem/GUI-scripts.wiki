        

       //Navigate to IOL inventory Homenet column
        var homenetEdit = driver.FindElement(By.ClassName("homenet-iol-link"));
        homenetEdit.Click();
     
     //Switch to open Homenet window 
        driver.SwitchTo().Window(driver.WindowHandles[1]);

     //Assert
     //Verify the Homenet login window opens 
        Assert.Contains("homenetauto", driver.Url);
        driver.SwitchTo().Window(driver.WindowHandles[0]);