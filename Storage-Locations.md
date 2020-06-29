It is possible to query this report and get ALL Service Locations, but it should be queried per-dealer to avoid lengthy operations that return more data than necessary.

## Sample Url<br>
`https://creator.zoho.com/api/json/fergie2-webquote-test/view/All_Storage_Location_Options_Report?authtoken=authToken&scope=creatorapi&zc_ownername=brianborn11&raw=true&criteria=Dealer_Lookup.Company_Name="MI-BOX NWI""`

## Important Fields
The following fields included in this report are particularly important or useful:
<table>
<tr><th>Field Name</th><th>Field Type</th></tr>
<tr><td>Storage_Location_Option</td><td>String</td></tr>
<tr><td>Is_Available</td><td>Yes/No</td></tr>
<tr><td>ID</td><td>String</td></tr>
</table>

## Sample JSon Response Data
<pre>
{
    "Storage_Location_Options": [
        {
            "Modified_Time": "12/13/18 08:35:08",
            "Storage_Location_Option": "Inside At MI-BOX Secure Storage Center",
            "ID": 3208680000026802378,
            "Storage_Location_Option_text": "Inside At MI-BOX Secure Storage Center",
            "Sequence": "",
            "Dealer_Lookup": "MI-BOX NWI",
            "Is_Available": "Yes",
            "Added_Time": "12/13/18 08:35:08"
        },
        {
            "Modified_Time": "06/04/18 12:05:46",
            "Storage_Location_Option": "At Customer's Location",
            "ID": 3208680000026802358,
            "Storage_Location_Option_text": "At Customer's Location",
            "Sequence": 1,
            "Dealer_Lookup": "MI-BOX NWI",
            "Is_Available": "Yes",
            "Added_Time": "06/04/18 12:05:46"
        },
        {
            "Modified_Time": "05/08/19 14:59:43",
            "Storage_Location_Option": "Outside At MI-BOX Secure Storage Center",
            "ID": 3208680000026802357,
            "Storage_Location_Option_text": "Outside At MI-BOX Secure Storage Center",
            "Sequence": 2,
            "Dealer_Lookup": "MI-BOX NWI",
            "Is_Available": "No",
            "Added_Time": "06/04/18 12:05:46"
        }
    ]
}
</pre>