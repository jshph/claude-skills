# Claude Code Skills

Custom skills (slash commands) for [Claude Code](https://docs.anthropic.com/en/docs/claude-code).

## Usage

Copy any `.md` file into `~/.claude/commands/` to make it available as a slash command in Claude Code.

```bash
# Example: install the sync-x-to-bsky skill
cp sync-x-to-bsky.md ~/.claude/commands/
```

Then invoke with `/sync-x-to-bsky` in Claude Code.

## Skills

### `/sync-x-to-bsky`

Syncs your X (Twitter) following list to Bluesky. Extracts all accounts you follow on X via browser automation, matches them against Bluesky's public API using strict handle matching, and bulk-follows new matches via the AT Protocol.

**Requires:** [Claude in Chrome](https://claude.ai/chrome) extension, Node.js, logged into both X and Bluesky in Chrome.

**How it works:**
1. Auto-scrolls your X following page to extract all handles
2. Searches Bluesky's public API for exact handle matches
3. Filters out accounts you already follow on Bluesky
4. Follows all new matches via `com.atproto.repo.createRecord`
