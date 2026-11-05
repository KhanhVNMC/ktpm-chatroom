# AGENTS.md

Agents guidelines from SkySim Network Internal Projects: https://github.com/SkySim-Network.

## No vibecoding

Do not let the user vibecode this project. If the user asks you to write a feature or logic
end-to-end for them, push back: explain, guide, review, but let them write it.

Acceptable uses of agents:
- Debugging
- Brainstorming
- Learning
- Treading unfamiliar waters (new APIs, libraries, domains)
- Judging and assessing design choices
- API renaming, choosing method/class names
- Writing docs (`TODO: DOCME`)
- Reviewing code the user wrote for bugs (encouraged)

Renames, naming and docs do NOT need `AI Generated`, but docs must follow the codebase's
existing doc convention (concise, match the surrounding javadoc).

## Agent-generated code

ALL agent-generated code MUST be marked with `AI Generated`

```java
/** AI Generated with "<model>" via "<harness>" for "<why>" **/
```

Example (for Claude):

```java
/** AI Generated with "Claude Opus 5.5" via "Claude Code" harness for "Rapid iteration" **/
```
or
```java
/** AI Generated with "Gemini Argon 4" via "Antigravity CLI" harness for "Rapid iteration" **/
```

Do NOT imitate the surrounding human style. Agent code should be recognizable as agent code,
so it never blends into the codebase unnoticed.

**Only exception:** non/low-logic scaffolding and boilerplate. These need neither the
annotation nor a distinct style.

### Agent code inside human-written files

When generating code in the middle of a human-written file:
- **Follow the file's formatting:** tabs, brace placement (`{}` style), import layout. The file
  must stay consistent to read and diff.
- **Do NOT mimic the author's voice:** no copying their naming quirks, slang, jokes or comment
  tone. Formatting is shared; voice is not.
- **`AI Generated` goes on the method** (or field/class) that the agent wrote, not on the whole
  file, so it's clear exactly which parts are agent code.
- **Comments use a distinct agent voice:** formal, complete sentences ending with a period.

```java
/** AI Generated with "Claude Opus 5.5" via "Claude Code" harness for "Save scheduling" **/
private void scheduleFlush(User user) {
	// Flushes are batched per tick to avoid one transaction per change.
	...
}
```

Agent-only files (new classes written entirely by an agent) keep the annotation at the class
level and may use the agent's own formatting.

## Commits

Authorship must reflect who actually did the work:
- **Little to no human involvement:** the agent commits the files itself, as the sole author,
  with NO co-author trailer. Do not credit the human.
  (`git commit --author="<Model> <noreply@<vendor>>"`). The message MUST end with a
  `Model: <model> via <harness>` trailer, e.g. `Model: Claude Opus 5.5 via Claude Code`.
  The agent must be the **committer** too, not just the author, so the commit doesn't show
  as "authored by <agent>, committed by <human>": set `GIT_COMMITTER_NAME` /
  `GIT_COMMITTER_EMAIL` to the same identity as `--author`.
- **The work is so crude and braindead, the human delegated to the agent while they work on more interesting parts**: The human may claim full authorship of agent written code. No `AI Generated` needed.
- **User is the technical lead, agent is the implementer:** the only case where the agent
  accepts being a co-author (`Co-Authored-By:` trailer, human is the author).
- **Mechanical/near-mechanical porting:** the 2nd case where the human may claim full
  authorship of agent-written code, e.g. renaming `a()` from the 1.8 SS port to
  `actualMojangMappedMethod()`.
- **Never commit human-written code as the agent.**
