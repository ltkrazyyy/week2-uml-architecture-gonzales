PulseNote – System Architecture

1. Component Diagram

This diagram shows how the main parts of PulseNote communicate with each other.

```mermaid
flowchart LR
    User[User]
    Frontend[Frontend Client]
    Backend[REST API Backend]
    Database[(Database)]
    LLM[External LLM API]

    User -->|HTTPS| Frontend
    Frontend -->|HTTPS / JSON| Backend
    Backend -->|SQL Queries| Database
    Backend -->|HTTPS / JSON| LLM
    LLM -->|JSON Response| Backend
    Database -->|Query Results| Backend
    Backend -->|HTTP Response / JSON| Frontend
    Frontend -->|Display Results| User

2. Sequence Diagram

This diagram traces User Story 3: AI Action-Item Extraction.

```mermaid
sequenceDiagram
    actor User
    participant Frontend as Frontend Client
    participant Backend as REST API Backend
    participant DB as Database
    participant LLM as External LLM API

    User->>Frontend: Click Extract Action Items
    Frontend->>Backend: POST /notes/{id}/analyze
    Backend->>DB: Read note content
    DB-->>Backend: Return note content
    Backend->>LLM: Send note for AI analysis
    LLM-->>Backend: Return action items and tags
    Backend->>DB: Save AI analysis and tags
    DB-->>Backend: Confirm successful save
    Backend-->>Frontend: HTTP 200 OK / JSON results
    Frontend-->>User: Display action items and tags

3. Class Diagram

This diagram shows the main classes, their attributes, methods, and relationships.

```mermaid
classDiagram
    class User {
        +int userId
        +String name
        +String email
        +String password
        +register()
        +login()
        +searchNotes()
    }

    class Note {
        +int noteId
        +int userId
        +String title
        +String content
        +Date createdAt
        +createNote()
        +updateNote()
        +deleteNote()
    }

    class AIAnalysis {
        +int analysisId
        +int noteId
        +String actionItems
        +Date analyzedAt
        +extractActionItems()
        +generateTags()
    }

    class Tag {
        +int tagId
        +String tagName
        +addTag()
        +removeTag()
    }

    User "1" --> "0..*" Note : creates
    Note "1" --> "0..1" AIAnalysis : has
    Note "0..*" --> "0..*" Tag : contains