### Payment Page integration

Add `using MolPayCS;` 

Create MOLPayCS object in order to access the properties of Base: 

```CSharp
MolPayCS.Payment object = new MolPayCS.Payment();
```
Set the values to Post data for MOLPay's payment request
```CSharp
object.Vkey = "xxxxxxx";           //Replace ​xxxxxxxxxx with your MOLPay Verify Key
object.Domain = "XXXXXXX";             //Replace ​XXXXXX with your MOLPay Merchant ID
object.Amount = "100.00";              //2 decimal points numeric value
object.Orderid = "Testing321";         //alphanumeric, 32 characters
object.Bill_name = "MOLPay Test";
object.Bill_email = "example@gmail.com";
object.Bill_desc = "This is used for initiation of payment request";
object.Currency = "MYR";               //2 or 3 chars (ISO-4217) currency code
object.Country = "MY";                  //2 chars of ISO-3166 country code
object.Returnurl = "http://exampleurl"; //Desired returned page after payment page
// All 3 type of url is already combine in this returnurl
```
Set which type of environment with either **Sandbox** or **Production**
```CSharp
object.TypeID = "sandbox" // "sandbox" or "production"
```

If want to set channel for normal integration, add channel values and ask our Technical Support to close the payment options
```CSharp
object.Channel = "CIMBCLICKS";  //channel parameter can refer our API SPECIFICATION FOR MOLPAY INTEGRATION.pdf
```

#### Example
![captu22re](https://user-images.githubusercontent.com/26453374/41218188-d1ce5710-6d8c-11e8-91dd-f7bef6567751.PNG)

Use `object.Pay();` to trigger POST data function
