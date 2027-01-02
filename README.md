# Entra-ID-Zero-Trust-Conditional-Access-Lab- Microsoft Entra ID Zero Trust Conditional Access & MFA Lab


Overview

This lab demonstrates the design, safe rollout, validation, and enforcement of Zero Trust identity controls in a Microsoft Entra ID (formerly Azure AD) tenant. The objective was to enforce Multi-Factor Authentication (MFA) and eliminate legacy authentication attack vectors while maintaining emergency administrative access via a Break-Glass account.

Architecture & Security Controls Implemented

• Emergency Access Governance (BreakGlassAdmin): Provisioned an isolated Global Administrator account excluded from all Conditional Access policies to prevent tenant-wide lockouts during misconfigurations or MFA outages, while keeping daily administrative accounts protected.
• Security Baseline Migration: Disabled Entra Security Defaults to transition from rigid baseline rules to granular, policy-driven Conditional Access controls backed by Microsoft Entra ID P2 licensing.
• MFA Enforcement (CA01 - Require MFA - Lab Test Users): Created a Conditional Access policy targeting test user identities across all cloud applications to require MFA upon authentication.
• Legacy Protocol Mitigation (CA02 - Block Legacy Authentication): Implemented a tenant-wide Conditional Access policy blocking legacy authentication clients (Exchange ActiveSync and older POP/IMAP/SMTP protocols) that cannot enforce MFA.

Validation & Testing Methodology

1. Safe Rollout (Report-Only Mode): Deployed policies initially in Report-only mode to evaluate impact without disrupting active sessions.
2. Policy Simulation (What If Tool): Verified that TestUser1 triggered both MFA enforcement and legacy client blocking, while BreakGlassAdmin remained properly excluded.
3. End-to-End Live Verification: Tested TestUser1 in an isolated browser session, completed Microsoft Authenticator MFA registration, and confirmed Success policy evaluation inside Entra Sign-in Logs.

Key Takeaways

• Enforcing MFA without blocking legacy authentication leaves an authentication bypass open via older mail protocols.
• Always validate Conditional Access changes using Report-only mode and the What If evaluation tool prior to enforcement.
## Lab Screenshots
### 🛡️ Emergency Access & Operational Considerations
* **Break-Glass Exclusion Rationale:** Excluding emergency administrative accounts from Conditional Access prevents complete tenant lockouts during MFA provider outages or misconfigured policy rollouts. Per **Microsoft security best practices**, production tenants should maintain **at least two cloud-only emergency access accounts** (`*.onmicrosoft.com`) protected by strong, separate credentials and monitored via automated sign-in alerts.
* **Licensing & Governance Guardrails:** Enforcing Conditional Access requires **Microsoft Entra ID P1 or P2** licensing, and policy exclusion groups must be tightly audited so standard users are never inadvertently added to an exclusion list.

### 1. Conditional Access Policy Simulation (What If Tool)
![What If Evaluation](What%20if%20tool%20attempt%201%20.png)

### 2. Live MFA Enforcement Prompt
![MFA Enforcement Prompt](MFA%20Confirmation%20attempt%202%20.png)

### 3. Sign-In Log Policy Audit
![Sign-in Log Verification](Sign%20In%20log%20Results%20.png)



### 4. Policy Enforcement & Confirmation
![Policy Confirmation](Confirmation1.png)
![Enabled MFA](Enabled%20MFA%202%20.png)
