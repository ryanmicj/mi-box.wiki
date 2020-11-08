It is possible to query this report and get ALL Storage Locations, but it should be queried per-dealer to avoid lengthy operations that return more data than necessary.

## Sample Url<br>
`https://creator.zoho.com/api/v2/brianborn11/fergie2-webquote-test/report/All_Storage_Location_Options_Report?criteria=Dealer_Lookup.Company_Name="MI-BOX NWI"`

## Important Fields
The following fields included in this report are particularly important or useful:
<table>
<tr><th>Field Name</th><th>Field Type</th></tr>
<tr><td>Storage_Location_Option</td><td>String</td></tr>
<tr><td>Is_Available</td><td>Yes/No</td></tr>
<tr><td>ID</td><td>String</td></tr>
</table>

## Sample JSON Response Data
<pre>
{
    "code": 3000,
    "data": [
        {
            "Storage_Location_Option": "Inside At MI-BOX Secure Storage Center",
            "ID": "3208680000026802378",
            "Storage_Location_Option_text": "Inside At MI-BOX Secure Storage Center",
            "Sequence": "",
            "Dealer_Lookup": {
                "display_value": "MI-BOX NWI",
                "ID": "3208680000026762156"
            },
            "Is_Available": "Yes"
        },
        {
            "Storage_Location_Option": "At Customer's Location",
            "ID": "3208680000026802358",
            "Storage_Location_Option_text": "At Customer's Location",
            "Sequence": "1",
            "Dealer_Lookup": {
                "display_value": "MI-BOX NWI",
                "ID": "3208680000026762156"
            },
            "Is_Available": "Yes"
        },
        {
            "Storage_Location_Option": "Outside At MI-BOX Secure Storage Center",
            "ID": "3208680000026802357",
            "Storage_Location_Option_text": "Outside At MI-BOX Secure Storage Center",
            "Sequence": "2",
            "Dealer_Lookup": {
                "display_value": "MI-BOX NWI",
                "ID": "3208680000026762156"
            },
            "Is_Available": "No"
        }
    ]
}
</pre>