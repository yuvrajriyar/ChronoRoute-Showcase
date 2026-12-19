# ChronoRoute

**Work in progress · v0.3** · [Try the departure slider](https://yuvrajriyar.vercel.app/projects/chronoroute)

On drives from Fresno to Tustin, I kept wondering whether I could spend less time behind the wheel by leaving later. The answer depends on how much later I am willing to arrive.

[![Public case study preview](preview.png)](https://yuvrajriyar.vercel.app/projects/chronoroute)

The public demo illustrates the original comparison. The chart notes below describe the v0.3 development build.

## Two possible departures

| Leave | Drive | Arrive |
|---|---:|---|
| 12:30 pm | 5 h 25 min | 5:55 pm |
| 2:30 pm | 4 h 55 min | 7:25 pm |

The later departure saves **30 minutes of driving** but gets you there **90 minutes later**. With a 7 pm deadline, only the first option works. These are illustrative estimates, not live traffic predictions.

## How the planner works

```mermaid
flowchart LR
  A[Departure window] --> B[Candidate times]
  B --> C[Estimated arrivals]
  C --> D[Enforce deadline]
  D --> E[Compare feasible trips]
  E --> F[Show trade-offs]
```

The prototype supports sample trips, user-entered estimates and comparisons with recorded journeys. The public case study uses a fixed example.

**Reading the charts:** Compare separates driving duration from local arrival time. Optimum highlights the selected departure and marks missed deadlines in red. The planner compares individual departure times, so the lines between them are visual guides.

## Reproduce the comparison

A standalone JavaScript example using minutes from midnight on the same day, in one time zone:

```js
const trips = [{ leave: 750, drive: 325 }, { leave: 870, drive: 295 }];
const feasible = trips.filter(t => t.leave + t.drive <= 19 * 60);
console.log(feasible.map(t => t.leave)); // [750], or 12:30 pm
```

**Next:** Compare estimates with actual trips before treating the results as forecasts. The full planner and ranking implementation remain private.
