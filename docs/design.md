# Umoja Community – Design Document

## 1. User Stories

1. As a visitor, I want to view all communities so that I can discover available communities.
2. As a visitor, I want to search communities by name so that I can find a specific community.
3. As a member, I want to view community details so that I understand its purpose.
4. As an admin, I want to create a community so that people can discover and join it.
5. As a member, I want to see community creation dates so that I understand when communities were established.
6. As an admin, I want every community to have a unique ID so that it can be identified easily.

## 2. Roles

### Admin
- Create new communities.
- Manage community information.
- View all communities.

### Member
- View available communities.
- Search communities by name.
- View individual community details.

## 3. Entities

### User
- id
- name
- email
- password
- role

### Community
- id
- name
- description
- type
- createdAt

### Membership
- id
- userId
- communityId
- joinedAt

### Post
- id
- userId
- communityId
- content
- createdAt

### Comment
- id
- postId
- userId
- content
- createdAt

## 4. API

| Method | Endpoint | Description |
|---|---|---|
| GET | /api/communities | Get all communities |
| GET | /api/communities?search=name | Search communities by name |
| GET | /api/communities/:id | Get a community by ID |
| POST | /api/communities | Create a new community |

### Data Storage
Communities will initially be stored in an in-memory array inside the CommunitiesService. Data will be lost when the server restarts.

In the next development phase, MongoDB will replace the in-memory storage without requiring changes to the controller.