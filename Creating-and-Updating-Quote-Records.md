When creating a new quote, the full quote data needs to be supplied in teh body of the request.  No logic will executed by Zoho when the API call is made, so all values need to be properly filled before creating the record.  Likewise, when updating a request, only the supplied fields will be updated - no business process will be executed to alter the data in any way.

A quote is created by calling the endpoint with a POST request.  To update a quote, a PATCH request is made to the endpoint.  As with other requests, the Authorization header is used to specify the OAuth token.

## Sample CREATE endpoint<br>
`https://creator.zoho.com/api/v2/brianborn11/fergie2-webquote-test/form/Give_a_Quote`

## Sample UPDATE endpoint<br>
`https://creator.zoho.com/api/v2/brianborn11/fergie2-webquote-test/form/Give_a_Quote/{quoteId}`

## Important Fields
The following fields included in this report are particularly important or useful:
<table>
<tr><th>Field Name</th><th>Field Type</th><th>Related Form</th></tr>
<tr><td>Destination_Serviced_Postal_Code</td><td>String</td><td>[Serviced Postal Codes](https://github.com/ryanmicj/mi-box/wiki/Serviced-Postal-Codes)</td></tr>
<tr><td>Starting_Delivery_Serviced_Postal_Code</td><td>String</td><td>[Serviced Postal Codes](https://github.com/ryanmicj/mi-box/wiki/Serviced-Postal-Codes)</td></tr>
<tr><td>Get_Pricing_For_Service_Type_lookup</td><td>String</td><td>[Service Types](https://github.com/ryanmicj/mi-box/wiki/Service-Types)</td></tr>
<tr><td>Storage_Location_Options_Lookup</td><td>String</td><td>[Storage Locations](https://github.com/ryanmicj/mi-box/wiki/Storage-Locations)</td></tr>
<tr><td>Dealer_Lookup</td><td>String</td><td>Dealer Record ID<td></td>
<tr><td>Select_Add_Ons</td><td>String</td><td>[Additional Items](https://github.com/ryanmicj/mi-box/wiki/Additional-Items)<td></td>
<tr><td>Select_Box_Sizes_sub</td><td>String</td><td>[Available MI-BOX Sizes](https://github.com/ryanmicj/mi-box/wiki/Available-MI-BOX-Sizes)<td></td>
<tr><td>Initial_Delivery</td><td>Currency</td><td></td></tr>
<tr><td>Monthly_Rental</td><td>Currency</td><td></td></tr>
<tr><td>Relocation_Fee</td><td>Currency</td><td></td></tr>
<tr><td>Final_Pick_Up</td><td>Currency</td><td></td></tr>
<tr><td>Discount</td><td>Currency</td><td></td></tr>
</table>

The "Select_Add_Ons" and "Select_Box_Sizes_sub" fields are subform entries and are arrays of records.  Multiple items can be added a single quote.

The following fields will need to be computed based on the selections made by the user: 
* Initial_Delivery
* Monthly_Rental
* Relocation_Fee
* Final_Pick_Up
* Discount

The content of the response body is determined by the "results" field of the Request body.  This element has an item named "fields" that allows the user to specify which fields from the created/updated quote should be returned in the response.  In the example Request body given below, onlyt he "Quote" and "ID" fields are requested.  "Quote" is a sequence variable associated with the quote, and ID is the UID for that specific record.

## Sample JSON Request Body
<pre>
{
    "data": {
        "Have_a_Promo_Code1": "",
        "Email": "",
        "Discount": "",
        "Initial_Delivery": "0.00",
        "Phone_Number": "",
        "Destination_Serviced_Postal_Code": "3208680000026799545",
        "Name": "v2 Test",
        "Get_Pricing_For_Service_Type_lookup": "3208680000026797835",
        "Box_Orders_lookup": "",
        "Storage_Location_Options_Lookup": "3208680000026802357",
        "Quote_Status": "Follow Up",
        "Dealer_Lookup": "3208680000026762156",
        "Notes": "This quote was updated using the Zoho Creator v2 APIs.",
        "Unit_Size": "",
        "Total_Due_Prior_To_Delivery": "0.00",
        "Monthly_Rental": "0.00",
        "Relocation_Fee": "",
        "Final_Pick_Up": "0.00",
        "Starting_Delivery_Serviced_Postal_Code": "3208680000026802161",
        "Storage_Location": "Outside At MI-BOX Secure Storage Center",
        "Promotional_Discounts": "",
        "Select_Add_Ons": [
            {
                "Quantity": "1",
                "Add_Ons": "3208680000029450201",
                "Dealer_Lookup": "3208680000026762156"
            }
        ],
        "Select_Box_Sizes_sub": [
            {
                "Quantity": "1",
                "Available_MI_BOX_Sizes_lookup": "3208680000026704683",
                "Notes": "20x8 Box"
            }
	]
    },
    "result": {
        "fields": [
            "Quote",
            "ID"
        ],
        "message": true,
        "tasks": true
    }
}
</pre>

## Sample JSON Response Body
<pre>
{
    "code": 3000,
    "data": {
        "Quote": "5891",
        "ID": "3208680000029455032"
    },
    "message": "Data Added Successfully!"
}
</pre>
