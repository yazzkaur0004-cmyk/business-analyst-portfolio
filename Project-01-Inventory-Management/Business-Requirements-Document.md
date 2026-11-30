# Business Requirements Document (BRD)

## Inventory Management Process Improvement

**Business:** ABC Retail Pty Ltd (Fictional Case Study)

**Prepared by:** Junior Business Analyst

**Document Status:** Draft – Pending stakeholder review

## 1. Executive Summary

ABC Retail is experiencing discrepancies between physical inventory quantities and inventory records maintained in its system.

This project aims to investigate existing inventory management processes and identify opportunities to improve inventory accuracy, exception handling and operational efficiency.

## 2. Business Objectives

- Improve inventory record accuracy.
- Reduce manual inventory recording errors.
- Improve the stock receiving process.
- Establish consistent inventory adjustment procedures.
- Strengthen inventory controls and accountability.
- Improve visibility of stock discrepancies.

## 3. Problem Statement

Preliminary analysis of 30 fictional inventory records identified 23 records with discrepancies, representing 76.7% of the sample.

Initial stakeholder discussions identified potential issues involving manual data entry, delayed stock updates, damaged stock reporting and inconsistent adjustment approvals.

Further investigation is required to validate the underlying causes.

## 4. Project Scope

### In Scope

- Inventory data analysis.
- Review of stock receiving processes.
- Investigation of inventory discrepancies.
- Inventory adjustment procedures.
- Approval workflow requirements.
- Exception management.
- Process improvement recommendations.

### Out of Scope

- Full replacement of the existing inventory system.
- Actual implementation of new warehouse technology.
- Changes to supplier contracts.
- Financial system integration.

## 5. Stakeholders

| Stakeholder | Responsibility |
|---|---|
| Operations Manager | Business owner and approval authority |
| Team Leader | Operational supervision and adjustment review |
| Warehouse Employees | Stock receiving and inventory recording |
| IT Team | System capabilities and technical support |
| Business Analyst | Requirements gathering and documentation |

## 6. Business Requirements

**BR-001:** The business requires accurate recording of physically received stock.

**BR-002:** The business requires inventory discrepancies to be identified and investigated.

**BR-003:** The business requires an authorised inventory adjustment approval process.

**BR-004:** The business requires an audit trail of inventory adjustments.

**BR-005:** The business requires consistent procedures for recording damaged stock.

**BR-006:** The business requires improved visibility of inventory discrepancies.

## 7. Proposed Functional Requirements

**FR-001:** The system should allow authorised employees to record received stock quantities.

**FR-002:** The system should compare expected and actual delivery quantities.

**FR-003:** The system should flag discrepancies between expected and received quantities.

**FR-004:** The system should allow employees to submit inventory adjustment requests.

**FR-005:** The system should route adjustment requests to authorised approvers based on agreed approval rules.

**FR-006:** The system should record approval and rejection decisions.

**FR-007:** The system should maintain an audit history of inventory changes.

## 8. Proposed Non-Functional Requirements

- Access to inventory adjustment functions must be restricted to authorised users.
- Inventory records must be protected against unauthorised modification.
- Transaction records must be traceable.
- The system should provide reliable access to inventory information.

## 9. Success Measures

| KPI | Measurement |
|---|---|
| Inventory accuracy | Percentage of records matching physical stock |
| Discrepancy rate | Percentage of records with quantity differences |
| Receiving update time | Time taken to record received stock |
| Exception resolution time | Time taken to resolve discrepancies |
| Adjustment audit compliance | Percentage of adjustments with complete audit records |

Baseline values and target improvements must be agreed with stakeholders.

## 10. Assumptions and Dependencies

- The existing inventory system may support barcode scanning, subject to technical assessment.
- The Operations Manager will confirm approval responsibilities.
- Warehouse employees will participate in process discussions.
- Sample data is representative only for this training exercise.

## 11. Risks

- Existing systems may not support proposed functionality.
- Employees may require additional training.
- Incomplete transaction history may limit root cause investigation.
- Approval processes may create operational delays if poorly designed.

## 12. Conclusion

The proposed project will investigate inventory management challenges and define requirements for improving inventory accuracy, exception handling and operational controls.

The requirements will be reviewed and validated with relevant stakeholders before implementation decisions are made.
