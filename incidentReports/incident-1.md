# Incident: 2026-12-02 HH-mm-ss

## Summary

Betwen 9:30 to 9:37 AM on December 2nd, TWO users encountered failures in purchasing pizzas. This was caused by a failure on the pizza factory at 9:30 AM.

The pizza factory failure was triggered by the chaos testing deliverable. It caused two users to not receive their pizzas after ordering. The team started working on the event by repairing the pizza factory API by clicking a provided link. This minor incident affected few users.

## Detection

This incident was detected when the 500 errors in logs alert was triggered and Gavin was paged and was able to respond and fix the issue in under ten minutes. It will be improved by increasing the initial alert severity for 500 errors.

## Impact

For 7 minutes between 16:30 to 16:37 UTC on 12/02/26, two users had errors purchasing pizzas.
That was 100% of the current active users affected. No support tickets or posts were submitted.

## Timeline

All times are UTC.

- _16:30_ - Pizza factory shutoff triggered by chaos testing deliverable
- _16:30_ - User attempts to purchase pizza and is met with a 500 error
- _16:31_ - Team alerted of 500 error
- _16:36_ - Increased severity alert sent
- _16:37_ - Error source identified as pizza factory dependency error
- _16:38_ - Pizza factory fixed by clicking link in logs, restoring complete functionality

## Response

After receiving a page at 16:31 UTC and then an escalated page at 16:36, Gavin came online at 16:37 UTC in Grafana. No further escalations were needed.

## Root cause

A failure in the pizza factory due to the chaos testing deliverable caused the error.

## Resolution

There was a provided link in the http response from the pizza factory that, when clicked, fixed the pizza factory and resolved any problems.

## Prevention

This root cause was deliberate and malicious on Professor Jenson's part. It was unavoidable.

## Action items

1. Keep active watch of current alerts indicating 500 server errors.
1. When one appears, look at the logs. There should be enough information there to diagnose the error.
