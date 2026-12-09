# Choose What Customers See for Each Status

Your status names are written for your team ("0.3 Technician notified", "Waiting on Dave"). Give a
status a **customer name** and your customers see that name on their booking in your customer portal.
Leave it blank and customers never see the status at all.

**Bookings -> Settings -> Stage Statuses**, or navigate to `/admin/bookings/settings/stage-statuses`

---

## Setting It Up

1. Go to **Bookings -> Settings -> Stage Statuses**
2. Choose the stage tab (**Incoming**, **Undergoing** or **Completed**)
3. Click the **pencil** next to a status (or **Add Status** for a new one)
4. Fill in **Customer sees as**, for example "Waiting for parts" (up to 60 characters)
5. Click **Save**

Under each status name the list shows **Customers see: …**, or **Private (customers see nothing)**.

## Rules

- **Every status starts private.** Nothing changes for customers until you fill in a customer name
- **Customers never see the status name itself**, only the customer name
- **Blank = private.** Clear the box and save to hide a status again
- Customers still see the stage (for example "In progress") as before; the customer name shows as one
  line under it

## Where Customers See It

On their bookings list and on the booking page in your **customer portal** (shop / storefront app),
once Inte.Team has released the matching portal update.

---

## Common Questions

**Can my customers see my internal status names?**
No. Customers only ever see the **Customer sees as** name, and only for statuses where you filled it in.
Statuses without one are private.

**How do I show customers that their repair is waiting for parts?**
Edit your "Waiting for parts" status (Undergoing tab, pencil), type a customer name such as
"Waiting for parts" in **Customer sees as**, and save. Customers whose booking is in that status see it
under the stage on their booking.

**How do I hide a status from customers again?**
Edit it, clear **Customer sees as**, and save.
