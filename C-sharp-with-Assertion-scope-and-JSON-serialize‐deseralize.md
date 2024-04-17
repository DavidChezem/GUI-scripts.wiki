using System;
using Flurl;
using System.Net.Http;
using System.Text;
using System.Threading.Tasks;
using FluentAssertions;
using FluentAssertions.Execution;
using Newtonsoft.Json;
using NUnit.Framework;
using Vin.AutomatedOffers.Api.Contracts;
using Vin.AutomatedOffers.IntegrationTests.Constants;

namespace Vin.AutomatedOffers.IntegrationTests.Workflow.PublishOffer
{
    [TestFixture]
    public class OfferVehicleRecommendationTests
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
        public async Task CreateOffer_WhenGivenValidInput_WillReturnValidVehicleRecommendation()

        {
            // Arrange
            offer = new CreateOfferRequest
            {
                GlobalCustomerId = TestValues.IntegrationGlobalCustomer,
                DealerId = TestValues.IntegrationDealerId,
                ChromeStyleId = TestValues.ValidChromeStyleId.ToString()
            };
            request.Method = HttpMethod.Post;
            using var content = new StringContent(JsonConvert.SerializeObject(offer), Encoding.UTF8, TestValues.MediaType);
            request.Content = content;

            // Act
            using var offerResponse = await httpClient.SendAsync(request);
            var actualOffer =
                JsonConvert.DeserializeObject<GetOfferResponse>(await offerResponse.Content.ReadAsStringAsync());

            // Assert
            using (new AssertionScope())
            {
                actualOffer.Offer.InventoryVehicle.VehicleKey.Should().NotBeNull();
                actualOffer.Offer.InventoryVehicle.Vin.Should().NotBeEmpty();
                actualOffer.Offer.InventoryVehicle.Year.Should().NotBeNull();
                actualOffer.Offer.InventoryVehicle.Make.Should().NotBeNull();
                actualOffer.Offer.InventoryVehicle.Model.Should().NotBeNull();
                actualOffer.Offer.InventoryVehicle.Trim.Should().NotBeNull();
                actualOffer.Offer.InventoryVehicle.Odometer.Should().NotBeNull();
                actualOffer.Offer.InventoryVehicle.InventoryType.Should().Match(type => type.Equals("N") || type.Equals("U") || type.Equals("C"));
                actualOffer.Offer.InventoryVehicle.RetailPrice.Should().HaveValue();
            }
        }
    }
}
