# Incident: 2026-11-28 19-04-40 UTC

## Summary

Between 19:04 and 19:25 UTC, 5 simulated users encountered failures when ordering pizza. The event was triggered by a scheduled chaos test initiated at 04:34 UTC. The chaos test was designed to evaluate monitoring, investigation, and recovery procedures by intentionally introducing a fault in the application.

The fault caused pizza creation requests to fail, preventing successful order completion. The incident was detected using Grafana metrics when the Creation Failure alert was triggered. Investigation began by reproducing the problem while monitoring network traffic through the browser developer too, which revealed a recovery mechanism. This low-severity incident affected a traffic simulation consisting of 5 users and resulted in 15 new pizza creation failures.

There was no further impact because the affected traffic consisted entirely of simulated users and no real customers were impacted.

## Detection

This incident was detected when the Creation Failure alert was triggered and Spencer Hill was emailed at 19:05 UTC. The alert was observed at 19:10 UTC, and investigation began at 19:15 UTC after reviewing the Grafana dashboard, confirming the pizza creation failures.

Time-to-detection could be improved by reducing the the alert evaluation interval. At the time fo the incident, alerts were evaluated very minute, creating a possible delay between the start of a failure and when the alert is triggered. The alert was triggered 20 seconds after the first failure because the incident started near the end of the one-minute interval. In a less favorable scenario, the same configuration could have resulted in a longer detection delay. Reducing the evaluation interval would allow incidents to be detected more quickly.

## Impact

For 14 minutes between 19:04 UTC and 19:18 UTC on 11/28/26, users were not able to purchase pizzas due to the factory being unable to fulfill orders as part of the chaos test.

This incident affected 5 simulated customers, who experienced 500 errors when trying to buy pizzas.

There were no support tickets or social media posts as the only affected users were simulated.

## Timeline

All times are UTC.

- _04:34_ - Chaos test was initiated
- _16:44_ - No data alert triggered for Creation failures metric due to inactivity
- _16:49_ - No data alert was resolved by ordering 22 pizzas. This reset the Creation failures count to 1.
- _16:51_ - Pizza creation latency alert goes off as a result purposeful creation failure
- _16:54_ - Pizza creation latency alert is resolved on its own
- _19:04_ - Incident occurs triggering Creation failure alert
- _19:15_ - Engineer begins investigating incident, after observing 12 creation failures.
- _19:18_ - Engineer identifies "followLinkToEndChaos" attribute in failed network response and accesses recovery URL. Pizza creation failures cease with 16 total recorded failures (15 new during incident), and successful sales resume.
- _19:24_ - Creation failure alert is resolved
- _19:38_ - Behavior remains normal with no additional pizza creation failures observed.

## Response

After receiving an email at 19:05 UTC, Spencer Hill came online at 19:15 UTC and began investigating using the Grafana dashboard.

No additional responders were required. A delay of ten minutes occurred between the alert notificaiton and the start of the investigation.

## Root cause

The root cause of this incident was a scheduled chaos test that was initiated at 4:34 UTC.

## Resolution

The service was restored by reproducing the ordering process while monitorying network traffic in the browswer developer tools. Inspection of the failed request response revealed a 'followLinkToEndChaos' recovery URL. Accessing this URL terminated the chaos event, after which pizza creation failures ceased and successful orders resumed.

The incident was considered resolved when the Creation failures metric stopped increasing, successful order were processed normally, and the alert was resolved at 19:24 UTC. System behavior cointinued to be monitered until 19:38 UTC, at which point normal operation was confirmed.

## Prevention

No prior incidents with the same root cause exist. The root cause was an intentional chaos engineering exercise designed to test operational readiness. As the failure was deliberately introduced, no mitigation was previously required. Instead, lessons learned from this incident will be used to improve detection and response procedures during future exercises.

## Action items

1. Reduce the Grafana alert evaluation interval to decrease the maximum possible detection delay and improve time-to-detection for future incidents.
