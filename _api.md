***


# `SeeHouse APIs Detail`

***

> # Customer APIs Access:
1. Registration API with POST method : `localhost/customer/register/`
```bash
{
    "first_name":"...",
    "last_name":"...",
    "phone_number":"...",
    "email":"...",
    "password":"..."
}
```
2. Token API with POST Method : `localhost/customer/token/`
```bash
{
    "phone_number":"...",
    "password":"..."
}
```
3. Refresh Token API with POST Method : `localhost/customer/token/refresh/`
```bash
{
    "refresh":"..."
}
```

4. Customer Login API with GET Method: `localhost/customer/login/`
 

> # Vendor APIs Access:
1. Registration API with POST Method : `localhost/vendor/register/`
```bash
{
    "first_name":"...",
    "last_name":"...",
    "phone_number":"...",
    "email":"...",
    "tin_number":"...",
    "password":"..."
}
```
2. Token API with POST Method : `localhost/vendor/token/`
```bash
{
    "phone_number":"...",
    "password":"..."
}
```
3. Refresh Token API with POST Method : `localhost/vendor/token/refresh/`
```bash
{
    "refresh":"..."
}
```

4. vendor Login API with GET Method: `localhost/vendor/login/`

5. Service list API with GET Method : `localhost/vendor/service/`

6. Creating New shop with POST Method : `localhost/vendor/service/create/`

```bash
{
            "shop_name":"....",
            "shop_number":"...",
            "shop_type":"...",
            "shop_title":"...",
            "fields":"...",
            "about":"...",
            "service_started":"YY-MM-DD"
}
```

7. Updating Shop data with PATCH method: `localhost/vendor/service/update/`

```bash
{
            "shop_title":"...",
            "fields":"...",
            "about":"...",
            "delivery_days":5
}
```

> # Product APIs Access:

1. Product Category list API with GET Method : `localhost/product/category/`

2. Product Subcategory list API with GET Method with category ID : `localhost/product/category/subcategory/`
```bash
{
    "category_id":1
}
```

3. Product list API with GET Method with subcategory ID : `localhost/product/`
```bash
{
    "subcategory_id":1
}
```
4. New Product Creating API with POST Method : `localhost/product/create/`
```bash
{
            "shop_name":"....",
            "product_name":"...",
            "product_code":"...2",
            "subcategory_name":"...",
            "description":"...",
            "stock":...,
            "price":...
}
```
5. Product update API with PATCH Method with product ID : `localhost/product/update/`
```bash
{
    "id":1,
    "description":"...",
    "stock":...,
    "price":...,
    "rating":...,
    "is_active":"..."
}
```