<p align="center">
  <img src="assets/header.svg" alt="Start at P0. Build the system. A stack of five layers, the lowest one orange." width="100%">
</p>

<p align="center">
  <a href="https://sysp0.com">sysp0.com</a> &nbsp;·&nbsp;
  <a href="https://sysp0.com/fa">فارسی</a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/syspo/">LinkedIn</a> &nbsp;·&nbsp;
  <a href="https://x.com/sysp0">X</a>
</p>

I'm Reza, an engineer working on software, data and AI. *sysp0* is short for system, point zero.

In 2021 my job was testing routers by hand, one after another. Somewhere along the way I asked why a program wasn't doing it. I have been building answers to that question ever since: first with code, then with servers and data, and now with AI.

What I want at the end is always the same: something that works, helps someone, and didn't exist yesterday.

## What I'm building now

Two things: data infrastructure for AI agents, and a tool of my own that anyone can use.

**[Ganjnameh](https://github.com/sysp0/ganjnameh)** is a second brain you talk to: it keeps your notes and answers from them. I had more than a hundred notes, and none of them could tell me whether it was still true. So I built something that can.

You tell it something once, in Telegram or on your laptop. When you ask two months later, it answers with what still holds, and why. Your notes are plain files on your own machine, and a small, cheap model is enough to run it. You can talk to it in English, but for now it writes its pages in Persian.

See [what it can do](https://sysp0.com/skills), or [look inside an example brain](https://github.com/sysp0/ganjnameh-example).

## How I got here

Each layer began with a question the last one left open.

<table>
  <tr>
    <td valign="top" nowrap><b>P0</b><br>Network<br><sub>2021</sub></td>
    <td valign="top"><b>How do machines talk to each other?</b><br>I learned it by testing routers and switches by hand, and by writing it down for the rest of the team.<br><sub>Routing · Switching · Cisco · Linux</sub></td>
  </tr>
  <tr>
    <td valign="top" nowrap><b>P1</b><br>Backend<br><sub>2022 – 2023</sub></td>
    <td valign="top"><b>Why doesn't this test run itself?</b><br>I wrote it so that it could. Then I built the backend of a test platform, and tests started from a web page instead of somebody's terminal.<br><sub>Python · Django · Celery · RabbitMQ</sub></td>
  </tr>
  <tr>
    <td valign="top" nowrap><b>P2</b><br>DevOps<br><sub>2023 – 2025</sub></td>
    <td valign="top"><b>Who keeps it running?</b><br>Writing it was half the job. The other half was shipping it, looking after it, and fixing it myself when it broke. Running the tests in parallel took a typical run from about 30 minutes to about 10, even with a limited number of test devices.<br><sub>Docker · GitLab CI/CD · Jenkins · MinIO</sub></td>
  </tr>
  <tr>
    <td valign="top" nowrap><b>P3</b><br>Data<br><sub>2025 – 2026</sub></td>
    <td valign="top"><b>What is the data inside saying?</b><br>To answer that, the data needed a system of its own: one platform for more than ten sources, where you can trace any number back to where it came from.<br><sub>Kafka · Debezium · Flink · Doris · Iceberg · dbt</sub></td>
  </tr>
  <tr>
    <td valign="top" nowrap><b>P4</b><br>AI<br><sub>2026 – now</sub></td>
    <td valign="top"><b>What can a system do once it understands what it reads?</b><br><a href="https://sysp0.com/lab/support-intelligence">One pipeline</a> reads support tickets every 30 minutes and turns them into data a team can analyze. <a href="https://sysp0.com/lab/hotel-review-digest">Another</a> reads hundreds of hotel reviews and sums up what guests liked and what they didn't. I'm still in the middle of this layer.<br><sub>LangChain · Langfuse · Airflow · FastAPI</sub></td>
  </tr>
  <tr>
    <td valign="top" nowrap><b>P5</b></td>
    <td valign="top">I don't know yet. There is always another P0.</td>
  </tr>
</table>

[The longer story, layer by layer](https://sysp0.com/sys/me)

## How I work

Before I build a feature I want to know why it should exist: for the person using it, for the business, and for the system it goes into.

These days AI agents write a good part of the code. My part is to define the problem, write the specification and decide whether the result is right. I wrote about that in [What is a software factory?](https://sysp0.com/log/software-factory)

## Other repositories

- [Clinic_DataPlatform](https://github.com/sysp0/Clinic_DataPlatform) puts a clinic's data on a dashboard. Airflow loads it every hour, Pandera checks it and Superset shows it.
- [devops_learning](https://github.com/sysp0/devops_learning) is my notebook in Persian: what the Linux kernel does before a container can run, and Ansible step by step.
- [sysp0.com](https://github.com/sysp0/sysp0.com) is the code of my site, in English and Persian.

Working on data or AI agents too? [Write to me](mailto:syspo8@gmail.com).
