# Inventory Exception Handling Requirements

**Project:** ABC Retail – Inventory Management Process Improvement  
**Document status:** Proposed – Pending stakeholder validation

## 1. Business Problem

During delivery receiving, discrepancies may occur between the expected quantity recorded on a purchase order and the actual quantity physically received.

For example, a delivery document may indicate 20 laptops, while the warehouse employee physically counts only 18.

Automatically recording the expected quantity without validating the physical count could result in inaccurate inventory records.

## 2. Business Requirement

**BR-007: Inventory Exception Management**

The business requires an exception-handling process that identifies discrepancies between expected and physically received stock, prevents unverified quantities from being recorded as received, and ensures discrepancies are reviewed by authorised personnel.

## 3. Functional Requirements

**FR-008: Discrepancy Detection**

The system must compare the expected delivery quantity against the actual received quantity.

**FR-009: Exception Flagging**

The system must flag any quantity mismatch and create an inventory exception record.

**FR-010: Transaction Control**

The system must prevent the discrepant quantity from being posted as successfully received until the required review and resolution process is completed.

**FR-011: Manager Notification**

The system must notify the designated Team Leader or authorised Manager when an inventory discrepancy is identified.

**FR-012: Exception Recording**

The system must record the product, expected quantity, actual quantity, delivery reference, warehouse, employee, date, time and discrepancy reason.

**FR-013: Approval History**

The system must record the reviewer, approval decision, date, time and any authorised inventory adjustment.

**FR-014: Audit Trail**

The system must maintain a traceable history of inventory exceptions and subsequent changes.

## 4. Business Rules

**BRULE-001:** Inventory quantities must reflect physically verified stock.

**BRULE-002:** Employees must not approve their own restricted inventory adjustments.

**BRULE-003:** Only authorised personnel may approve adjustments.

**BRULE-004:** Approval thresholds must be defined and confirmed by the Operations Manager.

**BRULE-005:** All inventory adjustments must have a recorded reason and approval history.

## 5. Expected Business Outcome

- Improved inventory accuracy.
- Reduced unauthorised inventory adjustments.
- Better accountability.
- Improved discrepancy investigation.
- Greater visibility of inventory exceptions.
