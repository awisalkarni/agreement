# 🧾 Tenancy Agreement Generator - Product Requirements Document (PRD)

**Tech Stack:** TALL (TailwindCSS, Alpine.js, Laravel, Livewire)  
**Owner:** Awis Ghazali  
**Version:** 1.1  
**Date:** October 2025  

---

## 1. Overview

### 1.1 Purpose
The **Tenancy Agreement Generator** is a web-based application designed to simplify and automate the creation of legally valid tenancy or property-related agreements.  
Users can input relevant details (landlord, tenant, property, and sales/purchase data) and generate **editable, legally structured agreements** using pre-approved document templates.  

The system will support:
- Real-time document preview and editing.
- PDF generation (with paywall).
- Optional **stamping submission** to **LHDN (Inland Revenue Board of Malaysia)** (also behind paywall).
- Future **AI enhancements** (Amazon Bedrock + vector database) for intelligent clause generation and contextual validation.

---

## 2. Problem Statement
Creating tenancy or sales agreements manually is time-consuming, inconsistent, and error-prone.  
Users often rely on outdated templates or manual editing, which risks non-compliance with local legal standards.  

This project aims to:
- Automate document creation.
- Ensure consistent formatting and legal accuracy.
- Enable convenient editing, PDF export, and official submission.

---

## 3. Goals & Objectives

| Goal | Description | KPI |
|------|--------------|-----|
| Automate agreement generation | Convert structured input into a legal document | Document created in < 2 minutes |
| Real-time document editing | Allow online text editing before finalizing | 100% editable agreement body |
| Paywall for downloads | Monetize PDF and stamping services | 20% conversion rate from free → paid |
| PDF export | Generate downloadable PDF format | >95% PDF success rate |
| LHDN stamping integration | Submit document for stamping directly | Successful submission rate > 90% |
| Future AI support | Enable AI-assisted template understanding | Ready for vector DB & Bedrock integration |

---

## 4. Target Users

| User Type | Description | Key Actions |
|------------|--------------|--------------|
| **Property Owner** | Individual managing own rental | Input info, edit, pay for PDF/stamping |
| **Real Estate Agent** | Handles multiple tenants/properties | Manage and pay for multiple agreements |
| **Tenant** | Views or signs document | View-only or signing access |
| **Admin** | Oversees templates, payments, and submissions | Manage templates, users, transactions |

---

## 5. Core Features (MVP - Phase 1)

### 5.1 User Authentication & Roles
- Registration & login (email-based).
- Roles: `Owner`, `Agent`, `Admin`.
- Role-based access control for documents, templates, and billing.

### 5.2 Form Input System
- Step-by-step input form using Livewire components.
- Data fields:
  - Landlord info (name, address, contact)
  - Tenant info (name, IC/passport, contact)
  - Property details (address, type, furnishings)
  - Rental terms (amount, duration, deposit)
  - Optional clauses (utilities, maintenance, renewal)
- Validation & auto-save draft.

### 5.3 Template Engine
- Templates stored as HTML or Markdown.
- Placeholder syntax: `{tenant_name}`, `{rental_amount}`, etc.
- Laravel service merges input data into template.
- Supports multi-template management (Tenancy, SPA, etc.).

### 5.4 Document Editor
- Inline WYSIWYG/Markdown editor (Livewire + Alpine.js).
- Live preview of final document.
- Version control for edits (optional).
- Auto-save and restore previous version.

### 5.5 PDF Generation (With Paywall)
- Users must **complete payment** before downloading the final PDF.
- Options:
  1. **Download Only** (cheaper option).
  2. **Download + Stamping** (higher-priced bundle).
- Laravel handles generation (DomPDF / Snappy).
- Branded header/footer (optional watermark until payment).
- Unlocks full-resolution PDF after payment confirmation.

### 5.6 Stamping Service Integration (With Paywall)
- API integration with **LHDN e-Stamping system**.
- Available only after successful payment for **Download + Stamping**.
- Workflow:
  1. User submits payment.
  2. System packages PDF + metadata for LHDN.
  3. Submission tracked via reference number.
  4. User downloads stamped document upon approval.
- Admin dashboard to manage payment and submission logs.

---

## 6. Paywall & Payment System

### 6.1 Payment Options
- Integrated with **FPX / Stripe / DuitNow** for seamless checkout.
- Secure Laravel Cashier implementation.
- Payment receipts stored in database.

