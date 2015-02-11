Stripe vs Balanced
==================

spent yesterday reading the docs of Stripe and Balanced.

Stripe is a build-a-bear solution. There offer a lot of template functionality and lots of hand-holding. Balanced is more of a lego solution. There's everything you need and more flexibility, but you have to put it together yourself.

In the end, I think both could work. However, I'm afraid that there are legal consequences to both. I need to understand the laws that have changed recently and their implications. Our choice between the 2 should be decided by which is a better legal fit. To this end, I'd like to know exactly which laws changed. (or Marcus should decide)

| Stripe                                                                                                               | Both                 | Balanced                                                                                        |
|----------------------------------------------------------------------------------------------------------------------|---------------------:|:-----------------------------------------------------------------------------------------------:|
|                                                                                                |             Customer |                                     has associated "roles"                                      |
|                                                                                                                      |                      | Card Holds (reserves a dollar amount on a credit card to be captured (debited) at a later date) |
| Plans, Subscriptions, Discounts, Coupons                                                                             |                      |                                             Orders                                              |
| Invoice (statements of what a customer owes for a particular billing period, including subscriptions, invoice items) |        similar to... |                  Debit (transaction consisting of obtaining (charging) money)                   |
|                                                                                                                      |             Disputes |                                                                                                 |
|                                                                                                                      | Events and Callbacks |                                                                                                 |
| File uploads                                                                                                         |                      |                                                                                                 |

Stripe abstracts the differences between credit, debit, and prepaid. Balances maintains seperate classes and methods for each.

Stripe provides Plans, subscriptions, discounts and coupons. Balanced requires you to implement such.

Stripe is (perhaps overly?) complicated. Balance is more "standard"

Balances seems to have better support for bank accounts

stripe has file uploads, useful for storing drivers license

http://blog.localon.com/2013/11/21/why-we-switched-from-stripe-to-balanced/

| service  | Pros                                                                                                                                                         | Cons                                                                                                                                                |
|---------:|-------------------------------------------------------------------------------------------------------------------------------------------------------------:|----------------------------------------------------------------------------------------------------------------------------------------------------:|
|   Stripe |                                                                                                                      Almost white-labeled API Really nice UI | Lack of ACH debits. Lack of soft credit card description Stripe Connect is not the right solution for marketplaces Vague support answers No roadmap |
| Balanced | Balanced White-labeled API UI could be better ACH debits Allows creating escrow holdings which are essential for a marketplace Clear roadmap + great support |                                                                                                                                                     |

-	Balanced allows us to specify what appears on a customer’s credit card statement
-	Balanced’s ability to charge bank accounts directly is also an invaluable feature.
-	Stripe has vague/poor/no support for ACH

Stripe Marketplace vs Stripe Connect
====================================

https://support.stripe.com/questions/stripe-connect-vs-sending-transfers-via-api

-	Marketplace is for selling. It helps a seller setup a virtual store. ex: salesman
-	Connect is for paying. It guides a buyer through the process of inputting payment info. ex: cashier

Balanced escrow
---------------
- https://docs.balancedpayments.com/1.1/guides/escrow/

> Funds must be paid to merchants within 30 days of the charge.


More reading
---------
- http://en.wikipedia.org/wiki/Automated_Clearing_House
- http://en.wikipedia.org/wiki/Escrow