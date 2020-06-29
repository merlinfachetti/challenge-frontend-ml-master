# Challenge - Frontend (Mercado Livre)
This practical test for applicants to the Front-end area of Mercado Livre.

## Overview
Below we present the design and functional description of a small application that will be the basis of the work that you must carry out.

### Technical Features
The application consists of three main components (views of the screens that have to do):

**1. Search box**;<br/>
**2. Search Result** (the display of results);<br/>
**3. Product detail** (the description of the product detail);

## You have to use the following technological stack to build the application:
### → Client:
    ♦ HTML
    ♦ CSS (Desirable to use Sass)
    ♦ JAVASCRIPT (Desirable to use React or Backbone)

**Quickstart**<br/>
Start the project (inside the server directory)
> $ npm install

Start the server
> $ npm start

**Routes**
> http://localhost:3000/ - Home;<br/>
> http://localhost:3000/items?q=exemplo - Search result;<br/>
> http://localhost:3000/item/MLA648219886 - Details of product;

### → Server:
    ♦ Node >= 6
    ♦ Express
    (Rest API returning a JSON with products)

**Quickstart**<br/>
Start the project (inside the server directory)
> $ npm install

Start the server
> $ node server.js

**Routes**
> http://localhost:3001/api - Exhibition;<br/>
> http://localhost:3001/api/items?q=exemplo - Search result;<br/>
> http://localhost:3001/api/items/MLA648219886 - Details of selected product;

#### Note - To solve it, we ask you to take into account:
    ♦ Usability
    ♦ SEO
    ♦ Performance
    ♦ Scalability

## We ask you:
#### ⏹ Based on the given designs, build the following three views:
→ Search box;<br/>
→ Search results;<br/>
→ Product detail;

#### ⏹ The views are independently navigable and have their own URL:
→ Search box: **"/"**<br/>
→ Search results: **"/items?search="**<br/>
→ Product detail: **"/items/:id"**

#### ⏹ Build the following endpoints to be used from the views:
→ /api/items?q=**:query**<br/>

° You should check the following endpoint:<br/>
https://api.mercadolibre.com/sites/MLA/search?q=:query <br/>

And return the results in the indicated format:

    {
        "author": {
        "name": String
        "lastname": String
    },
    categories: [String, String, String, ...],
    items: [
            {
                "id": String,
                "title": String,
                "price": {
                    "currency": String,
                    "amount": Number,
                    "decimals": Number
                    },
                "picture": String,
                "condition": String,
                "free_shipping": Boolean
            },
            {...},
            {...},
            {...}
        ]
    }

   → /api/items/**:id**<br/>

   ° You should check the following endpoints:<br/>
   https://api.mercadolibre.com/items/:id <br/>
   https://api.mercadolibre.com/items/:id/description <br/>

   And return the results in the indicated format:

    {
        "author": {
        "name": String
        "lastname": String
    },
    "item": {
        "id": String,
        "title": String,
        "price": {
                "currency": String,
                "amount": Number,
                "decimals": Number,
            },
            "picture": String,
            "condition": String,
            "free_shipping": Boolean,
            "sold_quantity", Number,
            "description": String,
        },
    }

### Functional description of the application
■ In the search box view, you should be able to enter the product to search for and by submitting the form navigate to the Search Results view, displaying only 4 products. Then, when clicking on one of them, you should navigate to the Product Detail view.

■ Given a product id, you should be able to go directly to the product detail view.


### Deliverable
● Github repository.


