# Jordan R. Kelly

Principal Software Engineer. Pennsylvania.
[jordunkelly.github.io](https://jordunkelly.github.io)

For six years I've built software for the Navy, most of it Oracle and PL/SQL, and I still do. The kind that has to work the first time, for people who can't afford for it not to.

The rest of the time I build the things I wish already existed.

Thirteen years in, and the part I still like best is the moment a system stops being an idea and turns into something you can actually install.

## The finance app that never phoned home

Every personal finance app wants your bank password or a Plaid token. I didn't want to hand mine over, so I built the one that doesn't ask.

It reads the transaction alerts your bank already emails you and turns them into a live cash flow forecast, automatic bill detection, and spending analytics. Next.js 15 and Electron sitting on Prisma and SQLite. Mailbox credentials get sealed against the OS keychain, so a copied database file is useless on anybody else's machine. One click installer.

1,862 unit tests across 78 files, plus 23 in the browser and 15 that run against the packaged build, because there is nobody else to catch it.

No server. No telemetry. No account. There's nothing to breach because there's nothing out there.

It made it to v1.0.0 and it never went on sale.

## Jortan Studios

My studio for games, apps and watch faces. Two things on the bench.

**Lift Off.** A Garmin watch face that looks like a 1980s sport watch, with a tiny space game inside. Your steps move the astronaut.

**Hoard: Kanis.** A top down action RPG in pixel art, for PC. Seven scientists went down to survey a planet, and then it went silent. The Warden gets sent down to find out why. It isn't out yet, and the [studio page](https://github.com/JortanStudios) has more.

## Also on the bench

**Agentic tooling.** I build through agents now, not around them. Claude Code and Antigravity, MCP servers, parallel worktrees with collision interlocks so two agents never land on the same file, and verification gates that refuse the release when a check fails. Prompt chaining and structured JSON contracts on the Claude, Grok, OpenAI, and Gemini APIs. Most of it pointed at the unglamorous half of software: release engineering, migrations, the tests nobody wants to write.

**[webworks](https://github.com/Jordunkelly/webworks).** Full stack web applications.

## How I work

I like problems where the constraint is the design. The finance app isn't allowed to phone home, and that one rule decided the storage layer, the auth model, the update channel, and the licensing. Give me a hard limit and I'll build something better inside it than I would have without it.

I read the RFC. I write the test. I ship the installer. Then I use the thing myself until something about it annoys me, and I go fix that. Repeat until it stops annoying me. Honestly, that loop is most of what I know how to do.

The Navy work ran on the same discipline from the other end. Three applications were mine and I was technical lead for three developers. Agile team, work tracked in Azure DevOps Boards, and a deployment model where the release pipeline was mine to build and mine to answer for. Last cycle was 71,000 lines over four months. One major bug on release day, fixed in minutes. That number is the whole job.

None of it stood alone either. Data moved in and out over APIs to other agency systems, so half of an integration is agreeing the contract with somebody else's team and the other half is living with what you agreed.

There was no Git on that stack, which is a funny thing to write on GitHub. The rollback the platform hands you snapshots compiled object text into a table and reverts to that compile, and it is not guaranteed to come back. So the real discipline was my own object snapshots and pre staged backups on every promotion through preprod. You learn to keep the blast radius small.

I make my own art, too. The sprites, the gifs, the video, the whole 8 bit look. That runs through the Grok API and its studio tooling instead of getting farmed out, and going from an idea to a finished asset in an afternoon quietly changes what one person is allowed to attempt.

Enterprise work taught me the discipline. Side projects are where I get to find out what I actually think.

## Tools of the trade

Build: `Oracle 19c` `PL/SQL` `SQL Server` `Databricks` `Java` `Python` `Node.js` `TypeScript` `React` `Next.js 15` `Electron` `Prisma` `SQLite` `Tailwind` `PHP` `Vitest` `Playwright`

Ship: `Azure DevOps` `GitLab` `CI/CD` `Git` `Linux` `Inno Setup` `code signing`

Agents and models: `Claude Code` `Antigravity` `MCP` `Claude API` `Grok API` `OpenAI API` `Gemini`

Assets: `Grok Imagine` for sprites, gifs, and video

## What I'm on right now

Getting Lift Off onto real wrists, and Hoard: Kanis after that.

Working through the AWS Solutions Architect Associate. Thirteen years of building the application side, and I want the same depth on what it runs on.

[Resume](https://jordunkelly.github.io) if you want the long version.
