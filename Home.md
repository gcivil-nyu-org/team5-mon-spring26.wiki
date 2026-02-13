![Design Analysis Image](https://github.com/gcivil-nyu-org/team5-mon-spring26/blob/develop/assests/wiki.png)
# Treestagram Project Requirements

This page outlines the user roles, functional requirements (Epics), and system behaviors for the Treestagram platform.

---

## User Roles and Personas

| Role | Description |
| :--- | :--- |
| **Environmental Enthusiast** | Passionate about urban greenery. Actively seeks/shares NYC tree info and contributes photos/observations. |
| **Local Resident** | Casual users interacting with neighborhood trees. Focuses on social interaction and community improvement. |
| **Researcher** | Data-driven users focused on urban tree health trends. Relies on accurate, aggregated, and longitudinal data. |
| **Caretaker** | Trusted stewards responsible for monitoring specific trees. This role is earned through high engagement. |
| **Administrator** | Responsible for platform integrity, data accuracy, and safety. Oversees moderations and system operations. |

---

## Epics and User Stories

### 1. User Authentication and Profiles
* As a user, I want to sign up using Gmail, username, and password so that I can have an account.
* As a user, I want to be able to sign into my account using my password.
* As a user, I want to be able to log out of my account.
* As a user, I want to view and edit my profile information.
* As a user, I want the ability to recover my account through email if I forget my credentials.
* As a user, I want to delete my account.

### 2. Tree Database and Dashboard
#### Discovering Trees
* As a user, I want to search for trees by borough or specific filters.
* As a user, I want to follow trees so they show up on my feed.

#### Dashboard
* As a user, I want to see a tree’s dashboard containing all relevant info, photos, caretakers, and the group chat link.

#### Tree Group Chat
* As a user, I want to join a tree’s group chat when I follow it to discuss it with others.
* As a caretaker, I want to make temporary announcements (24-hour limit) in the group chat for warnings or updates.

#### Database Updates
* As a caretaker, I want to fill out a form to notify admins of health or environmental changes to be reflected in the database.

### 3. Posts, Feed, and Social Interaction
* As a user, I want to post photos and observations about a tree to keep the community informed.
* As a user, I want to be able to delete my own posts and comments.
* As a user, I want to like, dislike, or remove reactions from posts.
* As a user, I want to comment on posts to share my thoughts.
* As a user, I want to scroll a personalized feed of trees I follow.
* As a user, I want to scroll a feed filtered by trees in my specific borough.

### 4. Caretaker Role and Stewardship
#### Application and Assignment
* As a user, I want to apply to be a caretaker via a formal application.
* As an admin, I want to approve or reject caretaker applications and appoint them to specific trees.

#### Relinquishment
* As a caretaker, I want to voluntarily relinquish my role through a simple form to step down responsibly.
* As a caretaker, I want to receive confirmation once the tree has been released for reassignment.

#### Inactivity and Implicit Relinquishment
* As a caretaker, I want to be warned of inactivity after 15 days and 25 days.
* As a caretaker, I want my account to be deleted after 30 days of inactivity.
* As a caretaker, if my account is removed for inactivity, I want an automated announcement in the group chat stating the position is available.

### 5. Content Moderation and Safety
* As a caretaker, I want to flag or take down inappropriate posts or spam related to my assigned tree.
* As an admin, I want to flag/remove inappropriate posts and comments across the entire platform.
* As an admin, I want to be able to ban harmful users from the platform.
* As a user, I want to report abusive users or block specific users from interacting with me.

### 6. Administrator System Operations
* As an admin, I want to directly edit the database for any tree to ensure information is up-to-date.
* As an admin, I want to oversee the integrity of the community and data accuracy.

---

## Technical and Internal Requirements

### Deployment and Testing
* As a user, I want a stable and responsive application.
* As a developer, I want clear documentation for maintenance and scaling.

### Data Management
* **Database:** Integration and migration of NYC Open Data tree databases.
* **User Management:** Secure storage and handling of user credentials and profile data.