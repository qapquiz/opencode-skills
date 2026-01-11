---
name: revenue
description: Reference legacy Revenue project patterns for implementing features in new projects like ap-refund
license: MIT
compatibility: opencode
metadata:
  audience: developers
  context: refactoring
---

## What I do

I help you understand and apply patterns from the legacy Revenue project located at `/home/nullphase/Downloads/Revenue` when implementing similar functionality in new projects.

I can help with:

- Understanding the Revenue system architecture and modules
- Locating relevant EJBs, DAOs, entities, and servlets by functionality
- Analyzing business logic patterns for accounts payable/refund modules (cis.ap)
- Finding examples of JPA entity design, transaction management, and error handling
- Understanding the database schema and relationships
- Adapting legacy patterns to modern project structures

## When to use me

Use this skill when you are:
- Implementing refund-related features in new projects (e.g., ap-refund)
- Need to understand how the legacy system handles specific business logic
- Looking for implementation patterns in the Revenue codebase
- Analyzing the Accounts Payable (cis.ap) module for reference
- Need to understand the data model for refunds, offsets, credit notes, or vendor payments

## What I know about Revenue

**Technology Stack:**
- Java EE (EJB 3.x, JPA 2.x)
- Oracle WebLogic Server
- EclipseLink JPA with Oracle Database
- Servlets, JSPs for web layer
- Jasper Reports

**Key Modules:**
- cis.ar - Accounts Receivable (billing, adjustments, bad debt)
- cis.ap - Accounts Payable (refunds, offsets, credit notes, vendor payments)
- cis.cr - Customer Registration
- cis.rc - Revenue Collection (payments, receipts, daily closing)
- cis.hh - Handheld (meter reading, route management)
- cis.sec - Security (authentication, authorization)
- cis.ref - Reference (master data: banks, rates, reasons, zones)

**Architecture:**
- Model: EJBs, JPA entities, DAOs (in `Model/src/`)
- View: Servlets, JSPs (in `View/src/`)
- Report: Jasper Reports (in `Report/`)

**Database Schemas:**
- cisweb3 - Main business database (AR, AP, CR, RC, HH, MT, RQ, AG, IN)
- cisctl3 - Control/security database (users, roles, permissions)
- cismis - Management Information System

## How to reference Revenue

When analyzing the Revenue project, I will:

1. Search for relevant modules (e.g., `Model/src/cis/ap/` for Accounts Payable)
2. Examine EJB service beans, DAOs, and entity classes
3. Analyze business logic patterns and transaction management
4. Review database relationships and JPA mappings
5. Provide guidance on adapting patterns to your new project

## Example questions I can help with

- "How does Revenue handle refund processing?"
- "Show me the entity structure for AP refunds"
- "What's the transaction pattern for credit note creation?"
- "How does the AP module integrate with payment processing?"
- "Find examples of vendor payment workflows"
