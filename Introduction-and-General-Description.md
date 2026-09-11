# 1. Introduction

### 1.1 Purpose

The purpose of this document is to define in detail the functional and non-functional requirements for "EventsWorld," a comprehensive web platform focused on the efficient management of events.

### 1.2 Product Scope

"Event's World" is a multi-user platform. It centralizes event management, registration, and full logistics management for all types of events. It includes a technical support module, dynamic registration flow to events and events management — all built on a robust Object-Oriented architecture and relational database.

---

## 2. Overall Description

### 2.1 User Roles and Permissions

The system empowers all users under a Role-Based Access Control (RBAC) scheme, with specific views and hierarchies:

---

1. **Super Admin (Core Team):**

* *Access:* Global, platform-wide administrative view.
* *Capabilities:* Event management, user auditing and Support Inbox administration.

---

2. **Organizer (Event Creator):**

* *Access:* Internal management view for events they have created.
* *Capabilities:* Full control over logistics and definition of additional required fields. Has exclusive access to the **Event Balance** and is the main role authorized to manage their own events .

---

3. **Co-Administrator (Guest):** (not available - SOON)

* *Access:* Internal management view for events they were invited to.
* *Capabilities:* Supports logistics, scheduling, and team organization. **Strict restriction:** No access to the “Event Balance”.

---

4. **Regular User (Participant):**

* *Access:* Public browsing view and “My Events” dashboard.
* *Capabilities:* Event search, registration and own account administration