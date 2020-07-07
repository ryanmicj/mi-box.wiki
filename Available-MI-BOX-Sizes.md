
## Sample Url<br>
`https://creator.zoho.com/api/json/fergie2-webquote-test/view/All_Available_MI_BOX_Sizes_Report?authtoken=authToken&scope=creatorapi&zc_ownername=brianborn11&raw=true&criteria=Dealer_Lookup.Company_Name="MI-BOX NWI"`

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
    "Available_MI_BOX_Sizes": [
        {
            "Description": "(2-3 Rooms)",
            "Size": "12' x 8'",
            "Added_User": "brianborn1",
            "ID": 3208680000026704684,
            "Sequence": "2",
            "Image": "",
            "Dealer_Lookup": "MI-BOX NWI",
            "Is_Available": "No",
            "Added_Time": "06/04/18 12:05:46"
        }
}

</pre>