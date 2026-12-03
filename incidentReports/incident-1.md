# Incident: 2026-12-02 18:39:21
All times are UTC
 
## Summary
 
> [!NOTE]
> Write a summary of the incident in a few sentences. Include what happened, why, the severity of the incident and how long the impact lasted.
 
```md
Between 18:39 and 18:47 on 12/02/26 all users encountered an error where pizza orders were unfulfilled. An outage at the pizza factory started at 18:39. We can only assume they were getting a nicer pizza oven because we really want more pizza.
 
This factory outage caused no pizzas to be able to be delivered. When detected by a developer inspecting the Grafana http logs, he immediately figured out how widespread of an issue it was, noticing orders not going through. As he found the chaos monkey response endpoint being hit he was able to find the URL in the response from the http request and visit the link. This allowed the new pizza oven to get going.
```
 
## Detection
 
> [!NOTE]
> When did the team detect the incident? How did they know it was happening? How could we improve time-to-detection? Consider: How would we have cut that time by half?
 
```md
The incident should have been detected when HTTP requests/minute detected chaos monkey and unfulfilled pizza orders and David Heap was emailed, or when a spike in creation failed was detected, emailing David Heap. Instead it was detected by a developer running traffic and fixing extra alert notifications. He did not have proper alerts in place for creation failures or the abnormal about of errors in the logs.
 
New alerts for creation failures and for an abnormal about of log errors will be set up by David Heap so that future errors will be detected when developers are away.
```
 
## Impact
 
> [!NOTE]
> Describe how the incident impacted internal and external users during the incident. Include how many support cases were raised.
 
```md
For 8 minutes between 18:39 and 18:47  on 12/02/26, the JWT Pizza factory was down.
 
This incident affected 9 customers or 100% of JWT Pizza users, who experienced unfulfilled orders.
 
0 support tickets and 0 social media posts were submitted.
```
 
## Timeline
 
> [!NOTE]
> Detail the incident timeline. We recommend using UTC to standardize for timezones.
> Include any notable lead-up events, any starts of activity, the first known impact, and escalations. Note any decisions or changed made, and when the incident ended, along with any post-impact events of note.
 
```md
All times are UTC.
- _18:39_ - Chaos monkey attacked the factory
- _18:39_ - User experienced an unfulfilled order
- _18:40_ - Chaos monkey attacked the factory
- _18:40_ - User experienced an unfulfilled order
- _18:41:06_ - Chaos monkey attacked the factory
- _18:41:06_ - User experienced an unfulfilled order
- _18:41:58_ - Chaos monkey attacked the factory
- _18:41:58_ - User experienced an unfulfilled order
- _18:41:59_ - Chaos monkey attacked the factory
- _18:41:59_ - User experienced an unfulfilled order
- _18:42_ - Chaos monkey attacked the factory
- _18:42_ - User experienced an unfulfilled order
- _18:43_ - Chaos monkey attacked the factory
- _18:43_ - User experienced an unfulfilled order
- _18:44_ - Chaos monkey attacked the factory
- _18:44_ - User experienced an unfulfilled order
- _18:45_ - Chaos monkey attacked the factory
- _18:45_ - User experienced an unfulfilled order
- _18:46_ - Chaos monkey attacked the factory
- _18:46_ - User experienced an unfulfilled order
- _18:47:02_ - Chaos monkey attacked the factory
- _18:47:02_ - User experienced an unfulfilled order
- _18:47:14_ - Chaos monkey attacked the factory
- _18:47:14_ - User experienced an unfulfilled order
- _18:48_ - Factory link clicked, returns to normal
```
 
## Response
 
> [!NOTE]
> Who responded to the incident? When did they respond, and what did they do? Note any delays or obstacles to responding.
 
```md
**EXAMPLE**:
 
*Note*
Originally I realized that the fake traffic wasn't running while my laptop was closed in my backpack so I started it back up during lunch and left it open while I ate.
 
While online at 18:38, David saw the server errors and unfulfilled requests at 18:46 in HTTP Logs. After confirming that the orders were failing in the Pizzas Purchased Creation Failed metric he found the log messages to confirm the request and response data. At 18:48 he found the link to fix the factory and promptly did so.
```
 
## Root cause
 
> [!NOTE]
> Note the final root cause of the incident, the thing identified that needs to change in order to prevent this class of incident from happening again.
 
```md
35 unknown user login attempts happened returning 404s. This happened at the same time that other orders started failing. The oven seemed to fill up anyways in the pizza factory, saying it was full after the chaos was fixed. These 3 factors at once could have brought down the factory, though the orders were failing before the factory said the oven was full. In fact it was only after the factory came up that I received the oven full error log. After that the requests seemed to work again. If the factory became overloaded with orders that it couldn't fulfill through unauthorized attempts to order pizza it could easily go down. In order to prevent this we could do some penetration tests at JWT Pizza and make sure our backend won't allow that to happen in the requests to the factory. We could also set up a backup temporary factory that can make pizzas while the old factory does a restart to be able to manage the load again. I would also like to make the alerts more descriptive and make sure that I am looking for the correct failures to be alerted on.
```
 
## Resolution
 
> [!NOTE]
> Describe how the service was restored and the incident was deemed over. Detail how the service was successfully restored and you knew how what steps you needed to take to recovery.
> Depending on the scenario, consider these questions: How could you improve time to mitigation? How could you have cut that time by half?
 
```md
By going straight to the logs and finding the error level data I was able to resolve this quickly. I knew where to look at some of the verbose requests and responses that would tell me what was happening. I feel like I was lucky on this and could have easily missed the chaos. I could improve response time in the future by making sure my alerts are looking for the correct failures, contain a description in the email I received of what it detected, and making sure I'm not polluting my email with latency notifications.
```
 
## Prevention
 
> [!NOTE]
> Now that you know the root cause, can you look back and see any other incidents that could have the same root cause? If yes, note what mitigation was attempted in those incidents and ask why this incident occurred again.
 
```md
This seems like the first time it's happened, but this could have been prevented by better testing of the system up front before it was deployed. Backup plans and security holes could have been established and found so that the system won't break when used incorrectly.
```
 
## Action items
 
> [!NOTE]
> Describe the corrective action ordered to prevent this class of incident in the future. Note who is responsible and when they have to complete the work and where that work is being tracked.
 
```md
1. Set up alerts to be more specific, avoiding too many alerts for fake traffic that is hitting the system
2. Do penetration testing before deploying to production
3. Set up a way to roll back to a previous version should the current one go down
 
These will be done by the penetration testing partner request deadline on 12/5 so that the site can be attacked and I will be notified.
```
 
