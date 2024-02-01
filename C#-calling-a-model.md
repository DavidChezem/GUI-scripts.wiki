namespace Vin.AutomatedOffers.IntegrationTests.Workflow.PublishOffer
{
    [TestFixture]
    public class OfferCustomerTests
    {
        private HttpClient httpClient;
        private HttpRequestMessage request;
        private CreateOfferRequest offer;
        private string token;

        [OneTimeSetUp]
        public async Task ClassInitialize()
        {
            httpClient = new HttpClient();
            token = await TestHelper.GetTokenAsync(TestHelper.ClientSettings.AutomatedOffers);
        }

        [SetUp]
        public void Setup()
        {
            request = new HttpRequestMessage
            {
                RequestUri = new Uri(TestValues.ControllerTestsBaseUrl)
                    .AppendPathSegment("api")
                    .AppendPathSegment("offers").ToUri(),

            };
            TestHelper.AddStandardRequestHeaders(request, token);
        }

        [Test]
        public async Task CreateOffer_WhenGivenValidInput_WillReturnValidOfferCustomer()

        { 
            // Arrange
            offer = new CreateOfferRequest
            {
                GlobalCustomerId = TestValues.IntegrationGlobalCustomer,
                DealerId = TestValues.IntegrationDealerId,
                ChromeStyleId = TestValues.ValidChromeStyleId.ToString()
            };
            request.Method = HttpMethod.Post;
            request.Content =
                new StringContent(JsonConvert.SerializeObject(offer), Encoding.UTF8, TestValues.MediaType);

            var expectedOffer = new Offer
            {
                Customer = new OfferCustomer
                {
                    GlobalCustomerId = TestValues.IntegrationGlobalCustomer,
                    DealerId = TestValues.IntegrationDealerId,
                    FirstName = "Thaddeus",
                    LastName = "Brockman",
                    NickName = null,
                    Email = null,
                    Phone = "7155739674",
                    Address = new OfferCustomerAddress()
                    {
                        Street1 = "5706 Tricia Ave",
                        Street2 = null,
                        City = "Weston",
                        State = "WI",
                        County =  "",
                        PostalCode = "54476",
                    },
                    CurrentFinancing = new OfferCustomerCurrentFinancing
                    {
                        Apr = null,
                        FinanceAmount = null,
                        ExcessMileageCharge = null,
                        ContractTerm = null,
                        PaymentType = null,
                        MileageTotalTerm = null,
                        OriginationDate = null,
                    },
                        DealerName = "Kocourek Ford",
                }
            };

            // Act
            var offerResponse = await httpClient.SendAsync(request);
            var actualOffer =
                JsonConvert.DeserializeObject<GetOfferResponse>(await offerResponse.Content.ReadAsStringAsync());

            // Assert
            offerResponse.IsSuccessStatusCode.Should().Be(true, "Valid offer created");

            using (new AssertionScope())
            {
                actualOffer.Offer.Customer.GlobalCustomerId.Should().HaveValue();
                actualOffer.Offer.Customer.Should().BeEquivalentTo(expectedOffer.Customer);
            }
        }
    }
}