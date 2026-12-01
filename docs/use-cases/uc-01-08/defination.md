# Use case definitions: UC-01 to UC-08

## UC-01: Register Account
- **User story:** US-01
- **Description:** Allows a new parent to create an account using an email address and password.
- **Precondition:** None (new user)
- **Primary actor(s):** New Parent
- **Secondary actor(s):** None
- **include:** UC-01 Register Account -> Validate Email and Password Rules
- **include:** UC-01 Register Account -> Hash Password (bcrypt) and Save Account

## UC-02: Log In / Log Out
- **User story:** US-02
- **Description:** Authenticates the user with email and password, issues a session token, and allows secure logout.
- **Precondition:** User has a registered account (UC-01)
- **Primary actor(s):** Registered User (Parent and Caregiver inherit it)
- **Secondary actor(s):** None
- **include:** UC-02 Log In / Log Out -> Validate Credentials
- **include:** UC-02 Log In / Log Out -> Issue and Verify JWT Session
- **extend:** UC-03 Recover Password -> UC-02 Log In / Log Out (condition: user selects "Forgot password"; extension point: Forgot password)
- **actor generalization:** Parent and Caregiver specialize Registered User

## UC-03: Recover Password
- **User story:** US-03
- **Description:** Sends a time-limited reset link to the registered email so the user can set a new password.
- **Precondition:** User has a registered account (UC-01)
- **Primary actor(s):** Parent
- **Secondary actor(s):** Email Service
- **extend:** UC-03 Recover Password -> UC-02 Log In / Log Out (condition: user selects "Forgot password"; extension point: Forgot password)
- **include:** UC-03 Recover Password -> Send Reset Email
- **include:** UC-03 Recover Password -> Verify Time-limited Reset Token

## UC-04: Manage Baby Profile
- **User story:** US-04
- **Description:** Creates, views, edits and deletes baby profiles (age 0-5 years) with name, date of birth, gender and birth weight.
- **Precondition:** User is logged in (UC-02)
- **Primary actor(s):** Parent (Caregiver can view a shared profile)
- **Secondary actor(s):** None
- **include:** UC-04 Manage Baby Profile -> Validate Baby Details (age 0-5 years)
- **extend:** UC-05 Share Baby Profile -> UC-04 Manage Baby Profile (condition: parent chooses to invite a caregiver; extension point: Invite caregiver)

## UC-05: Share Baby Profile
- **User story:** US-05
- **Description:** Invites a babysitter or grandparent and grants shared access to a baby profile.
- **Precondition:** User is logged in (UC-02); a baby profile exists (UC-04)
- **Primary actor(s):** Parent
- **Secondary actor(s):** Email Service
- **extend:** UC-05 Share Baby Profile -> UC-04 Manage Baby Profile (condition: parent chooses to invite a caregiver; extension point: Invite caregiver)
- **include:** UC-05 Share Baby Profile -> Send Caregiver Invitation
- **include:** UC-05 Share Baby Profile -> Grant Shared Access

## UC-06: Record Cry Audio
- **User story:** US-06
- **Description:** Records a 3-5 second cry clip after microphone permission and checks that the recording is usable.
- **Precondition:** User is logged in (UC-02)
- **Primary actor(s):** Registered User (Parent and Caregiver inherit it)
- **Secondary actor(s):** None
- **include:** UC-06 Record Cry Audio -> Request Microphone Permission
- **include:** UC-06 Record Cry Audio -> Check Recording Quality
- **include:** UC-08 Predict Cry Reason -> UC-06 Record Cry Audio
- **actor generalization:** Parent and Caregiver specialize Registered User

## UC-07: Train & Evaluate Cry Model
- **User story:** US-07
- **Description:** Prepares the dataset, extracts MFCC features, trains and evaluates the classifier (target >= 85% accuracy) and publishes it to the AI service.
- **Precondition:** A labelled cry dataset is available
- **Primary actor(s):** None (runs as a system process)
- **Secondary actor(s):** AI Service
- **include:** UC-07 Train & Evaluate Cry Model -> Prepare Dataset
- **include:** UC-07 Train & Evaluate Cry Model -> Extract MFCC Features (Librosa)
- **include:** UC-07 Train & Evaluate Cry Model -> Evaluate Model (target >= 85%)

## UC-08: Predict Cry Reason
- **User story:** US-08
- **Description:** Pre-processes the audio, extracts MFCC features, classifies the cry and returns the reason with a confidence score.
- **Precondition:** User is logged in (UC-02); a trained model is published (UC-07)
- **Primary actor(s):** Registered User (Parent and Caregiver inherit it)
- **Secondary actor(s):** AI Service
- **include:** UC-08 Predict Cry Reason -> UC-06 Record Cry Audio
- **include:** UC-08 Predict Cry Reason -> Extract MFCC Features (Librosa)
- **include:** UC-08 Predict Cry Reason -> UC-10 View Guidance
- **include:** UC-08 Predict Cry Reason -> Save Result to Cry History
- **extend:** UC-09 Handle Low-confidence Result -> UC-08 (condition: confidence < 70%; extension point: Confidence check)
- **extend:** UC-11 Give Prediction Feedback -> UC-08 (condition: parent rates the result; extension point: Rate result)
- **extend:** UC-20 -> UC-08 (condition: a reason has been predicted)
- **extend:** UC-32 -> UC-08 (condition: parent attaches media)
- **actor generalization:** Parent and Caregiver specialize Registered User
