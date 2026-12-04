# Link a Ticket to a Booking

Connect a customer's support ticket to one of their bookings. Then your ticket replies and the
customer's answers move the booking's status, the same way as replies in Conversations.

**Conversations -> Tickets -> a ticket -> Booking -> Link to a booking… -> Link**

---

## Before You Start

- Your company needs the Enquiries on the scheduler switched on (ask InteTeam). Without it the
  **Booking** block is not shown
- For the status to change, an admin sets the reply statuses first (see
  [Booking Status Follows the Conversation](17-status-follows-conversation.md))
- You need the **Full Access** role or higher to link or unlink
- Only tickets from a customer can be linked. Internal tickets have no **Booking** block

## Link the Ticket

1. Open the ticket
2. In **Booking**, open **Link to a booking…**. It lists this customer's open bookings (Incoming and
   Undergoing), newest first
3. Pick the booking and click **Link**

The block now shows the booking's reference and status. Click it to open the booking. The booking's
**History** shows that the ticket was linked.

To change it, pick another booking and click **Link**. To remove it, click **Unlink**.

## Replying

Once the ticket is linked, a tick box appears under the reply:
**Set status to "…" when sent**. It is ticked. Leave it ticked and send, and the booking moves to your
"When we reply" status. Untick it to reply without changing the status.

The tick box only shows when your reply would change the status.

## When the Customer Answers

When the customer answers on the ticket (in their portal or by email) while the booking is on your
"When we reply" status, the booking moves to your "When the customer answers" status. On the
scheduler's **Enquiries** it shows under **Customer replied**.

If someone has already moved the booking on, the customer's answer does not change it.

---

## Common Questions

**How do I connect a customer's ticket to their booking?**
Open the ticket, then in **Booking** pick the booking under **Link to a booking…** and click **Link**.

**The booking I want is not in the list.**
The list shows only this customer's open bookings (Incoming and Undergoing). A booking under another
customer record, or a completed one, cannot be linked.

**I don't see the Booking block.**
It needs the Enquiries switched on for your company, and a ticket from a customer (not an internal
ticket).
