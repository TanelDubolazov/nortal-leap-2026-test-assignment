# AI Usage

Briefly describe how you used AI (tools, prompts, code snippets, fixes). Be concise and honest (using AI is fine; it's just a tool; we want to know your method). If you did not use AI, state that here.

Used Copilot for Java/Spring syntax and best practices instead of documentation due to time constraints. I double checked most suggestions since I encountered some hallucinations. Also had Copilot explain the project structure to get up to speed faster.

## Sample prompts

- "why does java use Optional instead of nil like go?"
- "how do count queries work in Spring Data JPA"
- "remove first element from list java"
- "difference between Optional.orElse and orElseThrow"
- "how to hand off a returned book to the next person in queue"

# Assumptions

- Member can't reserve a book they already have loaned (prevents meaningless queue entries)
- Return validation requires memberId even though API marks it optional (needed to enforce "only borrower can return")
- Members cannot be deleted while they have books on loan
- Deleting a member removes them from all reservation queues
- Deleting a book clears its loan (no longer counts towards member's limit)
- Deleting a book removes all its reservations
- Creating a book/member with an existing ID returns ALREADY_EXISTS (no silent overwrite)