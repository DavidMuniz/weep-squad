# Weep Squad

Teams of **Mochis** people share for [Weep](https://weep-one.vercel.app/), ready to import. A Mochi is
a small agent that works for you on its own: a morning brief, a look at your pull requests, a fix for
a failing build. A team is a few of them with a lead that sends the right one and writes you one
report.

## Import a team

- **Windows and Linux:** in the Weep window, **Notch › Your Mochis › Weep Squad › See the teams**,
  then **Import** on a team. You can also paste the link of any file here in **Import**.
- **Mac:** **Mochis › Hire a Mochi › Community**.

Weep shows each Mochi first: what it does, when it runs, whether it may change files in a
repository, and all of its instructions. Imported Mochis arrive **off** and never autonomous: nothing
is posted, pushed or closed without your click. A code Mochi works on the repository you pick.

## Share yours

1. In Weep, export your team: **Export the … team…** on the team (Windows, Linux), or right-click a
   Mochi › **Export the team** (Mac). You get a `.mochis.json` file with no repository path and no key
   in it.
2. Fork this repository and put the file in `mochis/`, named like `my-team.mochis.json` (lowercase,
   dashes).
3. Add it to [`mochis/index.json`](mochis/index.json): its `file`, a `name`, a `description` (`en`,
   and any other language you like, such as `pt-BR` or `fr`), your GitHub `author` name and a few
   `tags`.
4. Run `python3 scripts/check.py --write` (it fills the count and the faces), then
   `python3 scripts/check.py` (the same check runs on your pull request), and open a pull request.

## The rules

- No secret, token or key, and no path from your computer: the check refuses them.
- No repository: the person who imports a code Mochi picks theirs.
- Nothing autonomous: shared Mochis always ask first.
- 1 to 12 Mochis per file, instructions of 20 to 8000 characters.
- A Mochi's instructions are read by an AI model: write what it should do, plainly. A file that tries
  to make a Mochi do something its name and description don't say is refused, and so is anything
  meant to collect someone's data or reach a service the description doesn't name.
- Every pull request is read by a person before it is merged. Weep reads the teams from this
  repository's `main` branch, so what is merged here reaches everyone's Weep.

## License

Everything here is released under [CC0 1.0](LICENSE), in the public domain: anyone can import, change
and share these teams, Weep included, with no credit required. By opening a pull request, you agree
to release what you send under CC0 too.
