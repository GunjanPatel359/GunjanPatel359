<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=180&color=0:0D0A14,45:2E1065,100:7C3AED&text=gunjan%40dev-machine&fontSize=40&fontColor=E9D5FF&fontAlignY=38&desc=i%20make%20small%20sharp%20tools%20and%20then%20live%20inside%20them&descSize=15&descColor=C4B5FD&descAlignY=62" width="100%" alt="gunjan@dev-machine" />

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=16&duration=3000&pause=1000&color=A78BFA&center=true&vCenter=true&width=860&height=44&lines=%24+burrow-g+%23+where+did+my+claude+session+go%3F;%24+dsh-tool-index+%23+stop+paying+for+schemas+i+never+call;%24+observe+%23+logs+in+one+end%2C+clickhouse+out+the+other" alt="terminal" />

<p><img src="https://img.shields.io/badge/weapon-go-1E1035?style=for-the-badge&labelColor=0D0A14" /> <img src="https://img.shields.io/badge/protocol-mcp_%C2%B7_oauth-2E1065?style=for-the-badge&labelColor=0D0A14" /> <img src="https://img.shields.io/badge/habitat-terminal_%C2%B7_cloud-4C1D95?style=for-the-badge&labelColor=0D0A14" /> <img src="https://img.shields.io/badge/obsession-ai_agent_tooling-7C3AED?style=for-the-badge&labelColor=0D0A14" /></p>

</div>

---

### ● sessions

> Everything here started as something that annoyed me at 1am.
> I don't build frameworks. I build the one small thing that was missing, and then I use it every day.

<br/>

**`0x01`** &nbsp; **[burrow-G](https://github.com/GunjanPatel359/burrow-G)** &nbsp; [![burrow-g](https://img.shields.io/npm/v/burrow-g?style=flat&color=7C3AED&labelColor=0D0A14&label=npm%20i%20burrow-g)](https://www.npmjs.com/package/burrow-g)

Every AI coding session you've ever started, in one list. Claude Code, Codex, OpenCode, Copilot CLI, Qoder, Freebuff. Hit enter and you're back inside it, in the right folder — or hand it to a different agent mid-thought.

<img src="assets/tags-burrow.svg" width="210" height="30" alt="go · bubble tea · sqlite" />

<br/>

**`0x02`** &nbsp; **[dsh-tool-index](https://github.com/GunjanPatel359/dsh-tool-index)** &nbsp; [![dsh-tool-index](https://img.shields.io/npm/v/dsh-tool-index?style=flat&color=7C3AED&labelColor=0D0A14&label=npm%20i%20dsh-tool-index)](https://www.npmjs.com/package/dsh-tool-index)

MCP tools cost you tokens before you call a single one — every schema sits in the prompt all day. This sends a tiny index instead, and fetches the real schema only when the model actually reaches for it.

<img src="assets/tags-dsh.svg" width="203" height="30" alt="mcp · node · benchmarks" />

<br/>

**`0x03`** &nbsp; **[observe](https://github.com/GunjanPatel359/observe)** &nbsp; [![observe](https://img.shields.io/badge/go%20install-observe-7C3AED?style=flat&labelColor=0D0A14)](https://github.com/GunjanPatel359/observe)

Logs go in over raw TCP/UDP, land in NATS JetStream, and come out batched in ClickHouse. Built mostly to find out how far Go concurrency goes before it bites back.

<img src="assets/tags-observe.svg" width="265" height="30" alt="go · nats jetstream · clickhouse" />

<br/>

<div align="center">
<img src="assets/burrow-g.png" width="94%" alt="burrow-G: agents on the left, sessions on the right" />
</div>

---

<details>
<summary><code>[enter]</code> &nbsp;<b>the bad day that started all this</b></summary>

<br/>

```text
my laptop had been freezing for a week. i ignored it.

then it froze with five claude sessions open.
three came back. two didn't.

they weren't deleted — they were sitting right there on disk.
but every agent hides its sessions in its own folder, in its own
format, and most only show you the ones from the directory you
happen to be standing in. to find a session you have to remember
which agent it was and which folder you were in.

after a crash, those are exactly the two things you've forgotten.

so i spent a weekend making sure it never happened again.
```

</details>

<details>
<summary><code>[enter]</code> &nbsp;<b>how dsh-tool-index actually works</b></summary>

<br/>

```text
before   agent ──── 40+ full json schemas, every single turn ───▶ mcp
                    (you pay for all of them. you call one.)

after    agent ──── compact index: names + one line each ───────▶ mcp
               └─── full schema, only for the tool it wants ────▶

         the tool list never changes shape, so the prompt cache
         stays valid for the whole session. that's the whole trick.
```

</details>

<details>
<summary><code>[enter]</code> &nbsp;<b>things i'll argue about</b></summary>

<br/>

- A tool should do one thing you can say out loud in a sentence.
- Benchmark it or it didn't get faster. A claim without a number is a vibe.
- Read-only by default. Never touch somebody's data to make your feature work.
- The best feature is the one you built because *you* needed it, not because it demoed well.
- If the README needs a diagram to explain the idea, the idea got too big.

</details>

<details>
<summary><code>[enter]</code> &nbsp;<b>currently poking at</b></summary>

<br/>

- Teaching a CI pipeline to review pull requests and open its own fixes
- Code mode — what happens when agents write code instead of calling tools one by one
- Making burrow-G work in more terminals than just mine

</details>

---

<div align="center">

<p><a href="https://github.com/GunjanPatel359?tab=repositories"><img src="https://img.shields.io/badge/b-browse_the_repos-1E1035?style=flat&labelColor=0D0A14" /></a> <a href="https://medium.com/@g.a.patel359"><img src="https://img.shields.io/badge/r-read_what_i_write-2E1065?style=flat&labelColor=0D0A14" /></a> <a href="https://www.npmjs.com/~gunjan359"><img src="https://img.shields.io/badge/i-install_something-4C1D95?style=flat&labelColor=0D0A14" /></a> <a href="https://linkedin.com/in/gunjan-patel-a37a45311"><img src="https://img.shields.io/badge/%2F-say_hi-7C3AED?style=flat&labelColor=0D0A14" /></a> <a href="mailto:g.a.patel359@gmail.com"><img src="https://img.shields.io/badge/q-quit-FF9E64?style=flat&labelColor=0D0A14" /></a></p>

<sub><i>if you've ever lost a session, a tab, or a whole train of thought — i built something for that.</i></sub>

<img src="https://capsule-render.vercel.app/api?type=waving&height=80&color=0:7C3AED,50:2E1065,100:0D0A14&section=footer" width="100%" />

</div>
