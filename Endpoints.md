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
- GET Customer URI: 