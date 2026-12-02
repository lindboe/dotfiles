---
name: finding-sessions
description: Find a past Claude Code session by its title or by something said in it, and return a reference that the user or another agent can use to open, read, or resume it. Use when the user mentions another session or conversation ("the session titled X", "the conversation where we...", "didn't we discuss..."), or asks for a reference to this session or another one. Do not use to search the current conversation.
disable-model-invocation: true
argument-hint: "[session title or phrase]"
---

# Finding sessions

When the user names a session, treat the name as its title first, then as something said in it.

## Procedure

1. **Search by title.** If you have a session-listing tool, such as `list_sessions` in the Claude desktop app, call it with archived sessions included and match on `title`. If you don't have one, use `customTitle` in the transcripts (see Transcripts below).
2. **Search by content.** If no title matches, search for a distinctive phrase from the conversation. A content search such as `search_session_transcripts` matches message text only and never matches titles. It can also miss turns that only exist on disk (see Searching transcripts below), so if it finds nothing, search the transcripts too.
3. **Treat an empty result as a bad query** until you have tried both searches with several phrasings. A caveat that appears on every result explains nothing, and a session is only on another machine if the user says it is.

List every plausible match with its project folder and date.

## References

There are three ids for a session:

- **Title.** What the user remembers. Titles repeat and can be renamed, so use a title only to search.
- **App id** (`local_<uuid>`). Exists only in the Claude desktop app. It is the `sessionId` that `list_sessions`, `search_session_transcripts`, and `get_session` return.
- **CLI session id.** The transcript's file name. Every Claude Code client has one, and `claude --resume` takes it.

Give each receiver the reference it can use:

| Receiver | Reference |
| --- | --- |
| The user, in this chat (desktop app) | `[title](#<app id>)` |
| The user, outside this chat | The `link` field from `get_session` (`claude://…`) |
| An agent in the desktop app | The app id, for `list_events` (read) or `get_session` |
| Any agent with file access | The transcript path |
| Resuming the work | `claude --resume <CLI id>`, run from the session's starting directory |

When the receiver is unknown, give the title, the app id if there is one, and the transcript path.

**This session.** `get_session` with `"self"` returns the app id and link, and `$CLAUDE_CODE_SESSION_ID` holds the CLI id.

**Another session.** No session tool returns the CLI id. Titles do not identify a transcript: forks share their parent's title, or a variant of it such as "<title> (fork)", and a renamed fork still carries the title it inherited. To map an app id to a transcript, first narrow the candidates with the title, then match the session's `lastActivityAt` to the last record `timestamp` in each transcript. A session that is still in use moves both values, so call `get_session` for `lastActivityAt` right before you read the transcripts, not earlier. The right transcript is the one that ends within a second of `lastActivityAt`. If several do, or none does, tell the user the match is unconfirmed. Users have reported that the desktop app keeps the mapping as `cliSessionId` in `~/Library/Application Support/Claude/claude-code-sessions/<org>/<user>/<app id>.json` on the computer that runs the app. That file is not documented and not verified here.

## Transcripts (Claude Code)

These facts come from observing Claude Code, not from its documentation. Check them before you rely on them.

- **Location.** Each transcript is a file at `~/.claude/projects/<encoded cwd>/<CLI id>.jsonl`. The encoded cwd is the starting directory with every `/` and `.` replaced by `-`.
- **Ids.** The app id is sometimes the same as the CLI id and sometimes not, and it never appears in the transcript. Do not look up a file by its app id, and do not match files by modification time.
- **Titles.** `{"type":"custom-title","customTitle":...}` records hold the title, and `agent-name` records repeat it. A session that was renamed has several of these records, and the last one is the current title. A fork's transcript starts with records copied from its parent, including the parent's title.
- **One session, several files.** Rewinds and forks write separate files that share the same title and many of the same records.
- **Records.** The conversation is in records whose `type` is `user` or `assistant`. `isMeta: true` marks injected context, such as rules and CLAUDE.md. `isSidechain: true` marks subagent traffic. All other record types are bookkeeping.

## Searching transcripts

- **Folder names start with `-`.** Put `--` before any path argument. Without it, `grep` reads the first path as an option and exits with status 2. Never send stderr to `/dev/null`, because that makes the error look like "no matches".
- **Your own session matches.** The search command contains the phrase, so exclude `$CLAUDE_CODE_SESSION_ID`. Count a match only when it is in the text of a `user` or `assistant` record where `isMeta` is not true. A match can also be a quote that someone pasted from elsewhere, so check which session the discussion actually took place in.
- **Text is JSON-escaped.** Quotes and line breaks are stored as `\"` and `\n`, so search for a short fragment from a single line.
- **Lines can be huge.** Images are stored inline as base64. Use `grep -l`, never a bare `grep` that prints matching lines.

```bash
cd ~/.claude/projects && P='<phrase>'
grep -lF -- "$P" ./*/*.jsonl | grep -vF -- "$CLAUDE_CODE_SESSION_ID" | while read -r f; do
  jq -n -e --arg p "$P" 'any(inputs | select((.type=="user" or .type=="assistant") and (.isMeta|not))
    | .message.content | (if type=="string" then [.] else map(select(.type=="text") | .text) end)[]; contains($p))' -- "$f" >/dev/null \
  && echo "$f $(grep -o '"customTitle":"[^"]*"' -- "$f" | tail -1)"
done
```
