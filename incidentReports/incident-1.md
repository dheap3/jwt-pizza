# Incident: 2026-12-02 11:39:21

## Summary

> [!NOTE]
> Write a summary of the incident in a few sentences. Include what happened, why, the severity of the incident and how long the impact lasted.

```md
Between 11:39 and 11:47 on 12/02/26 all users encountered an error where pizza orders were unfulfilled. An outage at the pizza factory started at 11:39. We can only assume they were getting a nicer pizza oven because we really want more pizza.

This factory outage caused no pizzas to be able to be delivered. When detected by a developer inspecting the Grafana http logs, he immediately figured out how widespread of an issue it was, noticing orders not going through. As he found the chaos monkey response endpoint being hit he was able to find the URL in the response from the http request and visit the link. This allowed the new pizza oven to get going.
```

## Detection

> [!NOTE]
> When did the team detect the incident? How did they know it was happening? How could we improve time-to-detection? Consider: How would we have cut that time by half?

```md
The incident should have been detected when HTTP requests/minute detected chaos monkey and unfulfilled pizza orders and David Heap was emailed, or when a spike in creation failed was detected, emailing David Heap. Instead it was detected by a developer managing alerts during his lunch break. He did not have proper alerts in place for creation failures or the abnormal about of errors in the logs.

New alerts for creation failures and for an abnormal about of log errors will be set up by David Heap so that future errors will be detected when developers are away.
```

## Impact

> [!NOTE]
> Describe how the incident impacted internal and external users during the incident. Include how many support cases were raised.

```md
**EXAMPLE**:

For 8 minutes between 11:39 and 11:47  on 12/02/26, the JWT Pizza factory was down.

This incident affected 9 customers 100% of JWT Pizza users, who experienced unfulfilled orders.

0 support tickets and 0 social media posts were submitted.
```

## Timeline

> [!NOTE]
> Detail the incident timeline. We recommend using UTC to standardize for timezones.
> Include any notable lead-up events, any starts of activity, the first known impact, and escalations. Note any decisions or changed made, and when the incident ended, along with any post-impact events of note.

```md
All times are UTC.
- _11:39_ - Chaos monkey attacked the factory
- _11:39_ - User experienced an unfulfilled order
- _11:40_ - Chaos monkey attacked the factory
- _11:40_ - User experienced an unfulfilled order
- _11:41:06_ - Chaos monkey attacked the factory
- _11:41:06_ - User experienced an unfulfilled order
- _11:41:58_ - Chaos monkey attacked the factory
- _11:41:58_ - User experienced an unfulfilled order
- _11:41:59_ - Chaos monkey attacked the factory
- _11:41:59_ - User experienced an unfulfilled order
- _11:42_ - Chaos monkey attacked the factory
- _11:42_ - User experienced an unfulfilled order
- _11:43_ - Chaos monkey attacked the factory
- _11:43_ - User experienced an unfulfilled order
- _11:44_ - Chaos monkey attacked the factory
- _11:44_ - User experienced an unfulfilled order
- _11:45_ - Chaos monkey attacked the factory
- _11:45_ - User experienced an unfulfilled order
- _11:46_ - Chaos monkey attacked the factory
- _11:47_ - User experienced an unfulfilled order
- _11:47:02_ - Chaos monkey attacked the factory
- _11:47:02_ - User experienced an unfulfilled order
- _11:47:14_ - Chaos monkey attacked the factory
- _11:47:14_ - User experienced an unfulfilled order
- _11:48_ - Factory link clicked, returns to normal
```

## Response

> [!NOTE]
> Who responded to the incident? When did they respond, and what did they do? Note any delays or obstacles to responding.

```md
**EXAMPLE**:

*Note*
Originally I realized that the fake traffic wasn't running while my laptop was closed in my backpack so I started it back up during lunch and left it open while I ate.

While online at 11:38, David saw the server errors and unfulfilled requests at 11:46 in HTTP Logs. After confirming that the orders were failing in the Pizzas Purchased Creation Failed metric he found the log messages to confirm the request and response data. At 11:48 he found the link to fix the factory and promptly did so.
```

## Root cause

> [!NOTE]
> Note the final root cause of the incident, the thing identified that needs to change in order to prevent this class of incident from happening again.

```md
**EXAMPLE**:

A bug in connection pool handling led to leaked connections under failure conditions, combined with lack of visibility into connection state.
```

## Resolution

> [!NOTE]
> Describe how the service was restored and the incident was deemed over. Detail how the service was successfully restored and you knew how what steps you needed to take to recovery.
> Depending on the scenario, consider these questions: How could you improve time to mitigation? How could you have cut that time by half?

```md
**EXAMPLE**:
By Increasing the size of the BuildEng EC3 ASG to increase the number of nodes available to support the workload and reduce the likelihood of scheduling on oversubscribed nodes

Disabled the Escalator autoscaler to prevent the cluster from aggressively scaling-down
Reverting the Build Engineering scheduler to the previous version.
```

## Prevention

> [!NOTE]
> Now that you know the root cause, can you look back and see any other incidents that could have the same root cause? If yes, note what mitigation was attempted in those incidents and ask why this incident occurred again.

```md
**EXAMPLE**:

This same root cause resulted in incidents HOT-13432, HOT-14932 and HOT-19452.
```

## Action items

> [!NOTE]
> Describe the corrective action ordered to prevent this class of incident in the future. Note who is responsible and when they have to complete the work and where that work is being tracked.

```md
**EXAMPLE**:

1. Manual auto-scaling rate limit put in place temporarily to limit failures
1. Unit test and re-introduction of job rate limiting
1. Introduction of a secondary mechanism to collect distributed rate information across cluster to guide scaling effects
```
