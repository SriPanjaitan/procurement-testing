# Procurement Web Application – Release Testing & Deployment Validation

## Overview

This project documents my professional experience in supporting **pre-deployment testing, release validation, and production deployment** for an internal **web-based Procurement Application** used in purchasing and approval workflows.

The purpose of this portfolio is to demonstrate my hands-on experience in:

* Manual testing
* Release validation
* SQL backend verification
* Deployment readiness checks
* Post-deployment smoke testing
* Cross-functional collaboration with developers

> **Note:** This repository contains documentation artifacts only and does not include any confidential source code or company-sensitive data.

---

## My Role

**Database Administrator / Release Support**

During this project, I was responsible for:

* Supporting application deployment to production
* Performing manual functional validation before release
* Validating database readiness and transaction consistency
* Running SQL checks for backend data verification
* Monitoring logs and system stability after deployment
* Collaborating with developers to troubleshoot release issues

---

## Scope of Testing

The testing scope focused on critical procurement business workflows, including:

* User login and access validation
* Purchase request creation
* Approval workflow validation
* Vendor and item data checks
* Status transition verification
* Data consistency between UI and database
* Smoke testing after deployment

---

## Testing Activities

### 1) Pre-Deployment Manual Testing

* Executed test scenarios for core procurement flows
* Verified mandatory fields, form validations, and approval routing
* Performed positive and negative testing scenarios
* Reproduced reported defects before release

### 2) Backend Data Validation

* Used SQL queries in **Progress OpenEdge** to validate transaction data
* Checked data insertion, update accuracy, and record consistency in **Progress OpenEdge**
* Verified approval status synchronization
* Investigated anomalies through database logs

### 3) Deployment Validation

* Verified database readiness before release
* Checked configuration and environment setup
* Supported deployment checklist execution
* Confirmed **Progress OpenEdge schema and data dependencies** before deployment

### 4) Post-Deployment Smoke Test

* Validated critical business functions after release
* Checked login, procurement submission, and approval flow
* Monitored logs for errors and failed transactions
* Confirmed release stability with development team

---

## Tools & Technologies

* **Progress OpenEdge**
* **SQL**
* **Manual Testing**
* **Log Analysis**
* **Deployment Validation**
* **Release Checklist**
* **Defect Reproduction**
* **SQL**
* **Manual Testing**
* **Log Analysis**
* **Deployment Validation**
* **Release Checklist**
* **Defect Reproduction**

---

## Sample Deliverables

### 1) Test Case Sample

| Test ID | Scenario                     | Steps                                    | Expected Result                                         |
| ------- | ---------------------------- | ---------------------------------------- | ------------------------------------------------------- |
| TC-001  | Login with valid credentials | Enter username and password, click login | User successfully enters procurement dashboard          |
| TC-002  | Create purchase request      | Fill mandatory fields and submit         | Request saved and status becomes `Pending Approval`     |
| TC-003  | Approval workflow            | Approver clicks approve                  | Status updates to `Approved` and data syncs in OpenEdge |

### 2) Defect Report Sample

| Defect ID | Module       | Severity | Description                                                      | Status |
| --------- | ------------ | -------- | ---------------------------------------------------------------- | ------ |
| BUG-001   | Approval     | High     | Approval status not updated in OpenEdge after UI success message | Fixed  |
| BUG-002   | Request Form | Medium   | Mandatory field validation missing on vendor code                | Retest |

### 3) SQL Validation Sample (Progress OpenEdge)

```sql
FOR EACH purchase_request WHERE request_id = 1001 NO-LOCK:
    DISPLAY request_id status total_amount.
END.
```

Used to validate whether the procurement request status and transaction values were correctly stored after submission.

### 4) Deployment Checklist Sample

* Verify OpenEdge database connectivity
* Confirm required schema/table availability
* Validate environment configuration
* Verify approval workflow dependencies
* Confirm backup completed before deployment
* Execute smoke test after release

### 5) Smoke Test Checklist

* User login
* Create purchase request
* Submit approval
* Verify approved status in UI
* Validate transaction record in OpenEdge
* Check logs for runtime errors

This portfolio can be expanded with the following supporting files:

* `Test_Case_Procurement.xlsx`
* `Defect_Report_Sample.xlsx`
* `Deployment_Checklist.md`
* `Smoke_Test_Checklist.md`
* `SQL_Validation_Sample.sql`

---

## Key Outcomes

* Improved release confidence through structured validation before deployment
* Reduced production issues by verifying critical workflows and backend data
* Strengthened collaboration between DBA and development teams during release cycles
* Ensured stable production deployment for procurement workflows

---

## Skills Demonstrated

* Software Testing
* Functional Testing
* Regression Mindset
* SQL Validation
* Release Management Support
* Deployment Readiness
* Backend Troubleshooting
* Cross-team Collaboration

---

## Contact

**Sri Hartati**
QA / Software Testing / Release Validation Portfolio
LinkedIn: *add-your-linkedin-link*
