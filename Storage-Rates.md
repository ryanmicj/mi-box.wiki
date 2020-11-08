It is possible to query this report and get ALL Storage Rates, but it should be queried per-dealer to avoid lengthy operations that return more data than neccesary.

## Sample Url<br>
`https://creator.zoho.com/api/v2/brianborn11/fergie2-webquote-test/report/All_Storage_Rates_Report?criteria=Dealer_Lookup.Company_Name="MI-BOX NWI"`

## Important Fields
The following fields included in this report are particularly important or useful:
<table>
<tr><th>Field Name</th><th>Field Type</th></tr>
<tr><td>Size_text</td><td>String</td></tr>
<tr><td>Storage_Location_Options_lookup</td><td>String</td></tr>
<tr><td>Rate</td><td>Currency</td></tr>
<tr><td>ID</td><td>String</td></tr>
</table>

## Sample JSON Response Data
<pre>
{
    "code": 3000,
    "data": [
        {
            "Modified_Time": "12/13/18 08:28:44",
            "Description": "(1-2 Rooms)",
            "Size_text": "8' x 8'",
            "Rate": "119.00",
            "Storage_Location_Options_lookup": {
                "display_value": "At Customer's Location",
                "ID": "3208680000026802358"
            },
            "Location_Size_Text": "At Customer's Location 8' x 8'",
            "ID": "3208680000026802458",
            "Sequence": "1",
            "Storage_Location_Option_text": "At Customer's Location",
            "Size_lookup": {
                "display_value": "8' x 8'",
                "ID": "3208680000026704681"
            },
            "Dealer_Lookup": {
                "display_value": "MI-BOX NWI",
                "ID": "3208680000026762156"
            },
            "Added_Time": "06/04/18 12:06:13"
        },
        {
            "Modified_Time": "12/13/18 08:28:57",
            "Description": "(1-2 Rooms)",
            "Size_text": "8' x 8'",
            "Rate": "129.00",
            "Storage_Location_Options_lookup": {
                "display_value": "Outside At MI-BOX Secure Storage Center",
                "ID": "3208680000026802357"
            },
            "Location_Size_Text": "Outside At MI-BOX Secure Storage Center 8' x 8'",
            "ID": "3208680000026802459",
            "Sequence": "2",
            "Storage_Location_Option_text": "Outside At MI-BOX Secure Storage Center",
            "Size_lookup": {
                "display_value": "8' x 8'",
                "ID": "3208680000026704681"
            },
            "Dealer_Lookup": {
                "display_value": "MI-BOX NWI",
                "ID": "3208680000026762156"
            },
            "Added_Time": "06/04/18 12:06:13"
        },
        {
            "Modified_Time": "12/13/18 08:29:06",
            "Description": "(3-4 Rooms)",
            "Size_text": "16' x 8'",
            "Rate": "189.00",
            "Storage_Location_Options_lookup": {
                "display_value": "At Customer's Location",
                "ID": "3208680000026802358"
            },
            "Location_Size_Text": "At Customer's Location 16' x 8'",
            "ID": "3208680000026802460",
            "Sequence": "3",
            "Storage_Location_Option_text": "At Customer's Location",
            "Size_lookup": {
                "display_value": "16' x 8'",
                "ID": "3208680000026704682"
            },
            "Dealer_Lookup": {
                "display_value": "MI-BOX NWI",
                "ID": "3208680000026762156"
            },
            "Added_Time": "06/04/18 12:06:13"
        },
        {
            "Modified_Time": "12/13/18 08:29:16",
            "Description": "(3-4 Rooms)",
            "Size_text": "16' x 8'",
            "Rate": "199.00",
            "Storage_Location_Options_lookup": {
                "display_value": "Outside At MI-BOX Secure Storage Center",
                "ID": "3208680000026802357"
            },
            "Location_Size_Text": "Outside At MI-BOX Secure Storage Center 16' x 8'",
            "ID": "3208680000026802461",
            "Sequence": "4",
            "Storage_Location_Option_text": "Outside At MI-BOX Secure Storage Center",
            "Size_lookup": {
                "display_value": "16' x 8'",
                "ID": "3208680000026704682"
            },
            "Dealer_Lookup": {
                "display_value": "MI-BOX NWI",
                "ID": "3208680000026762156"
            },
            "Added_Time": "06/04/18 12:06:13"
        },
        {
            "Modified_Time": "06/04/18 12:09:13",
            "Description": "(4-5 Rooms)",
            "Size_text": "20' x 8'",
            "Rate": "229.00",
            "Storage_Location_Options_lookup": {
                "display_value": "At Customer's Location",
                "ID": "3208680000026802358"
            },
            "Location_Size_Text": "At Customer's Location 20' x 8'",
            "ID": "3208680000026802456",
            "Sequence": "5",
            "Storage_Location_Option_text": "At Customer's Location",
            "Size_lookup": {
                "display_value": "20' x 8'",
                "ID": "3208680000026704683"
            },
            "Dealer_Lookup": {
                "display_value": "MI-BOX NWI",
                "ID": "3208680000026762156"
            },
            "Added_Time": "06/04/18 12:06:13"
        },
        {
            "Modified_Time": "06/04/18 12:09:47",
            "Description": "(4-5 Rooms)",
            "Size_text": "20' x 8'",
            "Rate": "239.00",
            "Storage_Location_Options_lookup": {
                "display_value": "Outside At MI-BOX Secure Storage Center",
                "ID": "3208680000026802357"
            },
            "Location_Size_Text": "Outside At MI-BOX Secure Storage Center 20' x 8'",
            "ID": "3208680000026802457",
            "Sequence": "6",
            "Storage_Location_Option_text": "Outside At MI-BOX Secure Storage Center",
            "Size_lookup": {
                "display_value": "20' x 8'",
                "ID": "3208680000026704683"
            },
            "Dealer_Lookup": {
                "display_value": "MI-BOX NWI",
                "ID": "3208680000026762156"
            },
            "Added_Time": "06/04/18 12:06:13"
        }
    ]
}
</pre>