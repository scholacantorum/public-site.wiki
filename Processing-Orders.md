The web site uses [Stripe](https://stripe.com/) as its payment processor,
and also as its primary storage and reporting source for historical order
information.  Google Sheets is used as a secondary storage and reporting source.

Like most payment processors, Stripe has a "Live" mode and a "Test" mode, whose
data are entirely separate.  Our production site (scholacantorum.org) uses
"Live" mode, and our sandbox site (new.scholacantorum.org) uses "Test" mode.
The two sites use different Google Sheets for tracking as well.

## Getting Order Information from Stripe

The Stripe dashboard has a wealth of information about orders and sales.  On
the Home tab, you can see graphs and analysis of sales over time.  On the
Orders tab, you can see all of the orders that have been processed.  On the
Balance tabe, you can see information about when Stripe deposits amounts to our
bank account.

Stripe uses complex order ID codes like `or_DWiZzcQvBFsqPp` to identify orders.
We use nice, simple order numbers.  You can find our order number in the
"Metadata" section of a Stripe order page.  You can also put an order number in
the search box and Stripe will find it.

## Getting Order Information from Google Sheets

Stripe's dashboard gives a lot of detailed information about orders, but it's
not too great at giving summaries like "show me all of the orders for the
November concert".  Also, Stripe can only track orders placed through it; it
can't track offline orders paid with checks or cash.  For both reasons, we use
Google Sheets as a second source for reporting data.

Every time an order is placed through the web site, or changed later (e.g. by
refunding part of it), the spreadsheet in Google Sheets automatically gets
updated.  You can use the filtering and rearranging tools in Google Sheets to
get whatever views of the data you need.  Also, you can add notes to the rows
in the sheet with comments if needed, and you can add additional rows to track
offline sales.

A few caveats:

* Don't change the column layout.  Adding new columns to the right is fine.
  Resizing and hiding columns is fine.  But don't remove any of the existing
  columns and don't add any new ones in between the existing columns.
* Don't make any changes to data entered by the automation.  They may get
  overwritten the next time the automation runs.  (You can freely change the
  "Office Notes" column or the columns to the right of that; they won't get
  overwritten.)
* Don't add new rows with anything that looks like a Stripe order ID (e.g.
  `or_DWiZzcQvBFsqPp`) in the "ProcessorOrderNumber" column.  It might get
  overwritten.

## Processing Refunds

Refunds are handled through the Stripe dashboard.  Find the order you want to
refund in the Stripe dashboard (e.g. by searching).

If you want to refund the entire order, click on the pencil icon next to "PAID"
at the top right of the order page, and change the order status to "Canceled".

If you want to refund just part of an order, click the pencil icon next to the
product you want to refund, and choose one of the options there.

When you refund an order (completely or partially), the Google spreadsheet will
be updated to reflect the new net effect of the order.  If the customer originally
bought two tickets and then you refunded one, the spreadsheet will show a purchase
of one ticket.  If you refund an entire order, it is removed from the spreadsheet
altogether.  As a result, the spreadsheet always reflect the current state and can
be used to generate will-call lists and such.  If the history of an order is
needed, it’s all available in the Stripe dashboard.

