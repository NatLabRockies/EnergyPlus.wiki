This page provides information on the models that we use for performance analysis of EnergyPlus, including:

* General description
* Possible bottlenecks
* EnergyPlus features utilized / well exercised
* Execution time (i.e. seconds, minutes, hours, etc)
* Simulation problems (warnings and errors emitted by E+)

***


## 276Zones-4027Surfaces_Expanded
* Currently **FAILING**:
```
** Severe  ** GetInputEconomicsVariable: UtilityCost:Variable="WASHINGTONGAS_MONTHLYGASRATES" invalid data
   **   ~~~   ** invalid Variable Type="3.5615".
   **  Fatal  ** UpdateUtilityBills: Preceding errors cause termination.
```

## HospitalBaseline
* Currently **Fatal Error**:
```
   ** Severe  ** GetInputEconomicsVariable: UtilityCost:Variable="IN_MONTHLYGASRATES" invalid data
   **   ~~~   ** invalid Variable Type="8.22".
   **  Fatal  ** UpdateUtilityBills: Preceding errors cause termination.
```

## HospitalBaselineReheatReportEMS
## HospitalLowEnergy
* Again, **Fatal** -- see previous two

**TBC**

## MultiFamily_residential
## prj10
## RefBldgFullServiceRestaurantNew2004_Chicago
## RefBldgHospitalNew2004_Chicago
## RefBldgLargeHotelNew2004_Chicago
## RefBldgLargeOfficeNew2004_Chicago
## RefBldgMediumOfficeNew2004_Chicago
## RefBldgMidriseApartmentNew2004_Chicago
## RefBldgOutPatientNew2004_Chicago
## RefBldgPrimarySchoolNew2004_Chicago
## RefBldgQuickServiceRestaurantNew2004_Chicago
## RefBldgSecondarySchoolNew2004_Chicago
## RefBldgSmallHotelNew2004_Chicago
## RefBldgSmallOfficeNew2004_Chicago
## RefBldgStand-aloneRetailNew2004_Chicago
## RefBldgStripMallNew2004_Chicago
## RefBldgSuperMarketNew2004_Chicago
## RefBldgWarehouseNew2004_Chicago
## sb7-Cityline_693_zones_purchair
## sb7-COB_18Mar10_500_Official1
## sb7-freetown_Airnet
## sb7-ModelAll_657_zones
## sb7-pbCityline_693_zones_purchair
## sb7-RTE_long_initialization_time
## sb7-Solar_Shading-Attached_Shades
## sb7-Solar_Shading-External_Shades
## sb7-UFAD_54_zones
## thermalEnergyStorage

### BTW, what's 'sb-7' anyway?  Senate Bill 7?