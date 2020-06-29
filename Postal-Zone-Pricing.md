Much of this data is returned by the Serviced Postal Codes data, but is documented here for informational purposes.

## Sample Url<br>
`https://creator.zoho.com/api/json/fergie2-webquote-test/view/All_Postal_Zones_Pricing_Report?authtoken=authToken&scope=creatorapi&zc_ownername=brianborn11&raw=true&criteria=Dealer_Lookup.Company_Name="MI-BOX NWI" %26%26 Postal_Zone_Name="A"`

## Important Fields
The following fields included in this report are particularly important or useful:
<table>
<tr><th>Field Name</th><th>Field Type</th></tr>
<tr><td>Postal_Zone_Name</td><td>String</td></tr>
<tr><td>Delivery_Fee</td><td>Currency</td></tr>
<tr><td>Relocation_Transportation_Fee</td><td>Currency</td></tr>
<tr><td>Final_Pick_up_Fee</td><td>Currency</td></tr>
<tr><td>Added_Back_with_us_Fee</td><td>Currency</td></tr>
<tr><td>ID</td><td>String</td></tr>
</table>

## Sample JSon Response Data
<pre>
{
    "Postal_Zones_Pricing": [
        {
            "Radius": 4,
            "Final_Pick_up_Fee": "$ 50.00",
            "Relocation_Transportation_Fee": "$ 20.00",
            "Added_Back_with_us_Fee": "$ 10.00",
            "Postal_Zone_Name": "A",
            "Added_User": "brianborn1",
            "ID": "3208680000026791839",
            "Dealer_Lookup": "MI-BOX NWI",
            "Postal_Zone_Choices": "Zone A",
            "Delivery_Fee": "$ 50.00",
            "Added_Time": "06/04/18 12:05:46"
        }
    ]
}
</pre>