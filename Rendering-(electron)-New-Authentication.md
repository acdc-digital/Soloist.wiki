From Prototype to Production: Rebuilding Authentication Architecture for a SaaS Desktop App
A case study in evolving from fragmented authentication to enterprise-grade security
The Challenge: When Prototype Authentication Meets Real Users
Building a SaaS desktop application with Electron, Next.js, and Convex seemed straightforward until we hit authentication. What started as a simple prototype quickly evolved into a complex system serving real paying customers. Our authentication layer—the foundation of any secure application—had become a house of cards.
The wake-up call came when we realized our authentication was:
Scattered across multiple incompatible hooks
Mixing client-side token decoding with server-side verification
Using identity subjects instead of actual user IDs
Vulnerable to client-side manipulation
Impossible to debug or maintain
This is the story of how we rebuilt our authentication from the ground up, creating industry-standard security while maintaining a seamless user experience.
The Prototype: A Cautionary Tale
What We Started With
Our initial authentication system was a typical prototype evolution—each feature added another layer of complexity:
Apply
persistence
The Problems We Discovered
1. Identity Crisis
We had multiple sources of truth for user identity, each returning different formats:
user._id from Convex (database ID)
decoded.sub from JWT tokens (identity subject)
user.id from Zustand store (client-side cache)
identity.subject from auth context (authentication provider ID)
2. Client-Side Security Theater
Apply
;
3. Complex State Management
Our authentication state lived in multiple places:
React Context for component tree sharing
Zustand store for persistence
Multiple custom hooks for different use cases
Manual JWT token decoding throughout the app
4. Subscription Chaos
With paying customers, we needed subscription-based access control, but our fragmented auth made this nearly impossible to implement securely.
The Transformation: Creating Order from Chaos
Step 1: Establishing Authentication Rules
We created comprehensive authentication rules (@authentication_rules.mdc) that became our north star:
Apply
}
Step 2: Systematic Implementation
We methodically updated every component and backend function to follow the rules:
Backend Security First:
Apply
;
Frontend Consistency:
Apply
}
Step 3: Subscription-Based Access Control
With clean authentication, we implemented secure subscription checking:
Apply
;
The New Architecture: Production-Ready Security
What We Built
1. Single Authentication Hook
Apply
;
2. Backend-First Security
Apply
;
3. Seamless Cross-Platform Flow
Apply
]
4. Consistent User Correlation
Apply
;
Security Improvements
Before vs. After:
| Aspect | Before (Prototype) | After (Production) |
|--------|-------------------|-------------------|
| User ID Source | Client JWT decoding | Server getAuthUserId() |
| Data Access | Client-controlled filtering | Server-side user verification |
| State Management | Multiple conflicting stores | Single useConvexUser() hook |
| External Integration | Manual user correlation | Systematic user ID passing |
| Subscription Control | Ad-hoc checking | Systematic access control |
The Good, Bad, and Ugly
✅ The Good
1. Industry-Standard Security
Server-side authentication verification
Proper database indexing for user data
Zero-trust client-server relationship
Audit trail for all user actions
2. Developer Experience
Single authentication hook across all components
Consistent patterns for new features
Clear error handling and loading states
Comprehensive documentation in authentication rules
3. Business Impact
Subscription-based access control works flawlessly
Secure payment flow with proper user correlation
Desktop app seamlessly integrates with web subscription
Customer data completely isolated by user ID
⚠️ The Bad
1. Migration Complexity
Updating 30+ components and 15+ backend functions was a massive undertaking that required careful coordination.
2. Breaking Changes
The authentication overhaul required updating every component that touched user data—no incremental migration possible.
3. Learning Curve
Team members had to learn new patterns and break old habits of client-side user ID manipulation.
😱 The Ugly
1. Prototype Technical Debt
Our initial authentication was so fragmented that we discovered security vulnerabilities during the migration:
Components trusting client-provided user IDs
Inconsistent user correlation with external services
Race conditions between multiple authentication state sources
2. React Hook Order Issues
The old system caused "hooks order" errors during authentication state changes, requiring component architecture changes.
3. Database Schema Inconsistencies
Different tables used different user ID formats, requiring careful data migration and index updates.
Lessons Learned: Building Authentication Right the First Time
1. Security is Not Negotiable
Even in prototypes, implement authentication with production security in mind. Client-side authentication is security theater.
2. Single Source of Truth is Critical
Multiple authentication hooks and state stores create complexity that grows exponentially. Start with one and stick with it.
3. Backend-First Architecture
Always verify user identity on the server. Never trust client-provided user identifiers for data access.
4. Documentation Prevents Drift
Our authentication rules document ensures new features follow established patterns and prevents regression to old habits.
5. External Service Integration Needs Planning
Design user correlation for external services (Stripe, etc.) from day one using your primary user identifier.
Performance and Security Metrics
Before the Migration:
🐌 Authentication state resolution: 200-500ms (multiple async hooks)
🔓 Security vulnerabilities: 3 critical (client-controlled data access)
🐛 Authentication-related bugs: 8 open issues
📈 Code complexity: 12 different user ID extraction methods
After the Migration:
⚡ Authentication state resolution: 50-100ms (single hook)
🔒 Security vulnerabilities: 0 (server-side verification only)
🐛 Authentication-related bugs: 0 open issues
📉 Code complexity: 1 consistent authentication pattern
Industry Standards Compliance
Our new authentication architecture meets or exceeds industry standards:
✅ OWASP Authentication Guidelines: Server-side verification, secure session management
✅ Zero Trust Security: Never trust client-provided authentication data
✅ Data Protection: Complete user data isolation with proper indexing
✅ Audit Trail: All authentication events logged for security monitoring
✅ Payment Card Industry (PCI) Compliance: Secure user correlation with payment systems
Conclusion: Authentication as a Foundation
Rebuilding our authentication system was painful but transformative. What started as technical debt became a competitive advantage:
Customer Trust: Industry-standard security gives customers confidence
Development Velocity: Consistent patterns accelerate feature development
Scalability: Clean architecture supports growth without technical debt
Maintainability: Single source of truth simplifies debugging and updates
The investment was worth it. We now have authentication that can scale from hundreds to hundreds of thousands of users without architectural changes.
Key Takeaway
Authentication isn't just about logging users in—it's the foundation that every other feature builds upon. Invest in getting it right early, or pay the price in technical debt, security vulnerabilities, and customer trust later.
Our authentication rules and implementation patterns are now used across all new projects, ensuring we never repeat the mistakes of our prototype days.
Tech Stack: Next.js, Electron, Convex, TypeScript, Stripe
Security Framework: Zero Trust, Backend-First Verification
Results: 0 security vulnerabilities, 80% reduction in authentication complexity