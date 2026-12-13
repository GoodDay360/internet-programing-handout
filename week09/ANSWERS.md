# Week 9 Answers

## Questions

**1.** Why does Booking have an eventId column but Event has no bookingIds column? Where is the “many” side of a 1-N relation stored?

A one-to-many relation keeps the foreign key on the many side. Each Booking row stores the id of its event in `eventId`, so Event does not need a column with a list of booking ids. In Prisma, `bookings Booking[]` only describes that other side; it is not a column in the Event table.

**2.** booked repeats information we could compute with COUNT and SUM over bookings. Why keep it, and what must the code do so it never becomes wrong?

Counting and summing bookings every time an event is shown costs a query and gets slower as bookings grow, so `booked` stores the result. The danger is that it can drift from the real total. Every booking insert or delete has to change `booked` in the same transaction, and the seat check must be part of the update that increments it.

**3.** What is the difference between prisma migrate dev and prisma generate? Which one changes the database?

`migrate dev` compares `schema.prisma` with the database, creates the SQL migration and runs it, so it is the one that changes the database. `generate` rebuilds the TypeScript client in `src/generated` and sends no SQL. You migrate after a schema change and generate after installing or pulling the project.

**4.** A page lists 20 events with their bookings. One version runs 1 query, another runs 21. Name the problem and show how include fixes it.

The slow version runs one query for the 20 events and then one more for each event's bookings, which is 21 round trips. That is the N+1 problem. `include: { bookings: true }` fetches the bookings together with the events, so the number of queries stays roughly the same whether the page shows 20 events or 200.

**5.** Two students book the last seat at the same moment. Explain step by step why the read-check-update version can sell two seats and why the conditional updateMany cannot.

Both requests read `booked = 29` from an event with capacity 30, both decide that one seat fits, and both write 30. The second request never saw the first write, so the event is oversold. With the conditional `updateMany`, the `WHERE` clause checks `booked <= capacity - seats` while PostgreSQL holds the row lock. By the time the second update runs, `booked` is 30, it matches no row, and the service returns 409.
