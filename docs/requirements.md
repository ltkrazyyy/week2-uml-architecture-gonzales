\# PulseNote – User Requirements



\## User Story 1: User Login and Registration



\*\*User Story:\*\*



As a user, I want to register an account and log in so that I can securely access my personal notes.



\### Acceptance Criteria



\*\*Scenario 1: Successful Registration\*\*



\- \*\*Given\*\* that I am a new user with valid registration details,

\- \*\*When\*\* I submit the registration form,

\- \*\*Then\*\* the system creates my account and confirms successful registration.



\*\*Scenario 2: Successful Login\*\*



\- \*\*Given\*\* that I already have a registered account,

\- \*\*When\*\* I enter my correct email and password,

\- \*\*Then\*\* the system authenticates me and grants access to my notes.



\---



\## User Story 2: Creating a Note



\*\*User Story:\*\*



As a logged-in user, I want to create and save notes so that I can keep important information in one place.



\### Acceptance Criteria



\*\*Scenario 1: Create a Note Successfully\*\*



\- \*\*Given\*\* that I am logged in,

\- \*\*When\*\* I enter a note title and content and click Save,

\- \*\*Then\*\* the system saves the note to the database.



\*\*Scenario 2: Empty Note Validation\*\*



\- \*\*Given\*\* that I am creating a new note,

\- \*\*When\*\* I try to save the note without entering any content,

\- \*\*Then\*\* the system displays a validation message asking me to enter note content.



\---



\## User Story 3: AI Action-Item Extraction



\*\*User Story:\*\*



As a logged-in user, I want PulseNote to use AI to extract action items and tags from my notes so that I can easily identify important tasks and topics.



\### Acceptance Criteria



\*\*Scenario 1: Successful AI Analysis\*\*



\- \*\*Given\*\* that I have an existing note with meaningful content,

\- \*\*When\*\* I click the Extract Action Items button,

\- \*\*Then\*\* the system sends the note content to the external LLM API and displays the extracted action items and tags.



\*\*Scenario 2: Failed AI Analysis\*\*



\- \*\*Given\*\* that I request AI analysis of a note,

\- \*\*When\*\* the external LLM API is unavailable or returns an error,

\- \*\*Then\*\* the system displays an error message and keeps my original note unchanged.



\---



\## User Story 4: Searching and Filtering Notes



\*\*User Story:\*\*



As a logged-in user, I want to search and filter my notes so that I can quickly find the information I need.



\### Acceptance Criteria



\*\*Scenario 1: Search Notes\*\*



\- \*\*Given\*\* that I have multiple saved notes,

\- \*\*When\*\* I enter a keyword in the search bar,

\- \*\*Then\*\* the system displays notes containing the matching keyword.



\*\*Scenario 2: Filter Notes by Tag\*\*



\- \*\*Given\*\* that my notes have AI-generated tags,

\- \*\*When\*\* I select a specific tag from the filter options,

\- \*\*Then\*\* the system displays only notes associated with that tag.

