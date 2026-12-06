# Why your code-analysis tool is lying to you

**Eleven structural reasons a static reading of a modern codebase reaches a false conclusion.**
Every one below came out of a real tool run against a real, named, public repository. Every one
is a conclusion you could have put in front of a paying client.

I wrote this catalogue after tracing ~80 false findings across four large open-source
repositories (netbox, immich, outline, documenso) back to eleven root causes. One of them turned
970 "dead" files into 16.

---

## The catalogue

| # | What the tool tells you | What is usually true | The tell |
|---|---|---|---|
| 1 | "970 files are dead code" | 16 are | Implausible dead count **and** single-digit test reachability. The repo imports itself through `tsconfig` paths, `package.json` `imports`, or a bundler alias the tool never read. |
| 2 | "These dependencies are missing" | The manifest declares every one | The list contains `@scope/...` names, names with underscores, or packages that obviously work. Scopes, Python import-name ≠ package-name, PEP 735 `[dependency-groups]`, nested manifests. |
| 3 | "You depend on a package called `, section: NavigationSection, icon: <ImportIcon`" | You do not | One absurd entry. A regex matched across newlines and ate a hundred characters of source. Treat it as a signal about the whole run. |
| 4 | "198 route modules are dead" | None are | Filesystem routers (SvelteKit, Remix, Next.js app dir) load by path, not import. But do not blanket-ignore `routes/` — plenty of projects keep ordinary imported handlers there. |
| 5 | "`adapters.py` is the most-imported module" | So is `hooks.py`, on the second run | Ties broken by iterating an unordered collection. **Run anything you intend to quote twice and diff it.** |
| 6 | "There is no test coverage here" | You measured reachability, not coverage | A Rust project at 63% reachability can be better tested than a TS one at 95%. Say "reachable", never "covered". |
| 7 | "77 environment variables are required" | One is | "Has no default" ≠ "is required". `os.environ["X"]` kills the process; `process.env.X` is quietly `undefined` and a feature switches itself off. Different sections of the report. |
| 8 | "36 secrets are committed" | Most are test fixtures, on purpose | Separate fixtures, obvious placeholders (`changeme`, `xxx`), and things that look live. Only the third is a finding — and say you did not validate them. |
| 9 | "Nothing loads this file" | The framework does | Alembic `versions/`, Django `migrations/`, `conftest.py`, `import.meta.glob`. 248 false findings on one repo. Where loading is dynamic (`importlib.import_module(name)`), no static read can know — say so instead of guessing. |
| 10 | "One person wrote all of this file — bus factor" | It is small, stable and finished | Pair ownership with churn and size, and check whether that person still works there. |
| 11 | "High churn means fragile" | It means central | Churn × size tells you *where to look*. It is a bad basis for a claim about quality. |

---

## The habit underneath all eleven

Before any finding goes in a report somebody is paying for:

1. **Reproduce it.** Run it twice. Different answer, no finding.
2. **Check it by hand.** Open the file, read the line. If you have not looked at the code behind
   a finding, it is not your finding — it is your tool's.
3. **Sample it.** Check three findings of each type. If all three are fine, the whole *category*
   comes out of the report, and you have learned something about the tool.

Three checks. About twenty minutes. It is the entire difference between consulting and
forwarding output.

---

## The rest of the method

This table is one chapter of **The Codebase Takeover Kit** — the method for auditing a codebase
you have never seen in a day, written for freelancers quoting on an inherited repository and for
technical due diligence before an acquisition.

The other six chapters: the seven questions every audit actually answers · the hour-by-hour
six-hour procedure with a hard stop · the red-flag catalogue (Blocking / Priced / Noted, each
with a cost and a confirm-in-five-minutes test) · twenty questions for the team · scoping and
pricing the engagement · and the whole method run end to end against a large public repository,
with the real measured numbers — including the findings that got deleted in hour five.

Plus the audit checklist and the report template.

**→ [The Codebase Takeover Kit — $49](https://appenable.gumroad.com/l/takeover-kit)**

---

Related, free: [repo-xray-lite](https://github.com/AlexEnabled/repo-xray-lite) · [sample reports for requests, flask and express](https://github.com/AlexEnabled/repo-xray-samples)

---

## More measured work

Everything here comes out of the same habit: measure it, then say what the measurement does
*not* support.

- **[Which Claude Code token fixes actually save money](https://alexenabled.github.io/claude-code-token-costs/token-savings-measured.html)** —
  fifteen configurations measured one change at a time. `--allowedTools ""` saves exactly zero
  tokens, the narrowing form makes your prompt 1,563 tokens *bigger*, and model choice beat every
  trim by 23x.
- **[The "wasted tokens" number everyone quotes is about 16x too high](https://alexenabled.github.io/claude-code-token-costs/)** —
  34,434 real requests, and why pricing removable tokens at the input rate overstates so badly.
- **[Your headless Claude Code evals are probably not reading CLAUDE.md](https://alexenabled.github.io/claude-code-token-costs/headless-claude-md.html)** —
  a rule obeyed 3/3 one way and 0/3 the other.


## Also measured

Four write-ups, all free, all from runs that are recorded rather than recalled:

- [Where 34,434 real Claude Code requests' tokens actually went](https://alexenabled.github.io/claude-code-token-costs/) — the "wasted tokens" figure everyone quotes is about 16x too high.
- [Which token fixes actually save money](https://alexenabled.github.io/claude-code-token-costs/token-savings-measured.html) — `--allowedTools ""` saves exactly zero; model choice beat every trim by 23x.
- [Your headless evals are probably not reading CLAUDE.md]( https://alexenabled.github.io/claude-code-token-costs/headless-claude-md.html) — a rule obeyed 3/3 injected properly and 0/3 sitting in `CLAUDE.md`.
- [When Claude Code subagents actually pay for themselves](https://alexenabled.github.io/claude-code-token-costs/subagent-economics.html) — splitting the work costs 1.97x as much at 1,668 lines and is 4.3x cheaper at 10,328; on a sparse audit it takes precision from 1.000 to 0.714.

The tools behind them are at [appenable.gumroad.com](https://appenable.gumroad.com).
