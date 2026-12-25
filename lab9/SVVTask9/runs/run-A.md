# Run A

Start time: ____  
End time: ____

| ID | Item | Answer | Evidence | Where question came from |
|---|---|---|---|---|
| C-01 | Does every speed requirement state a numeric time limit? | No | R-02: "quickly" has no number. | Rule: testable |
| C-02 | Is every usability requirement measurable? | No | R-08: "user-friendly" cannot be tested. | Rule: clear; risk: elderly patients excluded |
| C-03 | Are the statements about appointment length consistent with each other? | No | R-04, R-05: fixed 15 minutes versus 10 to 30 minutes. | Rule: no contradictions; user: Doctor |
| C-04 | Does the SRS define what counts as a double booking? | No | R-03: term is not defined. | Risk: double booking |
| C-05 | Does the SRS say what happens when two users book the same slot at once? | No ? | R-03: simultaneous booking is not covered. | Risk: busy Monday double booking |
| C-06 | Does the SRS state when a reminder is sent? | No | R-06: "before appointments" gives no time. | Risk: missed appointments |
| C-07 | Does the SRS name the reminder channel? | No | R-06: no SMS, call or email stated. | User: Patient |
| C-08 | Does the SRS state a cancellation cut-off time? | No | R-07: cancellation allowed at any time. | Risk: wasted slots |
| C-09 | Does the SRS say which roles may view a patient's medical record? | No | R-09: no roles listed. | User: Data protection officer |
| C-10 | Does the SRS name a method for protecting stored records? | No | R-09: "securely" is undefined. | Risk: privacy breach |
| C-11 | Does the SRS provide phone booking for patients who cannot book online? | No ? | R-01, R-10: only online and walk-in booking. | Risk: elderly patients excluded |
| C-12 | Does the SRS say how an emergency walk-in is handled when no slot is free? | No | R-10: no emergency rule. | Risk: emergency patients; user: Receptionist |
| C-13 | Does the SRS state how many simultaneous users must be supported? | No | R-02: no peak load given. | Risk: Monday mornings |
| C-14 | Does the SRS state the exact hours of availability? | No | R-12: "normal working hours" is undefined. | Rule: unambiguous |
| C-15 | Is every referenced business rule written out in the SRS? | No ? | R-13: clinic policy is not included. | Rule: complete |
| C-16 | Does the SRS define an "active appointment"? | No | R-11: term is not defined. | User: Patient |
| C-17 | Does the SRS give the clinic administrator a way to manage doctor schedules? | No | Missing requirement (related: R-05). | User: Clinic administrator |
| C-18 | Does the SRS let doctors view their daily schedule? | Yes | R-14. | User: Doctor |
| C-19 | Does the SRS let receptionists book walk-in patients? | Yes | R-10. | User: Receptionist |
