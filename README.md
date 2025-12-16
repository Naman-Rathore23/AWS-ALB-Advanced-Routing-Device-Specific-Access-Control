# AWS ALB Advanced Routing: Device-Specific Access Control


## 🎯 Project Objective
The goal of this practical was to create a "Smart Routing" environment where specific paths are restricted based on the user's device:
* **Mobile Users:** Allowed to access `/naman/` but blocked from `/lalita/`.
* **Desktop Users:** Allowed to access `/lalita/` but blocked from `/naman/`.
* **Custom Errors:** Serve personalized 503 Fixed Responses instead of standard error pages.

---

## 🏗️ Infrastructure Setup

### 1. Target Groups (TGs)
I created two separate target groups to host different user content:
* **TG-naman:** Registered with `instance-01` (serving Naman's content).
* **TG-lalita:** Registered with `instance-02` (serving Lalita's content).

![Target Group List](./target-groups.png)

### 2. ALB Listener Rules Logic
The core "intelligence" lies in the Listener Rules. I configured 4 rules with specific priorities:

| Priority | Condition (IF) | Action (THEN) |
| :--- | :--- | :--- |
| **1** | Path: `/naman/*` AND Header `user-agent`: `*mobile*` | **Forward** to `TG-naman` |
| **2** | Path: `/naman/*` | **Fixed Response 503**: "This website is not for desktop users." |
| **3** | Path: `/lalita/*` AND Header `user-agent`: `*mobile*` | **Fixed Response 503**: "This website is not for mobile users." |
| **4** | Path: `/lalita/*` | **Forward** to `TG-lalita` |
| **Last** | Default (No other rules apply) | **Forward** to `Default-TG` |

![ALB Rules Setup](./alb-rules.png)

---

## 🧪 Real-World Testing Results

### ✅ Mobile Access (Success)
* **Request:** `.../naman/` from a Mobile browser.
* **Output:** *"Hello naman this is your instance-01..."*
  
![Mobile Success](./mobile-success.png)  

### ❌ Desktop Access to Mobile Path (Blocked)
* **Request:** `.../naman/` from a Desktop browser.
* **Output:** *"This website is not for desktop users."* (Custom 503 Message).

![Desktop Blocked](./desktop-blocked.png)

### ✅ Desktop Access (Success)
* **Request:** `.../lalita/` from a Desktop browser.
* **Output:** *"hello lalita this is your instance-02..."*

![Desktop Success](./desktop-success.png)

### ❌ Mobile Access to Desktop Path (Blocked)
* **Request:** `.../lalita/` from a Mobile browser.
* **Output:** *"This website is not for mobile users."* (Custom 503 Message).

![Mobile Blocked](./mobile-blocked.png)

---

## 💡 Key Learnings
1. **And/Or Logic:** ALB rules support multiple conditions in a single rule (Path + Header).
2. **Rule Priority:** ALB evaluates rules from top to bottom. Placing the "Allow" rule above the "Block" rule is critical.
3. **Fixed Response:** Using ALB to return text/HTML directly saves backend server resources.
4. **User-Agent Wildcards:** Using `*mobile*` ensures compatibility across various mobile devices (Android, iPhone, etc.).

---
