# Issue Key: MOFFAT-27

*Fictional investigation based on the Moffat Bay Lodge reservation workflow.*

**Summary**

Investigate why My Stays shows a different nightly rate from a new booking

**Outcome and value**  
A guest sees $195.00 per night for an Alder Suite reservation in My Stays and $204.75 when reviewing a new booking for the same room type. Determine whether the confirmed reservation was repriced or the two pages are showing rates from different points in time.

**Scope**  
Trace how the Flask booking summary, confirmation page, and My Stays get their prices. Compare a confirmed three-night reservation with a new three-night booking for the same room type using fictional data in the disposable MySQL test database.

**Done when**  
- Record the nightly rate and total shown by each page, along with the database fields that supply them.
- Check whether the existing pytest cases cover the confirmed reservation after the catalog rate changes.
- Decide whether to open a pricing fix and document the evidence behind that decision.

## Example comments

**Comment**  
Traced the new booking summary to `RoomType.current_nightly_rate` and the confirmation and My Stays pages to the saved `Reservation.nightly_rate` and `Reservation.total_cost`. Next I’ll compare what the three pages show for the same room type and stay length.

**Comment**  
With the catalog at $204.75 per night, the new three-night booking showed $614.25, while the confirmation and My Stays still showed the saved $195.00 per night and $585.00 total. I’ll check the existing pytest coverage before deciding whether this needs a pricing fix.

**Completion update**  
Closed as expected behavior because the confirmed stay retained its saved rate and total, and the new booking used the current catalog rate. The existing pytest cases cover the historical nightly rate on both confirmed-stay pages, so no pricing fix is needed.

## Source references

- [Flask reservation routes](https://github.com/alexander-hunt/Moffat-Bay-Vacations/blob/217c903f1ab977f905aa8a6c321edebc9710c8f8/moffat_bay/reservations/routes.py#L31-L63)
- [Booking summary template](https://github.com/alexander-hunt/Moffat-Bay-Vacations/blob/217c903f1ab977f905aa8a6c321edebc9710c8f8/moffat_bay/templates/reservations/summary.html#L15-L20)
- [Reservation tests](https://github.com/alexander-hunt/Moffat-Bay-Vacations/blob/217c903f1ab977f905aa8a6c321edebc9710c8f8/tests/test_reservations.py#L215-L287)
