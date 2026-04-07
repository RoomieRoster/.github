# .github
Original App Design Project - README Template
===

# RoomieRoster

## Table of Contents

1. [Overview](#Overview)
2. [Product Spec](#Product-Spec)
3. [Wireframes](#Wireframes)
4. [Schema](#Schema)

## Overview

### Description

RoomieRoster is a chore management app for roommates. Users create a shared household, add chores, assign them manually or by rotation, and mark them complete. Push notifications keep everyone accountable, and streaks reward consistency — no more passive-aggressive sticky notes or group chat arguments.

### App Evaluation

- **Category:** Productivity / Lifestyle
- **Mobile:** Mobile is essential — push notifications remind users when chores are due or overdue, and the app is designed for quick check-ins throughout the day. The camera can be used to verify completed chores with a photo. Not practical as a web-only experience.
- **Story:** Any college student with roommates immediately gets it. The app replaces the awkward group chat argument about whose turn it is to clean the bathroom. Clear, simple value — everyone knows what they're supposed to do and when.
- **Market:** College students and young adults sharing housing. Well-defined, easy-to-reach audience that can be tested with in a university setting.
- **Habit:** Daily to weekly use. Users return to check off chores, see if roommates have done theirs, and track streaks. Both creation (assigning chores) and consumption (checking status) happen regularly.
- **Scope:** Narrow and well-defined. Core loop — create chore, assign user, mark done — is immediately buildable. A stripped-down V1 is still a useful, complete product.

## Product Spec

### 1. User Stories (Required and Optional)

**Required Must-have Stories**

* User can create an account and log in
* User can create a household and invite roommates via a code
* User can add chores to the household chore list
* User can assign a chore to a specific roommate
* User can mark a chore as complete
* User can view all chores and their current status (assigned, pending, done)
* User can receive push notifications when a chore is due

**Optional Nice-to-have Stories**

* User can set up automatic chore rotation among roommates
* User can attach a photo when marking a chore complete
* User can view a streak counter for consecutive weeks of completed chores
* User can leave a comment or note on a chore
* User can set recurring chores (daily, weekly, monthly)
* User can see a history of completed chores

### 2. Screen Archetypes

- [ ] **Login / Register Screen**
  * User can create an account or log in with existing credentials

- [ ] **Home / Chore Feed Screen**
  * User can view all chores for the household, filtered by status (all, pending, done)
  * User can mark a chore as complete from this screen

- [ ] **Add Chore Screen**
  * User can create a new chore, set a due date, and assign it to a roommate

- [ ] **Chore Detail Screen**
  * User can view details of a specific chore including assignee, due date, and status
  * User can optionally attach a completion photo

- [ ] **Household Screen**
  * User can view all roommates in the household
  * User can share the household invite code with new roommates

- [ ] **Profile / Settings Screen**
  * User can view their assigned chores and streak
  * User can update notification preferences

### 3. Navigation

**Tab Navigation** (Tab to Screen)

- [ ] Home (Chore Feed)
- [ ] Household
- [ ] Profile

**Flow Navigation** (Screen to Screen)

- [ ] **Login / Register Screen**
  * Leads to **Home / Chore Feed Screen**

- [ ] **Home / Chore Feed Screen**
  * Leads to **Chore Detail Screen** (tap a chore)
  * Leads to **Add Chore Screen** (tap + button)

- [ ] **Add Chore Screen**
  * Leads back to **Home / Chore Feed Screen** on save

- [ ] **Chore Detail Screen**
  * Leads back to **Home / Chore Feed Screen**

- [ ] **Household Screen**
  * No outbound navigation

- [ ] **Profile / Settings Screen**
  * No outbound navigation

## Wireframes
![WhatsApp Image 2026-04-02 at 9 12 42 PM](https://github.com/user-attachments/assets/14853e8a-4fe5-4a4b-9727-e105710eb4ef)

<img width="820" height="781" alt="RoomieRosterWF" src="https://github.com/user-attachments/assets/ea0510f0-f3c2-4f24-be70-befce53ed640" />


### [BONUS] Digital Wireframes & Mockups

### [BONUS] Interactive Prototype

## Schema

### Models

**User**
| Property     | Type   | Description                                        |
|--------------|--------|----------------------------------------------------|
| userId       | String | Unique ID for the user                             |
| username     | String | Display name shown to roommates                    |
| email        | String | User's email for authentication                    |
| password     | String | User's password for login authentication           |
| householdId  | String | ID of the household the user belongs to            |
| streak       | Number | Consecutive weeks with all chores completed        |

**Household**
| Property    | Type   | Description                                        |
|-------------|--------|----------------------------------------------------|
| householdId | String | Unique ID for the household                        |
| name        | String | Name of the household (e.g. "Apt 4B")              |
| inviteCode  | String | Shareable code for joining the household           |
| memberIds   | Array  | List of user IDs in the household                  |

**Chore**
| Property    | Type     | Description                                        |
|-------------|----------|----------------------------------------------------|
| choreId     | String   | Unique ID for the chore                            |
| householdId | String   | ID of the household this chore belongs to          |
| title       | String   | Name of the chore (e.g. "Vacuum living room")      |
| assignedTo  | String   | User ID of the assigned roommate                   |
| dueDate     | DateTime | When the chore is due                              |
| isComplete  | Boolean  | Whether the chore has been marked done             |
| completedAt | DateTime | Timestamp when the chore was completed             |
| photoUrl    | String   | Optional URL of completion photo                   |

### Networking

- **Login / Register Screen**
  - `[POST] /users` — create a new user account
  - `[POST] /login` — authenticate and return session token

- **Home / Chore Feed Screen**
  - `[GET] /households/:householdId/chores` — retrieve all chores for the household
  - `[PUT] /chores/:choreId` — mark a chore as complete

- **Add Chore Screen**
  - `[POST] /chores` — create a new chore and assign it to a roommate

- **Chore Detail Screen**
  - `[GET] /chores/:choreId` — retrieve details for a specific chore
  - `[PUT] /chores/:choreId` — update chore (add photo, edit details)

- **Household Screen**
  - `[GET] /households/:householdId` — retrieve household info and member list
  - `[POST] /households` — create a new household
  - `[PUT] /households/:householdId/join` — join a household via invite code

- **Profile / Settings Screen**
  - `[GET] /users/:userId` — retrieve user profile and streak data
  - `[PUT] /users/:userId` — update notification preferences
