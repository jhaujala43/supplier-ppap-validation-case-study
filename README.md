# Supplier PPAP Validation: AI-Assisted Review with Human Approval

> Case study. Source code is client-internal and not public.

## Problem
A supplier PPAP submission spans many documents (PSW, drawing, control plan, dimensional report, Cpk study). Checking completeness, consistency and technical evidence across them by hand is slow and uneven, and quality experts must keep ownership of the final decision.

## Solution
AI-powered document ingestion and validation with a review interface:
1. **Upload** the PPAP document set
2. **Extract and review fields** (part, supplier, PSW and drawing revision)
3. **Validation checks (L1 and L2)** covering completeness, consistency, technical evidence and compliance. Examples: PSW part revision matches drawing revision; every drawing characteristic has a control plan row
4. **System recommendation** (approve, repair or reject)
5. **Expert disposition** for each failed or advisory item: confirmed, dismissed or escalated
6. **Final decision** (approve, return to supplier, reject) with optional override, exported as an **audit JSON**




https://github.com/user-attachments/assets/dc815e6d-6596-4d49-b92d-1a3c3b2abc84



## Design principles
- Humans decide, the agent prepares
- Every recommendation traceable to specific documents and checks
- Every reviewer decision and override recorded

## Tech
Python · Streamlit · LLM-based document extraction · rule and AI validation · JSON audit export

<!-- Add: redacted UI screenshots with synthetic data, once approved for sharing -->