### 6.2 Pricing Model
| Option | Description | Price (example) |
|---------|--------------|-----------------|
| **Download Only** | User pays to unlock editable and downloadable PDF | RM 9.90 |
| **Download + Stamping** | Includes PDF download + automatic LHDN stamping submission | RM 29.90 |

### 6.3 Workflow
1. User completes all form fields.
2. Clicks “Generate Agreement”.
3. System shows **preview** with watermark and locked download button.
4. User selects:
   - **Download Only** or  
   - **Download + Stamping**
5. Redirects to checkout.
6. After successful payment:
   - Watermark removed.
   - PDF generation enabled.
   - (If stamping selected) Submission triggered to LHDN.

### 6.4 Admin Features
- View all transactions and statuses.
- Manage pricing tiers and promo codes.
- View stamping submission logs.

---

## 7. Future Enhancements (Phase 2+)

### 7.1 AI & Vector Database Integration
- Store document templates and agreements in **vector DB** for semantic retrieval.
- Use **Amazon Bedrock** for:
  - Clause suggestions (AI-assisted editing).
  - Context-aware agreement validation.
  - Automatic detection of missing terms or inconsistencies.

### 7.2 Digital Signature
- Integrate e-signature (e.g., SignNow / Docusign / MyDigital ID).
- Maintain signing audit trail.

### 7.3 Multi-Language Support
- English & Bahasa Malaysia versions of agreements.
- Optional clause translation and legal compliance checks.

### 7.4 Subscription Model (Optional)
- Users can subscribe monthly/yearly to unlock unlimited downloads.
- Includes free stamping quota and AI assistance.

---

## 8. System Architecture (High-Level)

**Frontend:**  
- TailwindCSS + Alpine.js for UI interactivity.  
- Livewire components for dynamic form and document updates.

**Backend:**  
- Laravel application with REST & Livewire endpoints.  
- Handles PDF generation, payment verification, and LHDN API integration.

**Database:**  
- MySQL / PostgreSQL for structured data.  
- Future vector store (e.g., Pinecone / Weaviate / FAISS) for semantic document embeddings.

**Cloud & AI Services (Future):**  
- Amazon Bedrock for AI tasks.  
- S3 for document and PDF storage.  
- CloudWatch / Laravel Telescope for monitoring.

---

## 9. User Flows

### 9.1 Agreement Creation & Paywall Flow
1. User logs in.
2. Selects agreement type (Tenancy / SPA).
3. Fills out the form with required info.
4. System generates draft agreement from template.
5. User edits content online (optional).
6. Clicks “Generate PDF”.
7. System prompts user to choose:
   - **Download Only** or **Download + Stamping**.
8. User completes payment.
9. Watermark removed; file becomes available.
10. (If stamping selected) Submission to LHDN begins.

### 9.2 Admin Template & Payment Management Flow
1. Admin logs in.
2. Uploads or updates a legal template.
3. Defines variable placeholders.
4. Manages user transactions, templates, and stamping logs.

---

## 10. Success Metrics

| Metric | Target |
|---------|---------|
| Agreement generated without errors | 95%+ |
| PDF generation success | 95%+ |
| Payment conversion rate | ≥20% |
| Average generation + payment time | < 5 minutes |
| LHDN stamping success | 90%+ |
| User satisfaction (survey) | 4.5/5 |

---

## 11. Milestones & Roadmap

| Phase | Deliverable | Estimated Duration |
|--------|--------------|--------------------|
| Phase 1 | MVP (Agreement generator + PDF + Paywall) | 4–6 weeks |
| Phase 2 | LHDN stamping integration + Admin dashboard | +4 weeks |
| Phase 3 | AI vector DB + Bedrock integration | +8 weeks |
| Phase 4 | E-signature & subscription plans | +6 weeks |

---

## 12. Risks & Dependencies

| Risk | Mitigation |
|------|-------------|
| Legal template non-compliance | Validate with legal expert before publishing |
| Payment gateway issues | Integrate multiple providers (FPX, Stripe) |
| LHDN API access | Confirm e-Stamping documentation & sandbox |
| PDF formatting inconsistencies | Use tested HTML-to-PDF engine |
| AI integration delays | Keep AI components modular |

---

## 13. References
- LHDN e-Stamping API: [https://mytax.hasil.gov.my](https://mytax.hasil.gov.my)
- Amazon Bedrock Documentation
- Laravel Livewire Documentation
- TailwindCSS & Alpine.js Best Practices

---

**End of Document**