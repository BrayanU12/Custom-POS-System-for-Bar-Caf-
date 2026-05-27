Custom POS System for Bar/Café

Point-of-sale platform designed, built, and delivered as a paid freelance engagement (2025).

<img width="1837" height="860" alt="image" src="https://github.com/user-attachments/assets/f1efaf07-8f7b-44ca-98a1-cd6d267c3f02" />
<img width="1889" height="873" alt="image" src="https://github.com/user-attachments/assets/da49a8ed-31fa-4ac8-bcb6-18de41bff563" />
<img width="1896" height="865" alt="image" src="https://github.com/user-attachments/assets/a694344d-085c-47e4-9f3c-2dffa097dc94" />


Project overview
A custom point-of-sale system designed and built for a small bar/café in Colombia. The platform replaced a manual paper-based sales tracking process with an integrated system handling sales, shift management, inventory control, and financial reporting.
The problem
The client was tracking sales on paper notebooks with end-of-shift reconciliation done manually. This created several pain points:

Cash mismatches between physical money and recorded sales
Zero visibility into inventory consumption vs sales
No way to track payment method mix (cash vs card vs Nequi)
No daily or monthly P&L reporting
Owner had to physically visit the location to check business performance

Solution architecture
Browser-based POS running locally on the cashier's device, syncing in real-time to Firebase. Designed for low-friction operation by non-technical staff.
┌──────────────────────┐
│   Cashier Browser    │ ◄─── HTML/JS UI for sales entry
│   (POS interface)    │      Optimized for tablet screens
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│      Firebase        │ ◄─── Firestore for transactions
│   (Realtime sync)    │      Auth for shift logins
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│   Owner Dashboard    │ ◄─── Daily / monthly reports
│   (Web)              │      P&L breakdown by category
└──────────────────────┘
Key features delivered

Sales tracking — itemized receipts with timestamp and shift attribution
Shift management — multi-cashier support with individual reconciliation
Payment method breakdown — cash / card / Nequi with automatic transaction-cost accounting per method
Inventory control — stock decrements per sale, low-stock alerts
Daily / monthly P&L — automated reporting by product category
Role-based access — separate cashier and owner views

Tech stack

Frontend: HTML, JavaScript, Tailwind CSS
Backend: Firebase (Firestore + Authentication)
Hosting: Firebase Hosting
Authentication: Firebase Auth with role-based rules

Technical decisions
A few decisions worth noting because they reflect the trade-offs of building for a real small business with real constraints:
Why no React/Vue framework
Client environment had unstable internet. Needed minimal bundle size and graceful behavior when connectivity dropped. Vanilla JS + Firebase SDK gave the lightest footprint without sacrificing functionality.
Why Firebase over a custom backend
Tight budget and delivery timeline (~6 weeks from spec to live). Firebase provided authentication, realtime sync, and hosting in a single managed stack — letting me focus engineering time on business logic, not infrastructure.
Why a web app instead of native
Client accessed the system from low-cost Android tablets that varied in OS version. A web app rendered consistently across devices and avoided the maintenance burden of native binaries.
Why transaction-cost accounting per payment method
The client paid different processing fees for card payments vs Nequi vs cash (handling cost). Tracking these at transaction time meant the P&L reflected true net revenue, not gross.
Why the code is private
This was a paid client engagement; the codebase was transferred to the client as part of the deliverable. The README documents the architecture, decisions, and outcomes without exposing proprietary implementation details.
Outcome
System delivered on time and has been operational since 2025. Owner reports significant reduction in end-of-shift reconciliation time and full visibility into payment method breakdown for the first time. The shift management feature surfaced patterns in cash-handling discrepancies that were previously invisible.
Lessons learned

Non-technical users need radical simplification. The first iteration had a "categories" dropdown — the client's staff couldn't reliably classify drinks. Simplified to a visual grid of pre-set product buttons. Adoption tripled.
Real-time sync is overkill for some use cases. Initially synced every keystroke. Caused lag on slow connections. Moved to batch sync at transaction close — better UX, lower Firebase costs.
Documentation matters more than features when you hand off code. The client's "in-house IT" was a 19-year-old nephew. Wrote a complete operator manual + admin guide in Spanish to make the system maintainable without me.


📫 LinkedIn · urrutiab67@gmail.com · GitHub
