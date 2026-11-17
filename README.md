# Size & Fit — Agile & Prototyping at Hyper Island

![Size & Fit: Know your size before you buy](assets/cover.png)

> **Know your size before you buy.**
> A six-week group project from *Course 3: Agile & Prototyping*, part of Hyper Island's **Product Management** programme.

**▶ Try the prototype:** [tianxueqin666.github.io/size-fit](https://tianxueqin666.github.io/size-fit/) (opens on your phone, no download)

---

## About me

I'm **Echo (Xueqin Tian)**. I used to be a teacher and worked on education products. I have a master's in Strategic Information Systems Management from Stockholm University, including an exchange in Spain where I studied Data Science. Now I'm moving into product management. This repository is my record of one PM course: what our team built, how we worked, and what I learned along the way.

## The course

**Course 3: Agile & Prototyping** · Hyper Island, Product Management programme · Industry Leader: Molood Ceccarelli · 6 Oct – 19 Nov 2026

The course teaches how product teams work in short cycles: decide what to build, put something in front of users early, and change direction based on what they learn.

**Learning objectives**

- **K4 (knowledge):** Describe core agile methodologies and how they support collaboration in cross-functional product teams.
- **S2 (skill):** Prototype and iteratively refine mid-fidelity concepts using digital wireframing tools within agile workflows, to test ideas against defined goals and measurable outcomes.

**Methods we practised**

| Method | How our team used it |
|---|---|
| Problem framing | Voted on a problem, wrote a problem statement, checked it with desk research and 13 interviews |
| User flows | Two flows: first app usage, and the Size Wizard (from a shared item to a size) |
| User story mapping | Backbone of onboarding, Size Wizard and UI; one row per prototype version, backlog at the bottom |
| Acceptance criteria | Given / When / Then on the first release's stories |
| MVP and slicing | Built only the size-and-fit core; Fitting Room and Styles left for later |
| Scrum | A new Product Owner and Scrum Master each week, objectives every Monday, retro every Friday |
| Iterative prototyping | Hand-drawn wireframes → four clickable versions (15 Oct – 4 Nov) |
| User testing and A/B testing | 7 testers, two onboarding designs, one measurable goal |
| Now / Next / Later | A clear list of what we left out on purpose, and why |

## The project

**Size & Fit** is a mobile app that gives you one fit profile and tells you which size to buy in any online shop.

It was the course's **group project**, built by **Team Datez (Group 3)**: Angelique Sandström, Daniele Pingitore, Hamza Tello, Trevor Biamba and Xueqin (Echo) Tian. Every stage below was shared work.

### Problem

Online shoppers can't tell if clothes will fit. Sizes are not consistent across brands, or even across models within one brand, so people order the wrong size and send it back.

| | |
|---|---|
| **1/3 to 1/2** | of online fashion returns are about size and fit (Zalando, 2025 and 2026) |
| **31.5%** | of fashion order value is sent back by Swedes aged 18–29 (Kustom, *Bakom returerna* 2026) |
| **13 of 13** | people we interviewed had returned clothes because of size or fit |

**Who:** Gen Z and millennials, mostly women, who buy clothes online.
**Product vision:** to help people feel good in their own bodies.

### Timeline

![Six weekly sprints, four versions of the prototype](assets/timeline.png)

| Week | Dates | What happened |
|---|---|---|
| 1 | 5–9 Oct | Chose the problem by vote, wrote the problem statement |
| 2 | 12–16 Oct | Desk research, 13 interviews, product vision, first user flow · **Prototype v1** |
| 3 | 19–23 Oct | Low-fidelity wireframes for both flows |
| 4 | 26–30 Oct | Agreed on one prototyping tool, user testing on 30 Oct · **Prototype v2** |
| 5 | 2–6 Nov | Iterated on the test results, re-tested, updated the user story map · **Prototype v3 and v4** |
| 6 | 9–13 Nov | Prepared submissions and the final presentation |

### Key decisions

The most useful product decisions were often about what *not* to build.

| Decision | Why |
|---|---|
| **MVP = size and fit only.** Fitting Room (virtual wardrobe, resale) and Styles show "Coming soon". | The problem we chose to solve was fit. The rest is valuable but doesn't test our core idea. |
| **One prototyping tool for the whole team** (Claude, after trying Lovable). | Everyone could build and edit the same prototype, test single screens and keep a record of changes. |
| **Short tips on each screen (B), not one long guide (A).** | In testing, most people skipped the long guide. |
| **A clear sign-up confirmation**, chosen from four options for one screen. | A tester said: "I did not even get the confirmation that I successfully signed up." |
| **Tips moved behind a "Why?" button.** | Testers felt "information overload" from too many steps and guiding questions. |
| **Show one size, not second and third matches.** | One clear result is easier to act on. |
| **No import from the photo gallery.** | Gallery photos may not suit the AI body scan. |
| **A 90-second goal for profile setup.** | A trade-off: faster is easier, but more information from users makes the size advice more accurate. |

### Testing and results

**Goal:** a new user finishes the required setup screens alone, with no help, in under 90 seconds.

| | |
|---|---|
| **7** | testers, 30 Oct |
| **2** | onboarding designs (A/B) |
| **5.2 / 10** | difficulty score for profile setup (10 = very difficult) |

**What testers liked:** the guided onboarding, entering their body shape, measuring from a photo, the minimalist UI.
**What confused them:** no clear sign-up confirmation, unclear which steps were optional, too much text.
**What we changed in v3:** a greeting by name confirms sign-up, tips behind a "Why?" button, swipeable body shape cards, a warmer and shorter tone of voice.

### Tools

FigJam (workspace, minutes, story map) · Trello (backlog) · Lovable and Claude (AI prototyping) · GitHub Pages (live demo) · PowerPoint (final pitch)

## What's in this repository

| Folder | Contents |
|---|---|
| [`01-problem-and-research`](01-problem-and-research) | Concept brief, desk research, interview findings, problem statement, product vision |
| [`02-user-flows-and-wireframes`](02-user-flows-and-wireframes) | Two user flows and the first wireframes |
| [`03-story-map-and-backlog`](03-story-map-and-backlog) | User story map, what we left out, later backlog |
| [`04-prototype`](04-prototype) | Clickable HTML prototypes, v1 to v4.1 |
| [`05-testing`](05-testing) | Test setup, A/B test, feedback and the changes it led to |
| [`06-final-presentation`](06-final-presentation) | Final group presentation (PDF) |
| [`team`](team) | Team agreement, "Are we an agile team?", weekly retros |
| [`reports/group`](reports/group) | Weekly group reports, weeks 1–5 |
| [`reports/individual`](reports/individual) | My weekly reports (weeks 1–6) and final individual report |

## My part

I helped shape both what we built and how we worked together:

- **Wireframes:** finalised the Size Wizard wireframe together with two teammates in week 3.
- **User testing:** ran tests together with the team and turned the results into changes.
- **Product ideas:** in week 5 I made my own version of the app, arguing for a warmer, more conversational tone. Several of its ideas went into v3: the slogan "Know your size before you buy.", the line "A few basics first", and screens that greet the user by name.
- **Scrum Master in week 5:** facilitated our feature discussion and the Friday retro.
- **Group report:** wrote the week 5 group report (we took turns).
- **Demo:** put our HTML prototype on GitHub Pages, so the audience could scan a QR code and try it without downloading anything.

## What I learned

- **A PM's job is to decide what to build and what to remove.** In our team that decision was never one person's: it came from the whole team, like keeping the MVP to size and fit. The real skill is bringing different people to one clear decision, including a clear "no".
- **AI made high fidelity cheap, not right** (a lesson from the course that our project proved). We could build polished screens in minutes. What made them better was testing them with people.
- **Next time I would write acceptance criteria with every story from the start**, so the whole team shares the same idea of "done" from the first sprint.
- **And I would test in smaller, measurable steps:** one clear goal per iteration, and a short review with people outside the team at the end of every sprint.

---

*Lecturers' course materials are not included. Interviewee names have been left out. All other content is the team's own work.*
