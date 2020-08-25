

        

        IWebDriver driver = new ChromeDriver();
        driver.Navigate().GoToUrl("https://moto.qa.vinsolutions.com/CarDashboard/ploader.aspx? 
        TargetControl=AdminControls/DealerSP.ascx&SelectedTab=t_Admin");
        driver.Manage().Window.Maximize();
        driver.FindElement(By.Id("username")).SendKeys("dlchezem");
        driver.FindElement(By.Id("signIn")).Click();
        Thread.Sleep(1000); 
        driver.FindElement(By.Id("password")).SendKeys("tigerking");
        driver.FindElement(By.Id("signIn")).Click();

        //Close current items window and select Dealer ID**************
        Thread.Sleep(1000);

        //Closing the Vin News window
        driver.FindElement(By.ClassName("rwCloseButton")).Click();
        Thread.Sleep(1000);

        //Click into Inventry > Manage Inventory 
        driver.FindElement(By.Id("t_Inventory")).Click();
        driver.FindElement(By.Id("_ManageInventory")).Click();

        //Select 
        
        Thread.Sleep(1000);