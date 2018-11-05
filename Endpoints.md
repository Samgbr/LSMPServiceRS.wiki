# Order Endpoints
- GET Order by orderID URI: http://localhost:8082/Order/orderservice/order/{orderID}
- POST and PUT Order URI: http://localhost:8082/Order/orderservice/order
```Body
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<orderRequest>
    <orderID>OR88964</orderID>
    <profileID>SH45452</profileID>
    <orderDate>03/11/2018</orderDate>
    <shipAddressID>AD78984</shipAddressID>
    <orderDetails>
        <orderDetailID>OD45456</orderDetailID>
        <orderID>OR88964</orderID>
        <orderedQuantity>1.0</orderedQuantity>
        <productID>BO89789</productID>
    </orderDetails>
    <orderDetails>
        <orderDetailID>OD45457</orderDetailID>
        <orderID>OR88964</orderID>
        <orderedQuantity>2.0</orderedQuantity>
        <productID>BO45457</productID>
    </orderDetails>
</orderRequest>
```
- DELETE Order URI: http://localhost:8082/Order/orderservice/order/{orderID}

# Customer Endpoints
- GET All Customer Profile URI: http://localhost:8082/Customer/shopperservice/shoppers
- GET a Customer Profile URI: http://localhost:8082/Customer/shopperservice/shopper/{profileID}
- POST and PUT Customer Profile URI: http://localhost:8082/Customer/shopperservice/shopper
```<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<customerRequest>
    <loginID>Dam4572</loginID>
    <firstName>Dan</firstName>
    <middleName>Peter</middleName>
    <lastName>Yoda</lastName>
    <email>dp@gmail.com</email>
    <shopperType>prime</shopperType>
    <addresses>
        <addressID>AD78984</addressID>
        <city>Chicago</city>
        <shopperProfileID>SH45451</shopperProfileID>
        <state>IL</state>
        <street>Clark st.</street>
        <zipcode>60600</zipcode>
    </addresses>
    <phones>
        <phoneID>PH78981</phoneID>
        <phoneNumber>3127339977</phoneNumber>
        <type>mobile</type>
    </phones>
    <bills>
        <billID>BI78984</billID>
        <creditCardNumber>1245565678981414</creditCardNumber>
        <cvv>123</cvv>
        <expiryMonth>10</expiryMonth>
        <expiryYear>21</expiryYear>
    </bills>
</customerRequest>
```
- DELETE Customer Profile URI: http://localhost:8082/Customer/shopperservice/shopper/{profileID}