This is the first journal of many with in this project i order to track the project progress and to have the same understanding of the system.

## Prequistes

- firebase
- expressjs
- JSON web token

## Table of content

- Add Checkout Order
- Search
- Verificaion
- Updata
- Authentication

## Add Checkout Order

- Route: _/addCheckOutOrder_
- Method: POST
- Body:

```
{
    Items:[
        {
            item_name: String,
            item_price: String,
            item_quantity: String
        },
        ],
    Account: {
        owner_name: String,
        owner_logo_link: String,
        account_number: String
    },
    is_purchased: Boolean
}
```

- Verify

#### To Do

- Store into firebase with Unique_ID

## Verification

This is a method named Verify that were mentioned in addCheckOutOrder route.

#### To Do

- verify the account number
- validate the Items
- - If the name, price and quantity attributes are null or unset

## Search

- Route: /search/:id
- Method: GET
- Params: id
- Description: it accepts the id of the checkout order and search for it using the id, then return the checkoutorder object to the client.

### To do

- search a checkout order from firebase and return the checkout order if availiable; error if not;

## Update

- Route: /update/:id
- Method: POST
- Params: id
- Body:

```
{
    is_purchased: Boolean
}
```

- Description: it accepts the id as parameter and update the is_purchased attribute of the checkoutorder object as true or false based o the payment process success.

## Authenticate

- Route: auth
- Method: POST
- Body:

```
{
    email: String,
    password: String,
    app_id: String
}
```

- Description: the user is require to be authenticated before accessing any route. This autentication will return a token that expires with in 60 minute.
- if the client authenticated, the client can access:
- - /addCheckoutOrder
- - /search:id
