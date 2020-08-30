Data Transfer Model

Whilst there isn't much data to be transferred, it is important that we know which days are booked and which times are booked. We of course need to send those bookings too.

Receiving Data
- dates: Provides an array of dates which should be shown on a particular date
- times/day-month-year: Provides an array of times available for the provided date

Sending Data
- make-appointment POST: providing an object of form:
```
{
    from: <DateTime>
    to: <DateTime>
}
```