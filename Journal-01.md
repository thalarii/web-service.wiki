# Journal

Database related objects and functions

mongoose objects

- `CheckoutOrder`
- `Developer`

---

## Objects

### CheckoutOrder object

```node
{
    id: String,
    items:[
        {
            item_name: String,
            item_price: String,
            item_quantity: String,
            item_image_link: String
        },
        ],
    account: {
        owner_name: String,
        owner_logo_link: String,
        account_number: String
    },
    is_purchased: Boolean
}
```

### Developer Object

```node
{
    app_id: String,
    email: String,
    password: String
}
```

## Methods

### Methods on CheckOutOrder

---

- `Store`
  : _stores CheckOutOrder into the database_
- `Search`
  : _search for a single CheckOutOrder using a given `id`_
- `Update`
  : _update the `is_purchased` attribute using a given `id`_

### Methods on Developer

---

- `register`: _it only requires email and password for now_
- `authenticate`: [ **temporary** ] _authenticte a given developer using email and password_
