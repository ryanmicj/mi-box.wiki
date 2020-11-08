Some dealers will offer promotional discounts, which should be figured into the quote pricing.

## Sample Url<br>
`https://creator.zoho.com/api/v2/brianborn11/fergie2-webquote-test/report/All_Promotional_Discounts_Report?criteria=Dealer_Lookup.Company_Name="MI-BOX Joliet" %26%26 Is_Available="Yes"`

## Important Fields
The following fields included in this report are particularly important or useful:
<table>
<tr><th>Field Name</th><th>Field Type</th></tr>
<tr><td>Promo_Code</td><td>String</td></tr>
<tr><td>Discount</td><td>Currency</td></tr>
<tr><td>Description</td><td>String</td></tr>
<tr><td>Is_Available?</td><td>Boolean</td></tr>
</table>

## Sample JSON Response Data
<pre>
{
    "code": 3000,
    "data": [
        {
            "Description": "$20 off",
            "Discount": "20.00",
            "Promo_Code": "2020",
            "ID": "3208680000026791958",
            "Sequence": "1",
            "Dealer_Lookup": {
                "display_value": "MI-BOX Joliet",
                "ID": "3208680000026762148"
            },
            "Is_Available": "Yes"
        }
    ]
}
</pre>