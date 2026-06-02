---
name: Security Standards
description: Protocols for application security, authentication, RBAC, data protection, and error privacy.
activation: Always On
---

# Security Standards

All code modifications and endpoints must adhere strictly to security best practices to protect workspace assets and data.

## 🔒 Security Protocols

- **Authentication**: All sensitive routes must be protected by a standard authentication layer.
- **Authorization (RBAC)**: Implement role-based access control for both frontend views and backend endpoints.
- **Data Protection**: Ensure all database queries are parameterized to prevent injection attacks.
- **Error Privacy**: Return structured JSON errors for debugging but avoid leaking system internals or stack traces to the end-user.
