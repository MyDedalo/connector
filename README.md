# A connector for MyDedalo: not usable yet

> **Connectors made by others cannot run in MyDedalo yet.** This repository shows the frame we propose. It is a draft: it is not decided, and it may
> change. Nothing you build from it can be installed today, so please do not hand one in yet. Today you can build
> [a module](https://github.com/MyDedalo/module) or [a theme](https://github.com/MyDedalo/theme).

A connector brings data from another service into a person's MyDedalo. It only adds: it can never read what is there.

## How to get your data in today

- **A file.** MyDedalo reads bank files, workout files, Apple Health, Markdown notes and its own format: **Add data** in the app.
- **A calendar link**, a phone, or the services that **Add data** shows.
- **Your AI.** If it can read a service, it can add what it finds, once you allow it to add that type.

## The idea

A connector would be a description, not a program. It says which address to ask, and which field of the answer goes where. MyDedalo does the asking. So a
connector could not do anything that is not written in it, and everybody could read it in a minute.

| File | What it holds |
|---|---|
| `mydedalo.json` | What it is, what it adds (`access`), what one needs (`needs`), and what it sends to whom (`sends_out`) |
| `connector.json` | The draft: the only hosts it may ask, how to sign in, how often, what to ask, and which field goes where |
| `example/answer.json` | An answer of the service, with made-up data |
| `example/expected.json` | What should come out of it. A check could compare the two without any account |

`api.example.com` is not a real service. The example shows the shape only.

## What you can do now

- Tell us which service you miss, and whether it has a public interface: [open an issue](https://github.com/MyDedalo/connector/issues/new/choose).
- Tell us what in `connector.json` would not fit your service.

`python3 check.py` checks `mydedalo.json`, as for every add-on. It does not look into `connector.json`, because nothing is decided there.

If you want to work on the draft in a repository of your own:

You need a free GitHub account.

1. At the top of this page choose **Use this template**, then **Create a new repository**.
2. Give it a name, choose **Public**, and create it.

You can do this as often as you like: one repository for each add-on.

**If you use Fork instead**, that works too, but GitHub allows only one fork for each account, and it switches two things off in
a fork. Turn them on: **Actions**, then the button that enables workflows; and **Settings**, **General**, **Features**, then
**Issues**, so that people can report problems.

## What we would look at in a safety check

- The hosts belong to the service it names, and it asks for nothing but what it brings in.
- What it says it needs and sends out is all of it.
- The fields go to the right place, with the right units and time zones.
- The service allows it.

## Licence

MIT, see [LICENSE](LICENSE): everybody may use and change it, also what you make from it. You may choose another licence for your own work.
Then change `licence` in `mydedalo.json`, add its text, and keep our notice for the parts that came from here.
