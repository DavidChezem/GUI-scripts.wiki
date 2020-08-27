 

    //The test uses the Google Analytics value tag to identify the Brochure Window after it opens  

    //Open the Brochure window 
         var brochureWizard = driver.FindElements(By.CssSelector("[data-analytics_value*='VinBrochure']"));
         brochureWizard.First().Click(); 

   //Switch to open Homenet window 
        driver.SwitchTo().Window(driver.WindowHandles[1]);

  //Assert
   //Verify Stock#/Vehicle Details window displays
        Assert.Contains("Brochure", driver.Url);
        driver.SwitchTo().Window(driver.WindowHandles[0]);