# Serviced Postal Codes

It is possible to query this report and get ALL Service Types, but it should be queried per-dealer to avoid lengthy operations that return more data than neccesary.

## Sample Url<br>
`https://creator.zoho.com/api/v2/brianborn11/fergie2-webquote-test/report/All_Service_Type_Report?criteria=Dealer_Lookup.Company_Name="MI-BOX NWI" %26%26 Availability="Active"`

## Important Fields
The following fields included in this report are particularly important or useful:
<table>
<tr><th>Field Name</th><th>Field Type</th></tr>
<tr><td>Service_Type</td><td>String</td></tr>
<tr><td>Availability</td><td>String</td></tr>
<tr><td>ID</td><td>String</td></tr>
</table>

## Sample JSON Response Data
<pre>
{
    "code": 3000,
    "data": [
        {
            "Availability": "Active",
            "Service_Type": "Moving",
            "ID": "3208680000026797835",
            "Sequence": "1",
            "Dealer_Lookup": {
                "display_value": "MI-BOX NWI",
                "ID": "3208680000026762156"
            },
            "Notes": ""
        },
        {
            "Availability": "Active",
            "Service_Type": "Storage",
            "ID": "3208680000026797836",
            "Sequence": "2",
            "Dealer_Lookup": {
                "display_value": "MI-BOX NWI",
                "ID": "3208680000026762156"
            },
            "Notes": ""
        },
        {
            "Availability": "Active",
            "Service_Type": "Both",
            "ID": "3208680000026797837",
            "Sequence": "3",
            "Dealer_Lookup": {
                "display_value": "MI-BOX NWI",
                "ID": "3208680000026762156"
            },
            "Notes": ""
        }
    ]
}
</pre>