Stripe vs Balanced
==================

spent yesterday reading the docs of Stripe and Balanced.

Stripe is a build-a-bear solution. There offer a lot of template functionality and lots of hand-holding. Balanced is more of a lego solution. There's everything you need and more flexibility, but you have to put it together yourself.

In the end, I think both could work. However, I'm afraid that there are legal consequences to both. I need to understand the laws that have changed recently and their implications. Our choice between the 2 should be decided by which is a better legal fit. To this end, I'd like to know exactly which laws changed. (or Marcus should make the decision based on his greater understanding of legalese.)

Also, Balanced imposes limits which may not be big enough for our purposes. 

| Stripe                                             | Both                 | Balanced                                                                                        |
|----------------------------------------------------|---------------------:|:-----------------------------------------------------------------------------------------------:|
|                                                    |             Customer |                                     has associated "roles"                                      |
|                                                    |                      | Card Holds (reserves a dollar amount on a credit card to be captured (debited) at a later date) |
| Plans, Subscriptions, Discounts, Coupons, Invoices |                      |                                             Orders                                              |
|                                                    |             Disputes |                                                                                                 |
|                                                    | Events and Callbacks |                                                                                                 |
| File uploads                                       |                      |                                                                                                 |

Stripe abstracts the differences between credit, debit, and prepaid. Balances maintains seperate classes and methods for each.

Stripe provides Plans, subscriptions, discounts and coupons. Balanced requires you to implement such.

Balances seems to have better support for bank accounts

stripe has file uploads, useful for storing drivers license

http://blog.localon.com/2013/11/21/why-we-switched-from-stripe-to-balanced/

| service  | Pros                                                                                                                                                         | Cons                                                                                                                                                |
|---------:|-------------------------------------------------------------------------------------------------------------------------------------------------------------:|----------------------------------------------------------------------------------------------------------------------------------------------------:|
|   Stripe |                                                                                                                      Almost white-labeled API Really nice UI | Lack of ACH debits. Lack of soft credit card description Stripe Connect is not the right solution for marketplaces Vague support answers No roadmap |
| Balanced | Balanced White-labeled API UI could be better ACH debits Allows creating escrow holdings which are essential for a marketplace Clear roadmap + great support |                                                                                                                                                     |

-	Balanced allows us to specify what appears on a customer’s credit card statement
-	Balanced’s ability to charge bank accounts directly is also an invaluable feature.
-	Stripe has vague/poor support for ACH

Stripe Marketplace vs Stripe Connect
====================================

https://support.stripe.com/questions/stripe-connect-vs-sending-transfers-via-api

-	Marketplace is for selling. It helps a seller setup a virtual store. ex: salesman
-	Connect is for paying. It guides a buyer through the process of inputting payment info. ex: cashier

Balanced escrow
---------------

-	https://docs.balancedpayments.com/1.1/guides/escrow/

> Funds must be paid to merchants within 30 days of the charge.

Stripe limits
--------------

https://support.stripe.com/questions/what-is-the-maximum-amount-i-can-charge-with-stripe
>
There is a technical limitation of 999,999.99, regardless of the currency, though we don't impose any other limitations atop that. There are no weekly or monthly limits to the amount you can charge through Stripe.

Balanced Limits
----------------

https://docs.balancedpayments.com/1.1/overview/#transaction-limits
```
Card debits - $15,000 per transaction
Card credits - $2,500 per transaction
Bank account (ACH) debits - $15,000 per transaction, see requirements section below
Bank account (ACH) credits - $15,000 per transaction
```

ACH
---
http://mitchellwfox.com/2012/10/26/ach-payments-for-web-developers/
>
There are two kinds of ACH transactions – a “push”, where a user instructs their bank to send money to another bank (that of your business), and a “pull”, where a user authorizes one bank (i.e. that of your business, through your web application) to request money from another bank.

Both Stripe and Balances allow ACH payouts. However, Stripe does NOT allow "inbound" ACH payments

More reading
------------

-	http://en.wikipedia.org/wiki/Automated_Clearing_House
-	http://en.wikipedia.org/wiki/Escrow