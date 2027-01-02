# AI Video Lab

[![English](https://img.shields.io/badge/English-1B5E20?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-9e9e9e?style=flat-square)](README.zh-CN.md)

**Film-making with coding agents, extending into UI/UX design**. **Research**: sixteen published pieces so far; rebuilding and comparing have not started.

<p align="center">
  <a href="https://zeeekrom.github.io/ai-video-showcase/film/"><img src="film/preview.jpg" width="720" alt="Cover of The Bird Always Sings: one orange bird with open eyes in a row of crying black birds"></a><br>
  <b><a href="https://zeeekrom.github.io/ai-video-showcase/film/">▶ Watch The Bird Always Sings</a></b> · 6:22 · music only, lyrics on screen in English and Chinese<br>
  Every bird in the music box sings the same song. One would rather sing its own.
</p>

| | |
|---|---|
| **Problem** | A project has to be understood fast by people who will not read its documents, and a hand-made film takes days. Video-generation models still struggle to draw clear, correct on-screen text, and these films are mostly text, interfaces and numbers, where one wrong digit is a false claim. |
| **What I built** | Films written as code by coding agents and drawn frame by frame by a renderer, with no video-generation model: six project films, five films about technology studies, three weekly news briefs, an introduction film and a music film so far, plus a survey of 40 open tools. |
| **Key choice** | Code instead of a video-generation model, because the text and numbers on screen must be exact; the price is that a project film needs real material to show, such as a working interface or real data. Nothing is published without a person's approval. |
| **Results** | Nine pieces finished between 3 and 22 Nov 2026: six project films (16 minutes in all) and three news briefs (5 minutes), lengths measured on the finished files. A 37-second introduction film followed on 20 December. On 1 January 2027 five films about technology studies were published (8 min 25 s in all), and the LifeOps Atlas film was replaced by a new 1 min 34 s cut; a music film of 6 min 22 s followed. A separate checking session found 31 problems in two of the briefs before publication, all fixed (counted from the check records). |
| **What went wrong, and limits** | Three problems passed every automatic check and were noticed only by a person watching the film. Limits: one person on one machine, no outside viewer has judged any film, only the code route was tested (no comparison with a video-generation model), and the checking agent comes from the same model family as the writer. |
| **Tools** | Claude Code · Playwright · Kokoro (speech synthesis) · faster-whisper (speech recognition) · FFmpeg |

<a href="images/poster.en.jpg"><img src="images/poster.en.jpg" width="300" alt="One-page poster"></a>

**One-page poster** · [中文](images/poster.zh.jpg)

> [!IMPORTANT]
> **Want the full project materials?** Design notes, diagrams, data and selected code. If you have my résumé, click “Project notes” in it to read them; or leave your email and I'll open them for you.
>
> [![Ask for the materials](https://img.shields.io/badge/Ask%20for%20the%20materials-f0b44c?style=for-the-badge)](https://invite.evanh.dev/request/) [![Already have access? Sign in →](https://img.shields.io/badge/Already%20have%20access%3F%20Sign%20in%20%E2%86%92-2d5aa0?style=for-the-badge)](https://invite.evanh.dev/t4/)

## Abstract

Most "AI video" is made by a model that generates the picture. This study looks at another route: a coding agent writes the film as code, and a renderer draws every frame. The difference matters when what is on screen has to be exact. Two recent benchmarks of video generation models report that legible, accurate on-screen text is still difficult for them [1, 2], and project films are largely made of text, interfaces, data and real evidence, where one wrong digit is a wrong claim.

**The purpose of this project is to find out what the code route can and cannot do today**, by surveying the field and by making real films. It is one of a series of technology studies that use a tool, take it apart, rebuild a small part and compare.

**The project is in progress.** Between 3 and 22 November 2026, nine pieces were finished: six project films (16 minutes in total) and three issues of a weekly news brief (5 minutes). A 37-second introduction film followed on 20 December, and five films about technology studies (8 min 25 s in total) on 1 January 2027; then came a music film of 6 min 22 s, The Bird Always Sings. Forty open repositories were surveyed and re-checked on 29 November. The films were written by agents and directed and signed off by one person. Rebuilding and comparing have not started.

**Keywords:** AI video, coding agents, code-rendered film, motion graphics, text-to-speech, fact checking, human sign-off

![Two routes to AI video](images/routes.en.svg)

| Contents | |
|---|---|
| [1 Introduction](#1-introduction) | Background, problem, objectives |
| [2 What this gives an organisation](#2-what-this-gives-an-organisation) | In plain words |
| [3 Survey](#3-survey) | Forty open tools, licences, how fast they change |
| [4 The films](#4-the-films) | What was made, for whom, and where to see it |
| [5 Evaluation](#5-evaluation) | Checks and cost |
| [6 Findings](#6-findings) · [7 Limitations](#7-limitations) | What failed, what is not shown |

## 1 Introduction

### 1.1 Background

A project has to be understood quickly by people who will not read its documentation: a manager, a recruiter, a customer, a reviewer. A short film does that, but making one by hand takes days and specialist software. Coding agents can now write films as code, and a large collection of open skills, templates and style libraries has grown around them.

### 1.2 Problem statement

1. **Making a film is now easy; making a correct one is not.** Given one sentence, agents tend towards the same look: centred titles, gradients, everything fading in.
2. **The tools change faster than anyone can review them.** A choice made from last month's list may already be out of date.
3. **A film makes claims.** Each number, name and interface shown must be true, and the agent that writes the film should not be the only one to check it.
4. **An agent does not watch or hear the result as a viewer does.** Something can pass every automatic check and still fail for the person watching.

### 1.3 Objectives

**Project objective.** Find out, with evidence, when a coding agent can make a film that a person is willing to sign, and where a person is still needed.

| | Objective | How it is measured | Result so far |
|---|---|---|---|
| O1 | Map the open tools | Repositories surveyed and re-checked | 40, snapshot of 29 November — **met** |
| O2 | Make real films from real projects | Finished pieces | Six project films, five films about technology studies, three news briefs, one introduction film, one music film — **met** |
| O3 | Claims that can be traced | Pieces that keep a file of sources | Seven of the nine November pieces — **partly met** |
| O4 | Independent checking of the content | Pieces checked by a separate session | Two news briefs — **partly met** |
| O5 | Measure the cost | Calls and tokens per piece | Seven of the nine November pieces, writing session only — **partly met** |
| O6 | Take apart, rebuild and compare | Small rebuilt parts; the same brief on both routes | **Not started** |

## 2 What this gives an organisation

| A question an organisation would ask | What this study shows | Evidence |
|---|---|---|
| Can AI make a film about our product or project? | Yes, if there is real material to show: a working interface, real data, real recordings | [4](#4-the-films) |
| Will what is on screen be right? | It takes work: each claim has to be traced to a source, then checked by a session other than the writer. So far only two news briefs went through both | [5.1](#51-checks) |
| Can we change it later? | Yes. Because the film is code, one line or one figure can be changed and the film rendered again | — |
| What does one cost? | Money was not measured; model usage per piece was | [5.2](#52-cost) |
| Who is responsible? | A person. Nothing is published without their approval | — |

What this does **not** show: audience response, watch time or return on investment. None of these were measured.

## 3 Survey

Forty tools, templates and catalogues were recorded in early November and checked again through the GitHub API on 29 November 2026. Example projects and single-film repositories were left out. The full list, without ranking or recommendation, is in [survey/tools.md](survey/tools.md).

| Group | Repositories | What it is |
|---|---|---|
| Whole-film templates | 9 | A finished film with blanks to fill, or blocks to build one from |
| Style libraries and motion skills | 11 | Ways to draw and move things, chosen per film |
| Production workflows | 11 | Rules and steps for making a film end to end |
| Project-to-video tools | 7 | Read a codebase or a product and make a film about it |
| Catalogues | 2 | Lists of other people's films and skills |

**Licences.** 25 are MIT, 6 Apache-2.0, 2 AGPL-3.0 and 4 have no licence file. The other 3 are a noncommercial licence, a public-domain list, and a library that licenses its code, its documents and its films differently. A permissive code licence does not cover the fonts, voices, sound samples, photographs or brand names inside a film.

**Change.** In the 22 to 26 days between the two checks, the median star count of the 37 repositories with an earlier figure rose by 32%, and five of them doubled. Two changed name or owner. Twenty of the forty received a push in November. One catalogue grew from 409 to 570 repositories, and one gallery of agent-made films from 123 to 180 [3].

## 4 The films

| Film | Length | Made for | Form |
|---|---|---|---|
| [LifeOps Atlas](https://zeeekrom.github.io/lifeops-atlas-showcase/video/) | 1:34 | General viewers | Product film on the real interface, no narration |
| [AgriSentry](https://zeeekrom.github.io/agrisentry/film/) | 2:37 | Farmers and farm managers | Narrated concept film |
| [Rivulet LocalOps](https://zeeekrom.github.io/rivulet-localops/film/) | 3:43 | Councils and public services | Narrated walkthrough of one request |
| [Payment Reconciliation Engine](https://zeeekrom.github.io/payment-reconciliation-engine/film/) | 3:57 | Engineers and technical managers | Engineering investigation on real recordings |
| [Little Red: Sequel](https://zeeekrom.github.io/little-red-sequel/film/) | 3:15 | Game and design audiences | Pixel-style project introduction |
| [Cyber Finance City](https://zeeekrom.github.io/cyber-finance-city/film/) | 1:24 | Training, simulation and AI application teams | Hologram-style system scan |
| [AI Mini Lab](https://zeeekrom.github.io/ai-mini-lab/film/) | 0:47 | Non-technical viewers | Narrated short on what the lab does |
| [Hardware AI Reverse](https://zeeekrom.github.io/ar-glasses-ai-reverse-showcase/film/) | 1:38 | Non-technical viewers | Narrated short on what is added to everyday glasses, earphones and a band |
| [AgentOps & DevOps Lab](https://zeeekrom.github.io/agentops-devops-lab-showcase/film/) | 1:40 | Non-technical viewers | Narrated short following one AI-made job through its checks |
| [Personal Memory & Intelligence Loop](https://zeeekrom.github.io/personal-memory-radar-showcase/film/) | 1:27 | Non-technical viewers | Narrated short on a daily brief |
| [Personal Memory & Intelligence Loop, technical walkthrough](https://zeeekrom.github.io/personal-memory-radar-showcase/walkthrough/) | 2:53 | Engineers | Narrated, one record followed line by line |
| [Introduction film](https://zeeekrom.github.io/Zeeekrom/film/) | 0:37 | People hiring, and anyone new to my work | Animated short, music and sound effects only |
| [The Bird Always Sings](https://zeeekrom.github.io/ai-video-showcase/film/) | 6:22 | General viewers | Music film, the story of one small bird; no voice, the lyrics are on screen |
| Tasmania Student Notes weekly brief, three issues (on the [LinkedIn Page](https://www.linkedin.com/company/144045910/)) | 1:13, 1:46, 2:07 | Students in Tasmania, Australia | News-package brief with an AI voice |

No video-generation model was used. The introduction film moves AI-generated illustrations with code; the pictures and music of The Bird Always Sings are made entirely by code; the other films use the projects' own interfaces, recordings and data where these exist, with drawn scenes, diagrams and stock photographs for the rest. Concept work and synthetic data are labelled in the film or on its page. All six project pages answered when checked on 29 November 2026, and the five technology-study films played when checked on 1 January 2027. The weekly brief is posted by its editor, by hand, after review.

**Not on this page.** A four-minute narrated overview of sixteen projects, finished on 20 December, is in the full project materials (“Project notes” on my résumé), or [ask me for it](https://invite.evanh.dev/request/).

## 5 Evaluation

### 5.1 Checks

| Check | Result |
|---|---|
| Speech recognition on the narration | AgriSentry: 97% of 349 words matched. Rivulet: 27 of 27 lines passed |
| Loudness of the nine finished files, measured on 29 November | −14.0 to −16.0 LUFS |
| Independent check, news brief 2 | 9 problems in the text, corrected before publication |
| Independent check, news brief 3 | 7 problems in the text and its source notes, and 15 in the finished film (1 high, 4 medium, 10 low), corrected before publication |
| November pieces that keep a file of sources | 7 of 9 |
| Listening | No outside audience; the maker watched the films |

The independent checker was a separate agent session that read the sources itself. It used the same model family as the writer, so it is a second look and not a second opinion.

### 5.2 Cost

Nine pieces of work from the writing session, seven of them finished pieces that are published, one a first version and one a film that was dropped. Later revisions and helper agents are not counted, and the time windows were set by hand from message times.

| | Range per piece |
|---|---|
| Model calls | 109–225 |
| Output tokens | 0.17–0.32 million |
| Cached context re-read | 46–118 million |

Across the whole session, 98.8% of input tokens were earlier context read back from cache. Cost follows how much conversation is carried into each call more than how long the film is.

## 6 Findings

1. **Start with the viewer.**
2. **A style without its kind of evidence is decoration.**
3. **Checks miss what a person notices.** Three problems that had passed the checks were found by the person watching.
4. **A separate checker finds what the writer does not.** 31 problems were found in two news briefs and their source notes before publication.
5. **Tool lists expire in weeks.** Check again before starting.

## 7 Limitations

- **Small and one-sided.** One person, one machine, sixteen published pieces, all that person's own projects, publication or creative work. Nobody outside was asked to judge them.
- **Only one route was tested.** The comparison with a video-generation model has not been made, so nothing here shows that one route is better.
- **The survey is not a benchmark.** It was done from repository pages and galleries. Most sample films were not watched in full, and star counts measure attention only.
- **Quality was judged by the maker.** The agent does not hear or watch the film as a viewer does, and the voices are synthetic.
- **The checker is not independent of the model** (5.1). The project films, the films about technology studies, the music film and brief 1 were not checked this way.
- **Cost is a partial picture.** Helper agents, the research and the maker's own time are outside the figures.

## References

1. Guo et al., [T2VTextBench: A Human Evaluation Benchmark for Textual Control in Video Generation Models](https://arxiv.org/abs/2505.04946), 2025. Ten systems; the abstract reports that most struggle to generate legible, consistent text.
2. [VTR-Bench: A Systematic Benchmark for Evaluating Visual Text Rendering in Video Generation](https://arxiv.org/abs/2610.01499), 2026. Eleven models; the abstract reports widespread difficulties in rendering scene text accurately.
3. [Awesome Claude video skills](https://github.com/zhuyansen/awesome-claude-video-skills) and [motion-graphics.org](https://motion-graphics.org/); counts as shown on 29 November 2026. Earlier counts are from the project's own notes.

References 1 and 2 were read as abstracts.

## Access, status and terms

Film source, prompts, templates and working records are not published here; a walkthrough of how a film was made is available on request. [Message me on LinkedIn](https://www.linkedin.com/in/evan-h-165976301/) or email [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com).

In active development. An independent portfolio project, not affiliated with or endorsed by any vendor or project named here.

© 2026–2027 AI Video Lab. All rights reserved; see [LICENSE](LICENSE). Without written permission, nothing in this repository may be copied, republished or adapted, and the project's work and design may not be rebuilt, whether by hand, with automated tools or with AI cloning tools. The content may not be scraped, bulk-downloaded or used to train or evaluate AI models. Third-party material keeps its own licence. Sharing links is welcome. The terms were drafted with AI assistance and have not been reviewed by a lawyer.
