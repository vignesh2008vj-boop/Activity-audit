# EXPERIMENT 5
## AUDITING CLOUD ACTIVITY USING AWS CLOUDTRAIL
## Reg no : 212225230299
## Name : Vignesh vj

### Objective
To audit and monitor cloud activity in AWS using **AWS CloudTrail** by viewing and analyzing recorded AWS events and identifying important audit information such as user identity, event name, event time, AWS service, region, and operation status.

---

### 1. Requirements
* AWS Account
* Web Browser
* Internet Connection
* Amazon S3 access
* AWS CloudTrail

---

## PART A — ACCESS AWS CLOUDTRAIL

### Step 1: Login to AWS
1. Open the AWS Management Console.
2. Sign in using your AWS account.
3. In the AWS search bar, type **CloudTrail**.
4. Select **AWS CloudTrail**.

> **Screenshot 1:** <img width="1799" height="874" alt="image" src="https://github.com/user-attachments/assets/12d38da5-a388-4ab4-99f7-c5e4637956fa" />


### Step 2: Open Event History
1. In the CloudTrail navigation menu, select **Event history**.
2. CloudTrail displays recent AWS activity.
3. Review the available events.

The Event History page may display information such as:
* Event time
* Username
* Event name
* Event source
* Resource type
* Resource name

> **Screenshot 2:** <img width="1855" height="848" alt="image" src="https://github.com/user-attachments/assets/4d74b7ea-462c-438d-bef4-74d7734c50e7" />

---

## PART B — ANALYZE A CLOUDTRAIL EVENT

### Step 3: Select an Event
1. From the Event History list, select an S3-related event.
2. Click the event to open its details.
3. Examine the event information and the event record/JSON.

For this experiment, a CreateBucket event can be used.

### Step 4: Analyze the CreateBucket Event
The `CreateBucket` event indicates that an Amazon S3 bucket creation operation occurred.

Record the following information:

| Parameter | Observation |
| :--- | :--- |
| **Event Time** | November 23, 2026, 13:36:30 (UTC+05:30) |
| **User Name** | resource-explorer-2 |
| **Event Name** | ListBuckets |
| **Event Source** | s3.amazonaws.com |
| **AWS Region** | eu-north-1 |
| **Read-only** | True |
| **Error Code** | None |
| **Activity** | S3 bucket creation |

#### Meaning of Important Fields
| Field | Meaning |
| :--- | :--- |
| **Event Time** | Time at which the activity occurred |
| **User Name** | User/identity associated with the activity |
| **Event Name** | AWS operation that was performed |
| **Event Source** | AWS service that generated the event |
| **AWS Region** | Region where the activity occurred |
| **Read-only** | Indicates whether the event was only a read operation or involved a change |
| **Error Code** | Indicates whether an error occurred |

> **Screenshot 3:** <img width="1867" height="842" alt="image" src="https://github.com/user-attachments/assets/1c1a997e-0085-49ef-a582-0b8045f88577" />



---

## PART C — IDENTIFY ANOTHER CLOUDTRAIL EVENT

### Step 5: Select Another Event
1. Return to **CloudTrail → Event history**.
2. Select another event.
3. Open its details.
4. Record the important fields.

For example, an event such as `AutomatedDefaultVpcCreation` may be present. This event is associated with Amazon EC2.

### Step 6: Analyze the Second Event
Record:

| Parameter | Observation |
| :--- | :--- |
| **Event Time** |November 07, 2026, 15:42:50 (UTC+05:30)|
| **User Name** | resource-explorer-2|
| **Event Name** |ListAccessPoints |
| **Event Source** |s3.amazonaws.com |
| **AWS Region** | eu-north-1|
| **Read-only** |True|
| **Error Code** | None|
| **Activity** | Automated default VPC creation |

> **Screenshot 4:** <img width="1870" height="841" alt="image" src="https://github.com/user-attachments/assets/0ee2715f-cfd5-485c-a120-ffc41aeeddaf" />


---

## PART D — COMPARE THE EVENTS

### Step 7: Prepare the Audit Comparison
Compare the two CloudTrail events:

| Parameter | Event 1 | Event 2 |
| :--- | :--- | :--- |
| **Event Time** | November 23, 2026, 13:36:30 (UTC+05:30) | November 07, 2026, 15:42:50 (UTC+05:30) |
| **User Name** | resource-explorer-2 | resource-explorer-2 |
| **Event Name** | ListBuckets | ListAccessPoints |
| **Event Source** | s3.amazonaws.com | s3.amazonaws.com  |
| **AWS Region** | eu-north-1 | eu-north-1 |
| **Read-only** | True | True |
| **Error Code** | None | None |
| **Activity** | S3 bucket creation | Automated VPC creation |

---

## PART E — SECURITY AUDIT ANALYSIS

### Step 8: Identify Who, What, When and Where
For each event, identify:
* **WHO?** Who or which identity performed/generated the activity?
* **WHAT?** What AWS operation was performed?
* **WHEN?** At what date and time did the activity occur?
* **WHERE?** In which AWS Region did the activity occur?
* **RESULT?** Was the operation successful or did it generate an error?

### Step 9: Prepare the Final Audit Table
Prepare a final audit table using the observed CloudTrail records:

| Event Time | User | Event Name | Service | Region | Read-only | Result | Activity |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| November 23, 2026, 13:36:30 (UTC+05:30) | resource-explorer-2 | ListBuckets | Amazon S3 (`s3.amazonaws.com`) | eu-north-1 | True | Success (Error Code: None) | S3 bucket creation  |
| November 07, 2026, 15:42:50 (UTC+05:30) | resource-explorer-2 | ListAccessPoints | Amazon S3 (`s3.amazonaws.com`) | eu-north-1 | True | Success (Error Code: None) | Automated VPC creation |


---

## PART F — SCREENSHOTS TO SUBMIT
Capture the following screenshots:
* [ ] 1. AWS CloudTrail Dashboard
* [ ] 2. CloudTrail Event History
* [ ] 3. CreateBucket Event Details
* [ ] 4. Second CloudTrail Event Details
* [ ] 5. Final Audit/Observation Table

---

## RESULT
The cloud activities in AWS were successfully audited using AWS CloudTrail Event History. Different AWS events were examined based on event time, user identity, event name, event source, AWS Region, read-only status, and error status. The experiment demonstrated how AWS CloudTrail provides an audit trail for monitoring, accountability, and investigation of cloud activities.
