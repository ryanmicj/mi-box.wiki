# Serviced Postal Codes

It is possible to query this report and get ALL Serviced Postal Codes, but it should be queried per-dealer to avoid lengthy operations that return more data than neccesary.

## Sample Url<br>
`https://creator.zoho.com/api/json/fergie2-webquote-test/view/All_Serviced_Postal_Codes_Report?authtoken=authToken&scope=creatorapi&zc_ownername=brianborn11&raw=true&criteria=Postal_Code_Text="46311"`

## Important Fields
The following fields included in this report are particularly important or useful:
<table>
<tr><th>Field Name</th><th>Field Type</th></tr>
<tr><td>Postal_Code</td><td>String</td></tr>
<tr><td>Delivery_Options</td><td>String</td></tr>
<tr><td>Postal_Zones_Pricing</td><td>String</td></tr>
<tr><td>Delivery_Fee</td><td>Currency</td></tr>
<tr><td>Relocation_Transportation_Fee</td><td>Currency</td></tr>
<tr><td>Added_Back_with_us_Fee</td><td>Currency</td></tr>
<tr><td>Final_Pick_up_Fee</td><td>Currency</td></tr>
</table>

## Sample JSon Response Data
<pre>
{
    "Serviced_Postal_Codes": [
        {
            "Postal_Code.Postal_Code": "46311",
            "Radius": 33,
            "Protected": false,
            "Delivery_Options": "Both",
            "Added_Back_with_us_Fee": "$ 30.00",
            "Delivery_Fee": "$ 100.00",
            "Postal_Code_Text": "46311",
            "Final_Pick_up_Fee": "$ 100.00",
            "Postal_Code.State": "IN",
            "Relocation_Transportation_Fee": "$ 80.00",
            "Postal_Zones_Pricing.Postal_Zone_Name": "G",
            "Postal_Zones_Pricing": "G",
            "Postal_Code": "46311",
            "Postal_Code.City": "Dyer",
            "Added_User": "michaelryan4",
            "Can_Delete": false,
            "ID": "3208680000026801846",
            "Dealer_Lookup": "MI-BOX Joliet",
            "Notes": "",
            "Added_Time": "02/18/20 00:00:18"
        },
        {
            "Postal_Code.Postal_Code": "46311",
            "Radius": 2.67,
            "Protected": true,
            "Delivery_Options": "Both",
            "Added_Back_with_us_Fee": "$ 10.00",
            "Delivery_Fee": "$ 50.00",
            "Postal_Code_Text": "46311",
            "Final_Pick_up_Fee": "$ 50.00",
            "Postal_Code.State": "IN",
            "Relocation_Transportation_Fee": "$ 20.00",
            "Postal_Zones_Pricing.Postal_Zone_Name": "A",
            "Postal_Zones_Pricing": "A",
            "Postal_Code": "46311",
            "Postal_Code.City": "Dyer",
            "Added_User": "michaelryan4",
            "Can_Delete": false,
            "ID": "3208680000026799550",
            "Dealer_Lookup": "MI-BOX NWI",
            "Notes": "",
            "Added_Time": "01/20/19 09:41:27"
        }
    ]
}
</pre>