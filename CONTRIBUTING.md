# Contributing to AI-OS

Welcome, and thank you for your interest in contributing to AI-OS! 

This repository operates differently than standard projects. It is an **AI-driven Operating System** for software engineering. To maintain our high standards, we enforce strict review processes and gated pull requests.

## The Open Source Workflow

If you want to contribute, please use the built-in AI-OS workflow. 

1. **Scout & Analyze:** Understand the repository architecture and issue before writing any code.
2. **Plan & Gate:** Propose root causes and implementation options. Await approval from your architectural gate.
3. **Implement:** Write the code and tests.
4. **Pre-PR Council Review:** Before submitting your PR, ensure the following agents have signed off:
   - **Engineer**
   - **Reviewer**
   - **QA Agent** (Must generate test matrix)
   - **Red Team** (Must attempt to break the fix with 20 failure scenarios)
   - **Architect**
5. **Release Gate:** Ensure all 9 criteria from our release gates pass.
6. **Confidence Scoring:** Your PR will be rejected if the overall confidence assessment drops below 80%.

## Submitting a Pull Request

When submitting a PR, your description must include:
- The Problem
- The Root Cause
- The Solution
- Testing Performed
- Breaking Changes (if any)

We look forward to reviewing your high-quality, production-ready contributions!
