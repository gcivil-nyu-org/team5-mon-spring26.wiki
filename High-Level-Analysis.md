## High-Level Context Diagram

![Design Analysis Image](https://github.com/gcivil-nyu-org/team5-mon-spring26/blob/develop/assests/simpleUseCaseDiagram.png)
# Design Analysis: Treestagram Platform

## User Personas

### Environmental Enthusiast
In our program, environmental enthusiasts are individuals deeply passionate about urban greenery. They actively seek out information regarding New York City's tree population and wish to contribute by sharing photos and observations. These users utilize the platform to document tree health and advocate for the preservation of urban nature.

### Local Resident
Local residents are casual users who interact primarily with trees in their immediate neighborhood. Their main goal is social interaction and community improvement. They use the platform to connect with neighbors, discuss local environmental issues, and foster a sense of ownership over their shared green spaces.

### Researcher
Researchers are data-driven users focused on analyzing urban tree health trends over time. They rely on the platform to provide accurate, aggregated, and longitudinal data. For them, the integrity of the database and the history of tree care are critical for academic or municipal studies.

### Caretaker
Caretakers are trusted stewards responsible for monitoring specific trees. This role is earned through high engagement and approval. Caretakers have special privileges, such as posting temporary announcements in group chats and submitting official forms to update the tree's health status in the database. They are the primary guardians of the platform's physical assets.

### Administrator
The administrator is responsible for the overall platform integrity, data accuracy, and user safety. They oversee content moderation, manage caretaker applications, and ensure the system operates smoothly. Admins have the authority to edit the master database directly and ban harmful users to maintain a safe community environment.

---

## Epics

### Account Registration & Management
**Scope:** Authentication, profile management, and account security for all user roles.
Users can register on our platform using their email credentials. They can manage their personal profiles, ensure account security through password recovery, and have the option to leave the platform by deleting their account.

* As a user, I want to sign up using Gmail, username, and password so that I can have an account.
* As a user, I want to be able to sign into my account using my password.
* As a user, I want to be able to log out of my account.
* As a user, I want to view and edit my profile information.
* As a user, I want the ability to recover my account through email if I forget my credentials.
* As a user, I want to delete my account.

### Tree Discovery & Dashboard
**Scope:** Search functionality, data visualization, and tree-specific communication channels.
Users can locate trees through filters or borough-specific searches. Each tree features a comprehensive dashboard displaying health info, photos, and caretakers. Users can also join specific group chats to discuss the tree's status with the community.

* As a user, I want to search for trees by borough or specific filters.
* As a user, I want to follow trees so they show up on my feed.
* As a user, I want to see a tree’s dashboard containing all relevant info, photos, caretakers, and the group chat link.
* As a user, I want to join a tree’s group chat when I follow it to discuss it with others.
* As a caretaker, I want to make temporary announcements (24-hour limit) in the group chat for warnings or updates.
* As a caretaker, I want to fill out a form to notify admins of health or environmental changes to be reflected in the database.

### Social Interaction & Feed
**Scope:** Community engagement, content creation, and personalized feeds.
Users can contribute to the community by posting photos and observations. The platform provides a personalized feed based on followed trees or location. Users can interact with content through likes, comments, and reactions.

* As a user, I want to post photos and observations about a tree to keep the community informed.
* As a user, I want to be able to delete my own posts and comments.
* As a user, I want to like, dislike, or remove reactions from posts.
* As a user, I want to comment on posts to share my thoughts.
* As a user, I want to scroll a personalized feed of trees I follow.
* As a user, I want to scroll a feed filtered by trees in my specific borough.

### Caretaker Stewardship
**Scope:** The lifecycle of the Caretaker role, including application, assignment, and inactivity protocols.
This epic manages the specialized workflow for Caretakers. It includes the formal application process, the ability to voluntarily step down, and automated systems to handle inactivity or abandonment of a tree.

* As a user, I want to apply to be a caretaker via a formal application.
* As an admin, I want to approve or reject caretaker applications and appoint them to specific trees.
* As a caretaker, I want to voluntarily relinquish my role through a simple form to step down responsibly.
* As a caretaker, I want to receive confirmation once the tree has been released for reassignment.
* As a caretaker, I want to be warned of inactivity after 15 days and 25 days.
* As a caretaker, I want my account to be deleted after 30 days of inactivity.
* As a caretaker, if my account is removed for inactivity, I want an automated announcement in the group chat stating the position is available.

### Content Moderation & Safety
**Scope:** Tools for maintaining community standards and user safety.
Admins and Caretakers share the responsibility of keeping the platform safe. This includes flagging inappropriate content, banning abusive users, and providing tools for users to block unwanted interactions.

* As a caretaker, I want to flag or take down inappropriate posts or spam related to my assigned tree.
* As an admin, I want to flag/remove inappropriate posts and comments across the entire platform.
* As an admin, I want to be able to ban harmful users from the platform.
* As a user, I want to report abusive users or block specific users from interacting with me.

### Administrator System Operations
**Scope:** High-level system maintenance and data integrity.
Admins require direct access to the core database to correct errors and ensure the NYC tree data remains accurate and up-to-date with official records.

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