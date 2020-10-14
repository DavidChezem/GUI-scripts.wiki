              //Finds and clicks the displayed Stock#
            var stockNumberLink = Driver.FindElement(By.ClassName("stock-number-view-details"));
            stockNumberLink.Click();


            //Switch to open Homenet window 
            Driver.SwitchTo().Window(Driver.WindowHandles[1]);

            //Select the Market Pricing & Valuation link 
            var marketPricingValuation = Driver.FindElement(By.Id("ContentPlaceHolder1_hlMarketPricing"));
            marketPricingValuation.Click();

            //Switch to open CarFax window
            Driver.SwitchTo().Window(Driver.WindowHandles[2]);

            var overviewTab = Driver.FindElement(By.Id("Vehicle-Valuations-Tab-0"));
            overviewTab.Click();

            //Assert
            //Verify the Overview tab data on Valuations displays correctly 
            Assert.IsTrue(Driver.PageSource.Contains("Kelley Blue Book"));