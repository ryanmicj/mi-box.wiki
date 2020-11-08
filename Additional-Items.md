
## Sample Url<br>
`https://creator.zoho.com/api/v2/brianborn11/fergie2-webquote-test/report/All_Add_Ons?criteria=Dealer_Lookup.Company_Name="MI-BOX Joliet"`

## Important Fields
The following fields included in this report are particularly important or useful:
<table>
<tr><th>Field Name</th><th>Field Type</th></tr>
<tr><td>Item_Name</td><td>String</td></tr>
<tr><td>Item_Description</td><td>String</td></tr>
<tr><td>Cost</td><td>Currency</td></tr>
<tr><td>Required_Order_Item</td><td>Boolean</td></tr>
<tr><td>Recurring_Charge</td><td>Boolean</td></tr>
<tr><td>Taxable</td><td>Boolean</td></tr>
<tr><td>ID</td><td>String</td></tr>
</table>

## Sample JSON Response Data
<pre>
{
    "code": 3000,
    "data": [
        {
            "Item": "02",
            "Retail_Price": "15.26",
            "Gross_Margin": "8.63",
            "Item_Name": "$3,000 Coverage",
            "Required_Order_Item": "false",
            "Recurring_Charge": "true",
            "Item_Description": "$3,000 Coverage",
            "ID": "3208680000026669948",
            "Dealer_Lookup": {
                "display_value": "MI-BOX Joliet",
                "ID": "3208680000026762148"
            },
            "Cost": "6.63",
            "Max_Quantity": "1",
            "Taxable": "false"
        },
        {
            "Item": "03",
            "Retail_Price": "21.78",
            "Gross_Margin": "11.89",
            "Item_Name": "$5,000 Coverage",
            "Required_Order_Item": "false",
            "Recurring_Charge": "true",
            "Item_Description": "$5,000 Coverage",
            "ID": "3208680000026669947",
            "Dealer_Lookup": {
                "display_value": "MI-BOX Joliet",
                "ID": "3208680000026762148"
            },
            "Cost": "9.89",
            "Max_Quantity": "1",
            "Taxable": "false"
        },
        {
            "Item": "04",
            "Retail_Price": "38.08",
            "Gross_Margin": "20.04",
            "Item_Name": "$10,000 Coverage",
            "Required_Order_Item": "false",
            "Recurring_Charge": "true",
            "Item_Description": "$10,000 Coverage",
            "ID": "3208680000026669946",
            "Dealer_Lookup": {
                "display_value": "MI-BOX Joliet",
                "ID": "3208680000026762148"
            },
            "Cost": "18.04",
            "Max_Quantity": "1",
            "Taxable": "false"
        },
        {
            "Item": "05",
            "Retail_Price": "54.38",
            "Gross_Margin": "28.19",
            "Item_Name": "$15,000 Coverage",
            "Required_Order_Item": "false",
            "Recurring_Charge": "true",
            "Item_Description": "$15,000 Coverage",
            "ID": "3208680000026669945",
            "Dealer_Lookup": {
                "display_value": "MI-BOX Joliet",
                "ID": "3208680000026762148"
            },
            "Cost": "26.19",
            "Max_Quantity": "1",
            "Taxable": "false"
        },
        {
            "Item": "01",
            "Retail_Price": "12.00",
            "Gross_Margin": "7.00",
            "Item_Name": "$2,000 Coverage",
            "Required_Order_Item": "false",
            "Recurring_Charge": "true",
            "Item_Description": "$2,000 Coverage",
            "ID": "3208680000026669944",
            "Dealer_Lookup": {
                "display_value": "MI-BOX Joliet",
                "ID": "3208680000026762148"
            },
            "Cost": "5.00",
            "Max_Quantity": "1",
            "Taxable": "false"
        }
    ]
}</pre>