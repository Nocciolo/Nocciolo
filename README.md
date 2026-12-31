# Nico Pizzolorusso

**Full-stack developer · Rome, Italy**  
Angular, TypeScript, Java and Spring Boot

I build software for insurance teams. My main responsibility is the Angular frontend that people use to issue policies, manage commercial agreements and generate reports for corporate clients. I also work on the Java services behind those screens.

## Selected pull requests

These are three fixes I submitted with regression tests.

- [Opening page 2 directly · OpenStreetMap NG #559](https://github.com/openstreetmap-ng/openstreetmap-ng/pull/559) — A diary with 151 entries could fail when opened on page 2. I added tests for requests that arrive without a cursor from the previous page.
- [Keeping two ID pairs distinct · Ananke #437](https://github.com/its-not-rocket-science/ananke/pull/437) — Joining identifiers with a colon let one record overwrite another. I changed how those pairs are stored and checked 441 combinations in both orders.
- [Distances between opposite points on Earth · OpenStreetMap NG #558](https://github.com/openstreetmap-ng/openstreetmap-ng/pull/558) — A rounding error could raise an exception in Python or return NaN in Cython. I tested the fix against 850 pairs of antipodal points.

## Professional experience

**Gruppo MCR · Full-Stack Web / Java Developer · October 2021 – present**

| Period | Project and responsibilities |
| --- | --- |
| Jan 2024 – present | **Corporate insurance.** I maintain shared forms and reporting screens, integrate REST APIs and write regression tests. I worked on the Angular 13 to 18 and Java 11 to 18 migrations and upgraded Node.js. |
| Sep 2023 – Jan 2024 | **Insurance document services.** I traced production issues using Splunk and SQL, fixed Spring Boot services and added JUnit tests. |
| Aug – Sep 2023 | **Web publishing.** I coordinated development tasks and built a proof of concept with Adobe Experience Manager and Edge Delivery Services. |
| Jan – Aug 2023 | **Policy documents.** I developed Java and Spring Boot functionality to generate and print policy documents. |
| Oct 2021 – Jan 2023 | **Luxury e-commerce.** I built reusable AEM components with HTL and React and followed fixes through testing and release. |

I’ve also worked on HR tools for attendance, leave and equipment tracking with Angular and PostgreSQL, and on insurance claims and reimbursements with React, Java and Hibernate. Before software development, I provided remote help desk support and diagnosed hardware issues.

## Personal projects

- **Manoform Studio** — A Windows app for fitting 3D-printed costume gloves. I can adjust the dimensions of a virtual hand, assign STL parts to individual finger segments and scale them independently.
- **ClipRadar** — A video tool that finds candidate clips in long recordings, reframes them for vertical playback and adds captions with FFmpeg and whisper.cpp.
- **LiveSync Desktop** — An Electron app that connects live stream events to OBS overlays through Streamer.bot.

## Education and training

IT diploma from ITT Massimiliano Ramadù, Cisterna di Latina (2021). Cambridge English B2 First, Grade B. Cisco Networking Academy coursework in Cybersecurity Essentials.
