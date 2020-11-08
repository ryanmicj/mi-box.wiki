
## Sample Url<br>
`https://creator.zoho.com/api/v2/brianborn11/fergie2-webquote-test/report/All_Available_MI_BOX_Sizes_Report?criteria=Dealer_Lookup.Company_Name="MI-BOX Joliet"`

## Important Fields
The following fields included in this report are particularly important or useful:
<table>
<tr><th>Field Name</th><th>Field Type</th></tr>
<tr><td>Size</td><td>String</td></tr>
<tr><td>Image</td><td>Encoded Binary</td></tr>
<tr><td>Dealer_Lookup</td><td>String</td></tr>
<tr><td>Is_Available</td><td>Yes/No</td></tr>
<tr><td>ID</td><td>String</td></tr>
</table>

## Sample JSon Response Data
<pre>
{
    "code": 3000,
    "data": [
        {
            "Description": "(1-2 Rooms)",
            "Size": "8' x 8'",
            "ID": "3208680000026704664",
            "Sequence": "1",
            "Image": "",
            "Dealer_Lookup": {
                "display_value": "MI-BOX Joliet",
                "ID": "3208680000026762148"
            },
            "Is_Available": "Yes"
        },
        {
            "Description": "(2-3 Rooms)",
            "Size": "12' x 8'",
            "ID": "3208680000026704661",
            "Sequence": "2",
            "Image": "",
            "Dealer_Lookup": {
                "display_value": "MI-BOX Joliet",
                "ID": "3208680000026762148"
            },
            "Is_Available": "Yes"
        },
        {
            "Description": "(3-4 Rooms)",
            "Size": "16' x 8'",
            "ID": "3208680000026704662",
            "Sequence": "3",
            "Image": "",
            "Dealer_Lookup": {
                "display_value": "MI-BOX Joliet",
                "ID": "3208680000026762148"
            },
            "Is_Available": "Yes"
        },
        {
            "Description": "(4-5 Rooms)",
            "Size": "20' x 8'",
            "ID": "3208680000026704663",
            "Sequence": "4",
            "Image": "",
            "Dealer_Lookup": {
                "display_value": "MI-BOX Joliet",
                "ID": "3208680000026762148"
            },
            "Is_Available": "Yes"
        }
    ]
}</pre>