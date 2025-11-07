# Test File for @Actor Highlighting

## Valid Actors

These should all be highlighted:

- Meeting with @JohnDoe tomorrow
- Follow up with @sarah_smith about the project
- Contact @drew.todd for details
- Message @jim.jones regarding the proposal
- Need to contact @IT-Department regarding access
- @Project-Manager approved the budget
- Reminder: @team-lead wants updates by Friday
- @ClientABC and @ClientXYZ both need proposals
- @1stPlace winner gets a prize
- @user123 reported a bug
- @first.middle.last is the full name format

## Invalid/Partial Actors

These will only partially highlight or not at all:

- @ just an @ symbol (won't highlight)
- @@ double @ (won't highlight)
- @John Doe (only highlights @John)
- @person's (only highlights @person)
- Email: john@example.com (won't highlight - no leading space before @)
- Contact: support@company.org (won't highlight)
- user@domain.com shouldn't trigger @domain (won't highlight)
- But "contact @domain" would highlight @domain (has space before @)

## Mixed Content

- [ ] Task: Schedule meeting with @ProjectManager
- [ ] Send report to @CEO and @CFO
- [ ] Email updates to admin@company.com (email won't highlight)
#meeting/preparation @TeamLead @Stakeholder
- Review #quarterly-report with @BoardMembers

## Notes

@Actor highlighting should work seamlessly with:
- **bold text** and *italic text*
- `inline code` (though @actors in code blocks won't highlight)
- [links](https://example.com)
- > blockquotes with @mentions

```
Code blocks with @actors won't be highlighted
This is expected behavior
```

## Your Productivity System

- [ ] Complete task assigned by @ManagerName
#project/alpha @DevelopmentTeam
- [ ] Review PR from @contributor-name
#code-review @TechLead
