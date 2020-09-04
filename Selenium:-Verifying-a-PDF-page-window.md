         //Open the Brochure window and select and enter Customer Name and Comment manually 
        var brochureWizard = Driver.FindElements(By.CssSelector("[data-analytics_value*='VinBrochure']"));
        brochureWizard.First().Click();

        var homenetWindow  = Driver.WindowHandles[1];
        Driver.SwitchTo().Window(homenetWindow);

        wait
           .Until(x => x.FindElement(By.Id("Nav1_BrochureBrochureConfig_ascx_m_CustomerName")))
           .Click();

        var customerName = Driver.FindElement(By.Id("Nav1_BrochureBrochureConfig_ascx_m_CustomerName"));
        customerName.SendKeys("John Carbuyer");

        var manualComment = Driver.FindElement(By.Id("Nav1_BrochureBrochureConfig_ascx_m_VehicleDescription"));
        manualComment.SendKeys("Are you interested in this beauty??");

        wait
          .Until(x => x.FindElement(By.Id("Nav1_BrochureBrochureConfig_ascx_m_VehicleDescription")))
          .Click();

        //Select the Next text to move to next page and select View and Print PDF option
        var nextWindow = Driver.FindElement(By.Id("Nav1_BrochureBrochureConfig_ascx_m_NextStep"));
        nextWindow.Click();

        var viewprintViewer = Driver.FindElement(By.Id("Nav1_BrochureViewBrochure_ascx_m_ViewPDF"));
        viewprintViewer.Click();


        //Assert
        //Verify the PDF viewer panel displays  
        Assert.IsTrue(Driver.FindElement(By.Id("Nav1_BrochureViewBrochure_ascx_m_PdfPanel")).Displayed);