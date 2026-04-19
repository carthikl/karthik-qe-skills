# How to Use These Skills

## Prerequisites
- Claude Code installed
- GitHub repository created
- Java 17+ and Maven (for Java skills)

## Steps

1. Open the SKILL.md for the skill you want
2. Find the Variables table
3. Replace all variables with your values
4. Create a new GitHub repository
5. Clone it locally
6. Open Claude Code in the repository folder:
   cd your-repo
   claude
7. Paste Prompt 1 and wait for completion
8. Review output before proceeding
9. Continue through prompts in sequence
10. Run the verification checklist before committing

## The Director Operating Model

You are not the coder. You are the architect.

Your job:
- Specify what needs to exist and why
- Review every output against the spec
- Accept deviations with sound rationale
- Reject outputs that don't meet the standard
- Commit only when tests pass

Claude Code's job:
- Generate the implementation
- Fix its own failures
- Report deviations with reasoning

## Verification Before Every Commit

Never commit without running:
mvn test -pl [module]

Green tests only. No exceptions.
