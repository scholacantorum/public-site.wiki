Before you can add a “Buy Subscriptions” or “Buy Tickets” button to a page, you have to have a “product ID” for the product (subscription or ticket) that you want to sell.  You also need to define how purchases of that product are handled.  This is a five-step process.

## Step 1: Define the product and SKUs in Stripe’s Test Mode

Go to the test mode dashboard](https://dashboard.stripe.com/test/dashboard),
click on "Orders" in the sidebar, and then click on "Products" underneath it.
This shows the list of defined products.  "Donation" is a product, and there's a
product for each subscription and for each seating of each performance.  To add
a new product, click the "New" button at the top right.

In the "Create a product" dialog, only a few fields are important for us:

* The product "Name" is what gets displayed at the top of the order details
  dialog.

* If we are going to accept coupon codes to give discounts on this product,
  enter "coupon" in the "Attributes" field.  Otherwise, leave it blank.

* Put in a recognizable ID for the product.  The patterns currently in use are
  `subscription-YYYY-YY` for subscriptions and `ticket-YYYY-MM-DD` for concert
  and event tickets.

* Turn off the "Shippable" checkbox (unless of course the product you're adding
  actually is something shippable).

Once you've added the product, you must add at least one SKU for the product.
Find the "Inventory" heading, and click the gray "Add SKU" link on the right
side of the page next to that heading.  In the Amount field, enter the full
price of the product (without coupon codes).  (Since the web site order form
does not display cents, make sure to use a whole dollar amount.)  In the "ID"
field, put in a recognizable ID for the SKU (usually the same as the ID for the
product).  If we're accepting coupon codes for the product, there will be a
"Coupon" field; put a single dash "-" in it to indicate that this SKU is used
when no coupon code is given.

If we are accepting coupon codes for the product, you now need to adding an
additional SKU for each coupon code.  In those SKUs, the "Amount" is the price
we want to charge when the code is given (again, a whole dollar amount).  The
"ID" must be something different, usually by adding a suffix (e.g.
`ticket-YYYY-MM-DD-sub` for the subscriber discount for a ticket).  The "Coupon"
field should contain the coupon code.

## Step 2: Create the order confirmation text

When anyone orders anything from our web site, we send them a confirmation
email.  One paragraph of that email comes from a template associated with the
product that was purchased, such as

```
We confirm your purchase of QTY ticket(S) to “For the Love of Bach” on Saturday,
November 3, 2018, for $PRICE_EACH.  This performance is at 7:30pm at
{{% venue fccpa %}}.  Please bring this email (printed or on-screen) to the
will-call desk to claim your ticket(S).  Please arrive 15–20 minutes early in
order to find parking, claim your ticket(S), and be seated before the
performance begins.
```

You need to create this confirmation template for each product ID you define.
Put it in the `confirms/«product-ID».md` file.  In this template you can use
the following interpolations:

* `PRICE` will be replaced with the price per unit of the product being ordered,
  after taking any coupon codes into account
* `QTY` will be replaced with the quantity being ordered.  If the quantity is
  one, the word “one” will be used; otherwise, the quantity in digits will be used.
* `(S)` and `(ES)` will be replaced with “s” and “es”, respectively, if the
  quantity is greater than one.  If the quantity is one, they are simply removed.
* `_EACH` is replaced with “ each” if the quantity is greater than one, and removed
  otherwise.
* `DONATION` is replaced with the donation amount (for donation-only orders).

## Step 3: Test placing an order

On the sandbox site, place an order for this new product.  Verify every stage of
the order process, including the confirmation email and the row added to the
“Sandbox Orders” spreadsheet.

## Step 4: Define the product and SKUs in Stripe’s Live Mode

Repeat step 1, but in live mode instead of test mode.  Make sure to create
everything exactly the same way.

## Step 5: Publish the sandbox to production.

Publish the sandbox to production in the usual way.

⚠️ If you need to change the product or SKU parameters later, you can change them in Stripe.  But make sure you make *some* change to the site afterward, and republish.  It doesn't matter what change you make, but the site won't be rebuilt with the Stripe changes until you do.
