## Search Product Response
    {
        "products": [
            {
                "id": 2134,
                "name": "addidas",
                "price": 1324,
                "pictureUrl": "https://cataas.com/cat/orange",
                "description": "this is product description",
                "size": [
                    "S",
                    "L",
                    "M"
                ]
            },
            {
                "id": 2135,
                "name": "not addidas",
                "price": 234,
                "pictureUrl": null,
                "description": null,
                "size": []
            }
        ]
    }

## Add product to cart request
    {
        "productId": 2134,
        "size": "S"
    }

## Get current user cart items response
    {
        "cartItems": [
            {
                "id": 0,
                "product": {
                    "id": 2134,
                    "name": "addidas",
                    "price": 1324,
                    "pictureUrl": "https://cataas.com/cat/orange",
                    "description": "this is product description",
                    "size": [
                        "S",
                        "L",
                        "M"
                    ]
                },
                "user": {
                    "id": 1
                },
                "size": "S"
            }
        ]
    }

## Get current user address response
    {
        "address": {
            "id": 1,
            "address": "1/234 Mary road",
            "name": "John doe",
            "postCode": "5000",
            "subProvince": "Bang pra",
            "province": "krug thep",
            "user": {
                "id": 1
            }
        }
    }


## Pay with credit card request
    {
        "cardNo": "4000 6200 0000 0007",
        "name": "John doe",
        "cvv": "737",
        "expiration_month": 2,
        "expiration_year": 2025
    }