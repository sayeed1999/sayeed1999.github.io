# Designing Fault Tolerant Payment Systems

When you are designing payment systems, you cannot write CRUDs as ordinary CRUDs. There are much more to it..

We will cover two scenarios:

- [Payment journey](#payment-journey)
- [Refund journey](#refund-journey)

## Payment Journey

Imagine the scenario below:

<img src="assets/pay-01.jpg" alt="Payment journey: create sale as pending, capture fund, then update the sale to captured, or to declined on a definitive error" width="362">

What if every 1 of 10,000 payments get connection drop on `Create Sale {status: pending}` step?

Now look at the scenario below:

<img src="assets/pay-02.jpg" alt="Payment journey with recovery: on a transport error while creating the sale, find the original sale and, if found, continue to capture fund" width="513">

Instead of allowing 1 of 10,000 payments to fail, we ask the database "`Was the sale entry persisted?`"

---

Now what if we start getting `Capture Fund` step to drop connection in every 1 of 10,000 payments too?

<img src="assets/pay-03.jpg" alt="Payment journey with capture recovery: on a connection drop during capture fund, get the transaction status and, if the capture succeeded, update the sale to captured" width="513">

We mitigated the problem asking the **Payment service** "`Was the payment captured successfully?`"

---

Now imagine a user has initiated the payment & waiting for response, should he wait for all of it?
Nah!

Let's see the diagram below:

<img src="assets/pay-04.jpg" alt="Payment journey with background update: the user is told whether the payment succeeded or failed while the sale status is updated in the background" width="703">

See, instead of making the user wait for db updates, we pushed that work in background, and responded the user quickly about his payment status.

Now what happens if `Update Sale` step fails to update the sale status to `captured`?? Nothing..

The user is informed the payment succeeded. Now, it's our job to fix buggy rows in reconciliation periodically, giving the user a fault-tolerant experience.

---

## Refund Journey

Imagine the most happy path for a refund journey:

<img src="assets/refund-01.jpg" alt="Refund journey: find the sale for the refund, decline if it is not found, otherwise process the refund and report success to the user" width="532">

We find the original sale first, even if a transport error forces a second lookup, and only then we process the refund: no sale, no refund. Customer happy! :D

But in real payment systems, **a pay or refund is not one operation**. It is atleast 3 operations: *a. Create refund entry b. Initiate refund in payment microservice c. Update refund entry.*

<img src="assets/refund-02.jpg" alt="Refund journey in three steps: create a pending refund entry, initiate the refund transaction, then update the refund entry to reversed and return the result to the user" width="532">

Now, just like we covered **Payment journey**, let's put all blocks that guard if connection drops amid any steps during `Create Void, Initiate Refund, or Update Void`.

<img src="assets/refund-03.jpg" alt="Refund journey with recovery: look up the sale, refund entry or transaction status when a connection drops, then return the result to the user while the refund and sale entries are updated in the background" width="642">

See, we have pushed db update task for Refund & Sale entries in background, since customer should not wait for this.

Stop for a moment and celebrate if you've got this far. :celebrate:

---

Now comes the most difficult question: "`What if the Sale for Void has status 'pending'?`"

Here you can take two paths:

1. Reject refund request. On its retry, if it gets a valid status, it will proceed.
2. Query payment microservice from Void to cross-check Sale's status if its stale.
    - If a valid status found, update db, the proceed with the void.

Follow the diagram below:

<img src="assets/refund-04.jpg" alt="Refund journey when the sale status is pending: cross-check a stale sale status with the payment microservice before proceeding with the refund" width="752">

---

If you have completed upto this, now ask yourself "Is building payment systems just like building CRUD?" No, there is much more to it when you attempt to build a fault tolerant one.

When you think about each customer's request, and disagree to let fail every 1 of 10,000 payments or even 1 of 100,000 payments, you definitely need hard engineering on it!
