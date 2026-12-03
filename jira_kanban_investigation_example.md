# MOFFAT-27 · Investigate a nightly rate difference

**Status** — Done  
**Resolution** — Expected behavior. The guest’s confirmed stay kept its original price. No pricing fix was needed.

## Guest report

In this fictional example, a guest booked three nights in an Alder Suite at Moffat Bay Lodge for $195.00 per night. Later, a new booking for the same room type showed $204.75 per night, while the original reservation in My Stays still showed $195.00. Did the lodge change the price of the confirmed stay?

## What the team checked

The team compared the same room type and stay length on three pages after the rate change, using sample data in a test database.

| Page | Nightly rate | Three-night total | Where the price comes from |
| --- | ---: | ---: | --- |
| New booking summary | $204.75 | $614.25 | Current room rate, multiplied by three for the total |
| Confirmation for the original stay | $195.00 | $585.00 | The rate and total saved when the guest confirmed |
| My Stays for the original stay | $195.00 | $585.00 | The same saved rate and total |

## Example Jira updates

**In progress** — I’ve compared the three pages. Before closing the ticket, I’ll check whether the automated tests cover both pages that display the confirmed stay.

**Done** — Existing tests check that Confirmation and My Stays display the saved $195.00 nightly rate when the current rate is $204.75. The new booking summary also has a test for the $204.75 rate and $614.25 total.
