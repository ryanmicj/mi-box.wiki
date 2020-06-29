# MI-BOX Quoting System Updates

The goal of this collaboration is to update the MI-BOX website quoting system to draw dealer data required for quoting orders from the MI-BOX Zoho backend (Fergie 2.0), and then push the generated quote records back into the Zoho backend system, where it can easily be accessed by MI-BOX Dealers and Agents.  Generated Quote records should also be retrievable and updateable by the customer that originally generated the quote.

Ideally, this data would be drawn directly from the source system for each quote and would be instantly up-to-date.  However, it is not expected that this will allow for the throughput required to ensure that the customer experience is as quick and lively as current expectations require.  Therefore, the data will be cached on the website backend where it will be easily retrievable during normal website page loads.  There should be 2 ways this data is updated:
1. A scheduled process that periodically calls the Zoho source system to fetch the current data and update the local website cache.
2. An admin action that will allow a website administrator to request that the date be fetched from the source system immediately.

By incorporating both of these techniques, it should be possible to keep the quoting data used as up-to-date as required for effective quoting.  How often the scheduled process will be required to run is to be determined, as more research needs to be done to determine how often the data changes in the real world.

## Accessing the Zoho source system
Zoho provides a set of REST interfaces that allow integrators to perform all of the standard CRUD operations - Create, Read, Update and Delete.  Each of these operations are secured, allowing only users with the required authentication key.  Each REST method is based on a Zoho "Application" and "Report".  The "application" specifies the application in Zoho that the data should be drawn from, and the "Report" specifies the view of the specific application data that should be returned.  Multiple reports can be created for a Form in Zoho, and Reports can be customized as needed to return or accept only the required data.

For the purposes of this integration effort, a test application has been created that will allow developers to perform CRUD operations on each report associated with the Quoting system without affecting production data.  However, the Reports used within this application will remain consistent with the reports found in the production application, though they will be updated as development progresses.

The basic URL used to interact with Zoho has the following form:<br>
`https://creator.zoho.com/api/json/applicationName/view/ReportName?authtoken=authTokenValue&scope=creatorapi&zc_ownername=brianborn11&raw=true`

* The application name for this development effort will be "fergie2-webquote-test".
* The authTokenValue will be available upon request.
* Report Names will depend on the request being made and will be documented further.
* Addtional criteria may be required on a per-rport basis and will be set by adding "&criteria=requiredCriteriaString" to this above request Url.

## Quoting Reports

There are several reports that will be used in the generation of Quote data.  For each of these reports, the source data will reside in Zoho and will NOT be updated via the MI-BOX website, meaning that the data only needs to be read periodically to update the website cache.

### [Serviced Postal Codes](https://github.com/ryanmicj/mi-box/wiki/Serviced-Postal-Codes)
This report will be used to fetch data on which MI-BOX dealers service a specific Postal Code.  Using this data, a customer can determine which Dealer better suits their needs.
* Report Name: All_Serviced_Postal_Codes_Report
* Required Criteria: Postal_Code_Text="postalCodeValue"

### [Service Types](https://github.com/ryanmicj/mi-box/wiki/Service-Types)
This report will be used to fetch data on the types of services offered and whether they are actively available or not.  This report should be queried per-dealer
* Report Name: All_Service_Type_Report
* Required Criteria: Dealer_Lookup.Company_Name="dealerName" %26%26 Availability="Active"

### [Storage Rates](https://github.com/ryanmicj/mi-box/wiki/Storage-Rates)
This report will be used to fetch data describing the rates for each of the various storage options offered by the specific dealer.  This report should be queried per-dealer.
* Report Name: All_Storage_Rates_Report
* Required Criteria: Dealer_Lookup.Company_Name="dealerName"

### [Storage Locations](https://github.com/ryanmicj/mi-box/wiki/Storage-Locations)
This report will be used to fetch the lcoations at which a Customer can request to have their MI-BOX stored.  This report should be queried per-dealer.
* Report Name: All_Storage_Location_Options_Report
* Required Criteria: Dealer_Lookup.Company_Name="dealerName"

### [Promotional Discounts](https://github.com/ryanmicj/mi-box/wiki/Promotional-Discounts)
This report will be used to fetch current discounts being offered by the dealer. This report should be queried per-dealer.
* Report Name: All_Promotional_Discounts_Report
* Required Criteria: Dealer_Lookup.Company_Name="dealerName" %26%26 Is_Available="Yes"

### [Postal Zones Pricing](https://github.com/ryanmicj/mi-box/wiki/Postal-Zone-Pricing)
This report will be used to fetch the pricing data used to compute quote data for the serviced postal code being used for the current quote.  The postal zone is returned as part of the payload for the Serviced Postal Codes report. This report should be queried per-dealer.
* Report Name: All_Postal_Zones_Pricing_Report
* Required Criteria: Dealer_Lookup.Company_Name="dealerName" %26%26 Postal_Zone_Name="postalZone"

### [Add Ons](https://github.com/ryanmicj/mi-box/wiki/Additional-Items)
This report will be used to fetch the lsit of available "Add-Ons" - items that may be added to a quote such as locks or padding blankets. This report should be queried per-dealer.
* Report Name: All_Add_Ons
* Required Criteria: Dealer_Lookup.Company_Name="dealerName"


***
