**Select a set of data or IDs** 

_select * from  GlobalCustomerVehicle where GlobalCustomerVehicleID in (2499937,2498819,56, 12808581)_

**Select data with specified column header order**

_select DealerID, EquityMiningEnabled, EquityMiningStartedUTC,EquityMiningLastRanUtc, LastEditByUserID, LastUpdatedUTC_
_from DealerILMSetting_

_where EquityMiningStartedUTC is not null _

_and dealerID in (2812 )_

_order by DealerID desc _


**Inner join example with specified column order**

select dis.DealerID, d.ILMEnabled, EquityMiningStartedUTC,EquityMiningLastRanUtc, dis.LastEditByUserID, dis.LastUpdatedUTC
FROM Dealer d WITH (NOLOCK) 

INNER JOIN DealerILMSetting dis WITH (NOLOCK) 

 ON d.DealerID = dis.DealerID

order by ILMEnabled


**Query with no lock**

_Select * from [dbo].[AutoIncentives_ClosedRebates] With (nolock)_

_Where [AutoIncentiveID] = 253586_


**Update query**

_update VinManager.dbo.GlobalCustomerVehicle set FinanceType = 'F' WHERE GlobalCustomerVehicleId = 79396453_


**Query with a Top 500 return data**

_select top 500 * from GlobalCustomerVehicle where GlobalCustomerVehicleID =  982734779_ 










