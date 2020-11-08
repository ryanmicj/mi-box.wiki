# DEPRECATED - Please see [MI-BOX Website Quoting Integration with Zoho v2 APIs](https://github.com/ryanmicj/mi-box/wiki/MI-BOX-Website-Quoting-Integration-with-Zoho-v2-APIs)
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

Should XML data be desired, the "json" portion of the above url can be replaced with "xml" and the returned Content-Type will be XML.

## Quoting Reports

There are several reports that will be used in the generation of Quote data.  For each of these reports, the source data will reside in Zoho and will NOT be updated via the MI-BOX website, meaning that the data only needs to be read periodically to update the website cache.

### [Serviced Postal Codes](https://github.com/ryanmicj/mi-box/wiki/Serviced-Postal-Codes)
This report will be used to fetch data on which MI-BOX dealers service a specific Postal Code.  Using this data, a customer can determine which Dealer better suits their needs.
* Report Name: All_Serviced_Postal_Codes_Report
* Required Criteria: Postal_Code_Text="postalCodeValue"

### [Available MI-BOX Sizes](https://github.com/ryanmicj/mi-box/wiki/Available-MI-BOX-Sizes)
This report will be used to fetch data on the box sizes offered by each dealer.
* Report Name: Available_MI_BOX_Sizes_Report
* Required Criteria: Dealer_Lookup.Company_Name="dealerName"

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

## Creating and Updating Quote Records
Creating and updating records uses a similar set of APIs as reading records, with some minor differences.  The main difference is that in order to be able to update multiple tables in a single REST call, XMLRPC must be used, so JSON will not be accepted.  Each call to create or update a record will be invoked by calling a POST method, regardless of whether it is a create or update.  Lastly, instead of using the HTTP Body, the message data is transferred in a query parameter named "XMLString".  

Since the Zoho APIs will not be able to execute any business logic when a record is created, it is important that each call to create a new record define a value for ALL the data fields in the form.  Otherwise, the resulting record will be invalid and may not be properly inserted into the corresponding Zoho form.

The XMLString parameter is an XML object with the following format:

```xml
<ZohoCreator>
    <applicationlist>
        <application name='fergie2-webquote-test'> <!-- The application name to be accessed -->
            <formlist>
                <form name='Give_a_Quote'> <!-- the form to create or update the record in -->
                    <add> <!-- The operation to perform, either "add" or "update" -->
                        <field name='Name'> <!-- an array of field name/value pairs to be set on the new record -->
                            <value>Test</value>
                        </field>
                    </add>
                    <update> <!-- if we are updating the fields are slightly different -->
                        <criteria>
                            <![CDATA[(Name == "XMLRPC")]]> <!-- the criteria to identify the record(s) to update -->
                        </criteria>
                        <newvalues> <!-- the field name/value pairs to update in the record(s) being updated -->
                            <field name='Name'><value>Mike Ryan</value></field> 
                            <field name='Quote_Status'><value></value></field>
                        </newvalues>
                    </update>
                </form>
            </formlist>
        </application>
    </applicationlist>
</ZohoCreator>
```

There will be three "forms" that need to be used when creating a quote - the root "Give_a_Quote" form and two subforms - "Select_Add_Ons" and "Select_Box_Sizes_sub"  Each of these forms and the data required for each will be defined below.

Here is an example URL used to create a new Quote record:<br/>
`https://creator.zoho.com/api/xml/write?authtoken=4157d4c5cc19e4e6d65091d00d0332f1&scope=creatorapi&zc_ownername=brianborn11&XMLString= <ZohoCreator>
    <applicationlist>
        <application name='fergie2-webquote-test'>
            <formlist>
                <form name='Give_a_Quote'>
                    <add>
                        <field name='Name'>
                            <value>XMLRPC Tester With Addon</value>
                        </field>
                        <field name='Dealer_Lookup'>
                            <value>MI-BOX Joliet</value>
                        </field>
                        <field name='Quote_Status'>
                            <value>Follow Up</value>
                        </field>
                        <field name='Storage_Location_Options_Lookup'>
                            <value>Outside At MI-BOX Secure Storage Center</value>
                        </field>
                        <field name='Select_Add_Ons'>
                            <add>
                            	<field name='Add_Ons'>
                            		<value>3208680000026669947</value>
                            	</field>
                                <field name="Add_Ons_Description">
                                    <value>$5,000 Coverage</value>
                                </field>
                                <field name="Quantity">
                                    <value>1</value>
                                </field>
                                <field name="Price">
                                    <value>21.78</value>
                                </field>
                                <field name="Tax">
                                    <value>0</value>
                                </field>
                                <field name="Total">
                                    <value>21.78</value>
                                </field>
                            </add>
                        </field>
                    </add>
                </form>
            </formlist>
        </application>
    </applicationlist>
</ZohoCreator>`

### [Give_a_Quote](https://github.com/ryanmicj/mi-box/wiki/Give_a_Quote)
The "Give_a_Quote" form  is the root form defining the quote.  This form has many fields, most with simple data types that can be easily filled in with data from the source Quoting reports.  There are two subforms that need to be specified:
* Select Add Ons
* Select Box Sizes sub
These two forms can each have multiple entries in a Quote - meaning a single quote can have multiple boxes and multiple add-ons.  

### [Select_Add_Ons](https://github.com/ryanmicj/mi-box/wiki/Select_Add_Ons)
This form allows the user to specify any number of additional items to be added to a quote, such as Insurance products, locks, or packing products.  The data for this report comes directly from the [Add Ons](https://github.com/ryanmicj/mi-box/wiki/Additional-Items) form.

While any number of add-ons can be added to a quote, there are some rules about how many of each item can be added.  The Add Ons form defines a field named "Max_Quantity" - a quote must NOT have more that that quantity of that item.  If the Max_Quantity is 0 or undefined, there is no limit to the number of that item that can be added to the quote.

Currently, the insurance products are the only items that limit the number that may be added to a quote.  More than 1 of these items should NOT be added to a quote.

### [Select_Box_Sizes_sub](https://github.com/ryanmicj/mi-box/wiki/Select_Box_Sizes_sub)
The "Select_Box_Sizes_sub" form allows the user to select the number of boxes they want included in the quote, and the size of each box.  This data comes directly from the [Storage Rates](https://github.com/ryanmicj/mi-box/wiki/Storage-Rates) report.

***
