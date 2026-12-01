\# Use Case Definitions: UC-17 to UC-24



\*\*Project:\*\* AI Baby Insights – Parenting Assistant



\*\*Folder:\*\* `docs/use-cases/uc-17-24/`



\---



\## UC-17: Take Behavior Quiz



| Item | Definition |

|---|---|

| Use case ID / name | UC-17 - Take Behavior Quiz |

| User story | US-17 |

| Description | Guides the user through a short rule-based questionnaire about a silent or inactive baby. |

| Primary actor(s) | Registered User (abstract actor; Parent and Caregiver inherit from it) |

| Secondary actor(s) | None |

| Precondition | User is logged in (UC-02) |

| Association | Registered User -- UC-17 (Parent and Caregiver inherit this association) |

| Include (always uses) | UC-18 View Quiz Result; Apply Rule Set |

| Included by | None |

| Extend (this use case is the extension) | None |

| Extended by (optional behaviour added) | None |

| Generalization | Actor generalization: Parent and Caregiver are specializations of Registered User |



\*\*Figure 17:\*\* Use case diagram for UC-17 Take Behavior Quiz.



\---



\## UC-18: View Quiz Result



| Item | Definition |

|---|---|

| Use case ID / name | UC-18 - View Quiz Result |

| User story | US-18 |

| Description | Maps quiz answers to a result (normal rest, keep monitoring, seek medical help) and recommended next step. |

| Primary actor(s) | Registered User (abstract actor; Parent and Caregiver inherit from it) |

| Secondary actor(s) | None |

| Precondition | User is logged in (UC-02) |

| Association | Registered User -- UC-18 (Parent and Caregiver inherit this association) |

| Include (always uses) | Map Answers to Result |

| Included by | UC-17 Take Behavior Quiz includes UC-18 |

| Extend (this use case is the extension) | None |

| Extended by (optional behaviour added) | None |

| Generalization | Actor generalization: Parent and Caregiver are specializations of Registered User |



\*\*Figure 18:\*\* Use case diagram for UC-18 View Quiz Result.



\---



\## UC-19: Play Soothing Sound



| Item | Definition |

|---|---|

| Use case ID / name | UC-19 - Play Soothing Sound |

| User story | US-19 |

| Description | Plays a calming sound from the library with an optional timer. |

| Primary actor(s) | Registered User (abstract actor; Parent and Caregiver inherit from it) |

| Secondary actor(s) | None |

| Precondition | User is logged in (UC-02) |

| Association | Registered User -- UC-19 (Parent and Caregiver inherit this association) |

| Include (always uses) | Load Sound Library |

| Included by | UC-20 Suggest Soothing Sound includes UC-19 |

| Extend (this use case is the extension) | None |

| Extended by (optional behaviour added) | Set Sleep Timer extends UC-19 \[condition: user sets a timer] |

| Generalization | Actor generalization: Parent and Caregiver are specializations of Registered User |



\*\*Figure 19:\*\* Use case diagram for UC-19 Play Soothing Sound.



\---



\## UC-20: Suggest Soothing Sound



| Item | Definition |

|---|---|

| Use case ID / name | UC-20 - Suggest Soothing Sound |

| User story | US-20 |

| Description | Suggests a calming sound matched to the predicted cry reason and plays it on one tap. |

| Primary actor(s) | Registered User (abstract actor; Parent and Caregiver inherit from it) |

| Secondary actor(s) | None |

| Precondition | User is logged in (UC-02) |

| Association | Registered User -- UC-20 (Parent and Caregiver inherit this association) |

| Include (always uses) | UC-19 Play Soothing Sound; Map Cry Reason to Sound |

| Included by | None |

| Extend (this use case is the extension) | UC-20 extends UC-08 Predict Cry Reason \[condition: a reason has been predicted] |

| Extended by (optional behaviour added) | None |

| Generalization | Actor generalization: Parent and Caregiver are specializations of Registered User |



\*\*Figure 20:\*\* Use case diagram for UC-20 Suggest Soothing Sound.



\---



\## UC-21: Set Reminders



| Item | Definition |

|---|---|

| Use case ID / name | UC-21 - Set Reminders |

| User story | US-21 |

| Description | Creates feeding and sleep reminders and sends push notifications at the scheduled time. |

| Primary actor(s) | Parent |

| Secondary actor(s) | FCM (Firebase) |

| Precondition | User is logged in (UC-02) |

| Association | Parent -- UC-21; FCM (Firebase) -- UC-21 |

| Include (always uses) | Schedule Reminder; Send Push Notification |

| Included by | None |

| Extend (this use case is the extension) | None |

| Extended by (optional behaviour added) | None |

| Generalization | None |



\*\*Figure 21:\*\* Use case diagram for UC-21 Set Reminders.



\---



\## UC-22: Receive Abnormal Pattern Alert



| Item | Definition |

|---|---|

| Use case ID / name | UC-22 - Receive Abnormal Pattern Alert |

| User story | US-22 |

| Description | Compares crying against the baby's baseline and notifies the parent when the pattern is unusual. |

| Primary actor(s) | Parent |

| Secondary actor(s) | FCM (Firebase) |

| Precondition | User is logged in (UC-02) |

| Association | Parent -- UC-22; FCM (Firebase) -- UC-22 |

| Include (always uses) | Compare With Baseline Pattern; Send Push Notification |

| Included by | None |

| Extend (this use case is the extension) | None |

| Extended by (optional behaviour added) | None |

| Generalization | None |



\*\*Figure 22:\*\* Use case diagram for UC-22 Receive Abnormal Pattern Alert.



\---



\## UC-23: Receive Vaccination Reminder



| Item | Definition |

|---|---|

| Use case ID / name | UC-23 - Receive Vaccination Reminder |

| User story | US-23 |

| Description | Notifies the parent of upcoming vaccination dates calculated from the baby's date of birth. |

| Primary actor(s) | Parent |

| Secondary actor(s) | FCM (Firebase) |

| Precondition | User is logged in (UC-02) |

| Association | Parent -- UC-23; FCM (Firebase) -- UC-23 |

| Include (always uses) | Calculate Vaccination Schedule from DOB; Send Push Notification |

| Included by | None |

| Extend (this use case is the extension) | None |

| Extended by (optional behaviour added) | None |

| Generalization | None |



\*\*Figure 23:\*\* Use case diagram for UC-23 Receive Vaccination Reminder.



\---



\## UC-24: View Analytics Dashboard



| Item | Definition |

|---|---|

| Use case ID / name | UC-24 - View Analytics Dashboard |

| User story | US-24 |

| Description | Shows charts and simple insights on cries, feeding and sleep over time. |

| Primary actor(s) | Parent |

| Secondary actor(s) | None |

| Precondition | User is logged in (UC-02) |

| Association | Parent -- UC-24 |

| Include (always uses) | Aggregate Cry, Feeding and Sleep Data |

| Included by | None |

| Extend (this use case is the extension) | None |

| Extended by (optional behaviour added) | None |

| Generalization | None |



\*\*Figure 24:\*\* Use case diagram for UC-24 View Analytics Dashboard.



\---



\## End of Use Case Definitions



\*\*Total Use Cases:\*\* 8 (UC-17 to UC-24)



\*\*Diagram Files:\*\*

\- UC-17.drawio.png

\- UC-18.drawio.png

\- UC-19.drawio.png

\- UC-20.drawio.png

\- UC-21.drawio.png

\- UC-22.drawio.png

\- UC-23.drawio.png

\- UC-24.drawio.png

