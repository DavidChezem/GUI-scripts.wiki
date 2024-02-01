**Select a set of data or IDs** 

select * from  GlobalCustomerVehicle where GlobalCustomerVehicleID in (2499937,2498819,56, 12808581)

**Select data with organized table headers**

select DealerID, EquityMiningEnabled, EquityMiningStartedUTC,EquityMiningLastRanUtc, LastEditByUserID, LastUpdatedUTC
from DealerILMSetting

where EquityMiningStartedUTC is not null 

and dealerID in (2812 )

order by DealerID desc 




