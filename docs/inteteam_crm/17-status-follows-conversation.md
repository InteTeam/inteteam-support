# Booking Status Follows the Conversation

Let a booking's status change by itself when you reply to the customer, and again when the customer
answers. Your booking lists can then show which jobs are waiting on the customer and which customers
have answered and need you next.

**Bookings -> Settings -> Stage Statuses**, or navigate to `/admin/bookings/settings/stage-statuses`

Nothing changes until you pick a status. A company that sets nothing sees no difference anywhere.

---

## Before You Start

You need the statuses you want to use. For example, in the **Incoming** stage:

- "Waiting for customer"
- "Customer answered"

Create them first on the same screen (see [Stage Statuses](14-booking-statuses.md)).

## Setting It Up

Only **Admins** and **Full Access** team members can save these settings. Other roles can see them.

1. Go to **Bookings -> Settings -> Stage Statuses**
2. Scroll to the card **Status when messaging the customer or the team**
3. Each stage (**Incoming**, **Undergoing**, **Completed**) has four dropdowns:
   - **When we reply to the customer**: the status the booking gets when you send a reply
   - **When the customer answers**: the status it gets when the customer writes back
   - **When we message the team**: the status it gets when you add a note with **Notify assigned team**
     ticked (see [Message the Technician](13b-message-the-technician.md))
   - **When the technician answers**: the status it gets when the technician adds a note, only while
     the booking is still in the "When we message the team" status
4. Pick a status from that stage, or **Don't change**
5. Click **Save**

Each dropdown only lists the statuses of its own stage. You can set one stage and leave the others on
**Don't change**.

If Enquiry follow-up is switched on for your company, bookings in these statuses show on the
scheduler's **Enquiries** list, for every stage you set: new enquiries, jobs you are working on and
finished jobs (see [Scheduler: Enquiries](55-scheduler-enquiries.md)).

## Replying From Conversations

When you open a conversation in **Conversations** that is linked to a booking, and that booking's
stage has a "When we reply" status, a tick box shows under the message box:

**Set status to "Waiting for customer" when sent** (with your status name)

- It is **ticked** by default. Send as usual and the booking moves to that status
- **Untick** it for a message that should not change the status. For example, "See you tomorrow"
  to a customer whose booking is "Ready for collection"
- The tick box comes back ticked when you open another conversation

The same tick box shows on an **AI draft** card, so approving a draft works the same way as
typing a reply.

The tick box is **not** shown when:

- the conversation is not linked to a booking (open the **⋮** menu at the top of the conversation
  and choose **Link booking**)
- the booking's stage has no "When we reply" status
- the booking is already in that status

## When the Customer Answers

When the customer sends an SMS or WhatsApp message in a linked conversation, or answers on a support
ticket linked to the booking, the booking moves to the
"When the customer answers" status, **but only if it is still in the "When we reply" status** of its
stage. If someone has already moved the booking on (for example to "Repairing"), the customer's
message does not change it.

## What Never Happens

- **No message to the customer.** A status set this way never sends the customer an automatic status
  message (status automations do not run for it). They were just written to, or just wrote to you
- **No status change if the send fails.** The status changes only after your message is sent
- **The stage never changes.** Only the status inside the current stage changes
- **Automatic messages don't count.** Visit notices, status notices and auto-replies never change
  the status. Only a reply sent by a person (typed or an approved AI draft) does

## Where It Works

| Sent from | Changes the status |
|---|---|
| SMS reply in Conversations | Yes |
| WhatsApp text reply in Conversations | Yes |
| AI draft approved in Conversations | Yes |
| WhatsApp **template** or photo/file | No, these have no tick box |
| Support ticket reply, once the ticket is linked to a booking (see [Link a Ticket to a Booking](58-link-a-ticket-to-a-booking.md)) | Yes |
| Support ticket reply, ticket not linked | No |
| Email, phone calls | No |

## Seeing What Changed

Each change is saved in the booking's **History** as **Status Updated**, showing the old and new
status. A change from your reply shows **by** the person who sent it. A change from the customer's
answer shows **by System**.

## Deleting a Status

If you delete a status used here, its setting goes back to **Don't change**.

---

## Common Questions

**I replied but the status didn't change.**
Check that:
1. The conversation is linked to a booking (**⋮ -> Link booking**)
2. The booking's current stage has a "When we reply" status on the settings card
3. The tick box was ticked when you pressed Send
4. It was a text reply, not a WhatsApp template or a photo

**Why didn't the status change when I sent a WhatsApp template?**
Templates and photos/files have no tick box, so they never change the status. A template is usually
the first message after WhatsApp's 24-hour window has closed, not a reply. Change the status by hand
if you need to.

**The customer answered but the booking stayed where it was.**
The "When the customer answers" status only applies while the booking is still in the "When we
reply" status. If the booking had already been moved to another status, it stays there on purpose,
so a customer's "thanks" can't knock a job out of "Repairing".

**Can I use it for some stages only?**
Yes. Leave the dropdowns of the other stages on **Don't change**.

**Is the customer told about the new status?**
No. A status set this way never sends the customer a message.
