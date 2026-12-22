# For an AI that is asked to build a MyDedalo connector here

**It cannot run today.** MyDedalo runs no connector made by others, and `connector.json` is a draft that may change. Say this to the person before anything else.

Then offer what works now:

- Is there a file to download from the service? MyDedalo reads bank files (CSV, Excel), workout files (FIT, GPX, TCX), Apple Health, Markdown and its own format, under **Add data**.
- Can you read the service yourself, and are you connected to their MyDedalo? With their yes you can add entries with `add_records`.

If they still want the draft:

1. Read the service's own documentation. Do not guess addresses, fields, units or limits. If there is no public interface, or its terms forbid this use, say so and stop.
2. Fill in `connector.json` in the shape it has. It is data: add no code. Put made-up data into `example/answer.json` and what should come out into `example/expected.json`.
3. Fill in `mydedalo.json` (keys and tags: `REFERENCE.md`). `access` only has `"add"`. `sends_out` names everything that leaves, and to whom.
4. Run `python3 check.py`. It checks `mydedalo.json` only.

Never put a key, a password or anybody's data into the repository: it is public. Do not hand it in, and do not say that it works.
