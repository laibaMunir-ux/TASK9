# Findings

| Requirement | Problem | Suggested fix (example values, confirm with clinic) |
|---|---|---|
| R-02 | Speed and peak load are not measurable. | Respond within 3 seconds with 50 simultaneous users. |
| R-03 | Double booking and simultaneous requests are not defined. | No doctor may have overlapping appointments; the first confirmed request wins. |
| R-04, R-05 | The two rules contradict each other. | Default is 15 minutes; a doctor may set 10 to 30. |
| R-06 | No reminder time or channel. | Send an SMS 24 hours before. |
| R-07 | No cancellation cut-off. | Online cancellation closes 2 hours before. |
| R-08 | Usability cannot be tested. | A first-time user aged 65+ can book within 5 minutes. |
| R-09 | Access roles and protection are undefined. | Encrypt records; list the roles that may view them. |
| R-01, R-10 | No phone booking or emergency handling. | Receptionists book phone requests; reserve emergency slots. |
| R-11 | "Active" is undefined. | Active means booked and not yet completed or cancelled. |
| R-12 | Availability is vague. | State the hours and an uptime target. |
| R-13 | Depends on an unstated policy and may be out of scope. | Include the policy or remove the requirement. |
| Missing | No clinic administrator functions. | Add schedule and user account management. |
