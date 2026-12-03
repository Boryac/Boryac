<div lang="en">
<p align="right">
  <img align="left" src="./assets/hero-identity.svg" alt="Boryac" width="180">
  <small><strong>English</strong> · <a href="./README.zh-CN.md">简体中文</a></small>
  <br clear="all">
</p>

<p><img src="./assets/hero-motto.svg" alt="Retrieval systems and product software." width="380" height="24"></p>

<p>I build retrieval systems and the product software around them. Recent work includes a support answer engine built on 14,000 tickets from Meituan Vacation and Xianyu. On an 800-case offline set it reached 92.4% accuracy, against 78.1% for keyword search. It handled 75% of inbound questions in its first six weeks and cut manual review from 40 cases a day to 12.</p>

<p><strong>YiKang</strong> is a family health triage system with one FastAPI backend behind a Windows client and a WeChat Mini Program. It starts in 1.69 s, ships as a 114 MB installer, and has 479 tests. <strong>AutoBookForge</strong> turns plain TXT into EPUB3, MOBI and AZW3 with rule-based parsing and correction, and runs without an LLM by default.</p>

<p><a href="https://boryac.me">Website</a> | <a href="https://github.com/Boryac">GitHub</a> | <a href="https://github.com/Boryac?tab=repositories">All projects</a> | <a href="#data-notes">Data notes</a></p>

<img src="./assets/overview-heading.svg" alt="Overview" width="100%" height="64">

<img src="./assets/github-overview.svg" alt="92.4% retrieval accuracy on an 800-case set. 11 public repositories, 0 stars, 0 forks, 121 commits. Repository mix and contributions." width="100%">

<img src="./assets/repositories-heading.svg" alt="Repositories" width="100%" height="64">

<table width="100%">
<tr>
<td valign="top"><strong><a href="https://github.com/Boryac/autobookforge">autobookforge</a></strong> <sub>★ 0</sub><br>A rule-driven ebook engine: encoding detection, chapter parsing, dual correction, EPUB3/MOBI/AZW3 output. No LLM required by default.</td>
<td align="right" valign="top"><sub>2026&#8209;10&#8209;29</sub></td>
</tr>
<tr>
<td valign="top"><strong><a href="https://github.com/Boryac/boryac-me">boryac-me</a></strong> <sub>★ 0</sub><br>The build pipeline behind boryac.me. One command runs plates → build → assets → fonts → perf, with byte-identical output.</td>
<td align="right" valign="top"><sub>2026&#8209;11&#8209;04</sub></td>
</tr>
<tr>
<td valign="top"><strong><a href="https://github.com/Boryac/cognitivecomputing-firm">cognitivecomputing-firm</a></strong> <sub>★ 0</sub><br>A company-shaped multi-role agent workflow with G0-G11 gates and a Red Team veto. Auditable and rollback-capable.</td>
<td align="right" valign="top"><sub>2026&#8209;10&#8209;29</sub></td>
</tr>
<tr>
<td valign="top"><strong><a href="https://github.com/Boryac/dsh-job-copilot-codex-pack">dsh-job-copilot-codex-pack</a></strong> <sub>★ 0</sub><br>A DSH desktop job-fit plugin. Resume, JD and company name in; an evidence-traced match report out.</td>
<td align="right" valign="top"><sub>2026&#8209;11&#8209;05</sub></td>
</tr>
</table>

<img src="./assets/signals-heading.svg" alt="Signals" width="100%" height="64">

<p>
<img src="https://img.shields.io/badge/14k-support%20tickets-404040?style=flat-square&amp;labelColor=171717" alt="14k support tickets">
<img src="https://img.shields.io/badge/479-tests-525252?style=flat-square&amp;labelColor=171717" alt="479 tests">
<img src="https://img.shields.io/badge/1.69s-cold%20start-737373?style=flat-square&amp;labelColor=171717" alt="1.69s cold start">
<img src="https://img.shields.io/badge/0-LLM%20calls-a3a3a3?style=flat-square&amp;labelColor=171717" alt="0 LLM calls">
</p>

</div>

## Data notes

The 92.4% figure is the offline retrieval accuracy reported by the support-answer system on an 800-case set; 78.1% is its keyword baseline. GitHub figures were read from the GitHub API on 3 Dec 2026. The 11 public repositories include 4 forks. Commit counts are the sum of default-branch histories across the seven non-fork public repositories. Private repositories are excluded.

Earlier work in merchant research, content operations and GTM packaging is archived at [boryac.me](https://boryac.me).

<sub>© 2026 Boryac · BORV</sub>
