This website is awesome!!! -SH

# Try a Day: open items to review and revise

Try a Day is a career exploration app for students, with separate sections for parents and guardians and for teachers. This file lists what still needs checking, what we parked for later, and what the school's tech team needs to know.

- **Student site (GitHub Pages):** https://mspinckney.github.io/Try-a-Day-Career-Support/ (use this with students; NYC DOE computers block claude.ai)
- **Working copy on Claude:** https://claude.ai/artifact/FFDKy5hgW3WWyrb696hpag (where changes are made first)
- **School copy:** `try-a-day.html`, one self-contained file. It is a snapshot, so request a new copy after any change.

---

## Teacher drafts: headings, bullet points and Copy all (updated December 1, 2026)

**Layout.** Each draft box is now an outline instead of long paragraphs.
- **"Vocational interests"** is split into three headed boxes: *Career interests and preferences*, *Reactions to the jobs explored*, and *Top career matches and recommendations*.
- **Inside each box:** subheadings like "About plans after high school, Maya said:" with bullet points under them. The other boxes follow the same pattern: academic strengths, learning style, work-related behaviors and teacher observations, recommended next steps (classes, clubs, steps, programs) and transition needs.
- **Kept as written:** the PLOP stays one short paragraph, and the goals stay as single sentences.
- **Editing:** teachers edit the outline as plain text. A line ending in a colon becomes a bold subheading, and a line starting with "•" or "-" becomes a bullet when copied.

**Copy all.** The button sits at the top and bottom of every draft page and on the final page. It copies all four sections as one formatted document:
- Title: "Transition-Related Information: [name]"
- Heading 2: Level 1 Student Vocational Assessment, PLOP, Measurable Postsecondary Goals, Transition Needs, Coordinated Set of Transition Activities
- Heading 3 and 4: the box names
- Bold subheadings, real bullet lists, and the activities table

How it works:
- **Edits:** it always uses the current text in the boxes, so it works before or after edits. Any section not opened yet is drafted from the interview first.
- **Pasting:** it copies both formatted (HTML) and plain text, so Google Docs keeps headings and bullets, and plain-text fields still get readable text.
- **"Copy this box":** also keeps bullets and bold subheadings.

Tested in Chrome by clicking Copy all and reading the clipboard back. Pasting into Google Docs itself wasn't tested here, so a quick try with one student is worth doing.

## Teacher interview: choosing jobs to try (updated December 1, 2026)

1. **"[Student] isn't interested" button.** Every job card in the teacher's job list and search results has this button.
   - Marked jobs are listed with an undo link and are never recommended again: not in the job list, not in the top matches, and not in the PLOP's top three.
   - The Level 1 draft adds a sentence like "Maya is interested in becoming a community health worker, but is not interested in becoming a radiation therapist or a police officer." Jobs the student tried and said "No" to are included too.
2. **Comments while trying a day.** Each part of the day has an optional comment box: "What did Maya like or not like about this part of the day?" Comments go into the Level 1 draft's second paragraph, after that job's sentences. Quoted words are kept exactly.
3. **Search for a specific job.** On the job-picking screen, the teacher can switch to "Choose a specific job" and search. Each result has two buttons: "Try a day: Maya asked for this" and "Try a day: my pick from the interview."
4. **Who chose each job.** The teacher picks either "Let Try a Day pick" (based only on the student's answers and reactions) or "Choose a specific job." The draft says who chose each job, for example "…as a police officer (chosen by Maya), as a community health worker (recommended by Try a Day, based solely on Maya's answers), and as an elementary school teacher (selected by the teacher based on the interview)."
   - When the third paragraph lists matches because no goal was found, it now says "Based solely on Maya's answers and reactions, Try a Day's top career matches…" and notes that jobs Maya isn't interested in are left out.

## Fourth intake question: career category (added December 1, 2026)

**Why:** with three questions, the first jobs could look random. Students, parents/guardians (about their child) and teachers (in the interview) now answer a fourth question: **"Which kind of career interests you most?"**
- **Choices:** the 13 career categories, plus "Not sure yet."
- **How many answers:** students and parents pick one. Teachers can select several and get the usual prompt to narrow them down.
- **Teacher draft:** the Level 1 draft adds a sentence like "Maya is most interested in health care careers."

**How it changes the job order.** Each answer counts, with category counting most:
- category 8, what matters most 4, where they want to work 2, training path 1.5 (parents: category 8, what they hope for 4, strengths 2.5, work setting 2).
- Jobs that match every answer always come first.
- When nothing in the chosen category fits, jobs from the **closest related categories** come next, and unrelated ones come last. The links are in `CAT_NEAR`, nearest first:

| If they pick… | Next closest |
|---|---|
| Helping and protecting people | Education, Hospitality, Health care, Business |
| Health care | Helping and protecting people, Science, Education, Hospitality |
| Building, fixing and making | Technology, Animals/nature/outdoors, Design, Science |
| Technology and data | Science, Media, Design, Business |
| Business and money | Hospitality, Media, Technology, Travel |
| Animals, nature and the outdoors | Science, Building, Travel, Hospitality |
| Travel and the world | Hospitality, Business, Media, Helping and protecting people |
| Media and communication | Design, Arts, Technology, Business |
| Hospitality, recreation and fitness | Helping and protecting people, Business, Arts, Travel |
| Education and child care | Helping and protecting people, Health care, Hospitality, Science |
| Science and research | Health care, Technology, Animals/nature, Education |
| Arts, sports and entertainment | Design, Media, Hospitality, Education |
| Design and creativity | Arts, Media, Technology, Building |

**"Unusual combination" note.** When no job matches every answer, a note appears above the jobs in all three views. It names the answers, explains which ones rarely go together using the app's own job counts, and introduces the closest jobs. For example: "Helping and protecting people, working at a desk, earning while you learn and seeing the world is an unusual combination, because only 3 of the helping and protecting people jobs in Try a Day involve travel or other languages, and only 6 of the earn-while-you-learn jobs in Try a Day are desk jobs."
- The teacher version adds "Ask Maya which answer matters most to them."
- The desk + animals note still takes priority when it applies.
- The counts update by themselves as jobs are added.

**Coverage with four questions (December 1, 2026, 145 jobs):** about half of all one-answer-each combinations have no job that matches all four answers:
- students: 1,009 of 1,872,
- parent/guardian: 2,718 of 5,616.

That's expected with 145 jobs and 13 categories. The coverage check now also confirms that **every** no-match combination shows a note; it fails if one doesn't. The gap tables in "Answer combinations with few matching jobs" below come from the three-question version; with four questions, use `node coverage.js index.html --list` for the full list.

## Emailed plan and hidden plan pages (added November 28, 2026)

**What students send themselves.** Copying or emailing a plan now gives a short summary of every section, not the full plan:
- the job titles they saved,
- the top skills,
- one line on training per job,
- the 3 explore suggestions most linked to their jobs (paid jobs come last),
- two college resources,
- the first next step for up to 3 jobs.

At the top of the summary is a link to a page with all the details. In "Send or save your plan," the box is now called **"Choose what details you'd like to include."** Every box starts unchecked. Checking a section adds that section's full details to what they copy or email.

**Hidden pages.** No button in the app leads to these pages. Students get there from the link in their plan:
- `#td-plan-g11-rn-vet` is their plan with all the details. The link carries only the grade and job ids, never a name, so nothing is stored or sent. Opening it also loads those jobs, so the student can keep exploring.
- `#td-careers` is every career in a searchable table: name, career type, pay, training and skills. Search covers job names, skills and interests (for example, "animals") and can filter by career type.
- `#td-training` covers earn while you learn, two years or less, and four years of college, with the jobs each one leads to, grouped by career type.
- `#td-explore` has five ways to explore, every skill-building experience, global programs and more ways to explore, all for the student's grade.
- `#td-college` lists every college-prep and paying-for-college resource, with who each one is for.

The pages are "hidden" only because nothing links to them. Anyone with the link can open them, and they show no private information.

## Checklist: what's checked every time a job is added or changed (updated November 29, 2026)

**Fact checks**
1. **Pay:** BLS May 2025 median, rounded. If BLS doesn't track the job, use a named industry source and say so on the job's page (`src` and `payLine` fields).
2. **Training path:** checked against the BLS Occupational Outlook Handbook. Sets earn while you learn, two years or less, or four-year college.
3. **Future-proof (new):** the job must have a BLS projection of zero or more growth over the next ten years, and the work must be hard to replace with technology.
   - Each new job stores this in an `fp` field: growth %, years and source, plus a note when technology is changing the work (for example, freight forwarder).
   - Jobs with no BLS projection (farrier) need a note explaining why they're future-proof.
   - Jobs projected to shrink are left out (fish and game warden, receptionist) unless there's a written reason to keep them.
4. **Honest notes:** hard parts of the job, low starting pay, or uneven pay are stated plainly on the page.
5. **Programs and links:** checked by web search before adding.

**Automatic app checks** (in the test folder)
6. **Every part works:** scenes draw, tags are valid, and the report and detail pages have no blanks.
7. **Categories:** each job has one main category, with no duplicates or missing ids.
8. **Search:** everyday words find the job; teacher search counts the job's own name as found.
9. **Coverage check:** no answer combination drops below 3 full matches, and gaps closed are reported.
10. **Future-proof check (new, `future.js`):** fails if a job added after the original 127 has no `fp` data, has a growth figure without a source, or is projected to decline without a written reason.
11. **Full test suite:** student, parent/guardian and teacher sections, plus a browser check for bigger changes.

**To do:** add `fp` data to the original 127 jobs. The check reports how many have it, currently 9 of 127. Once they all do, the job pages could show a short "job outlook" line for every career.

## 1. Review with the counselor's office

I wrote these from general knowledge, not official sources. Each needs a check before students and families rely on it.

### Student content
- [ ] **Training steps for all 51 careers.** Each career has three steps: junior year, senior year and after graduation. The labels change with the student's grade.
- [ ] **"Good to know" application tips**, one per career.
- [ ] **Classes, clubs and high school types by career group** (8 groups), shown to middle school, 9th and 10th grade students. The counselor may want to swap in programs your district actually offers.
- [ ] **Program descriptions** in "Explore the world and your interests" (12 programs) and "Pay for college and get ready" (8 programs). Check eligibility wording, especially SEO Scholars (which areas it serves) and QuestBridge (income and academic requirements).
- [ ] **The 21 careers marked "New to me."** I chose which careers count as lesser-known.
- [ ] **Which career group each career belongs to.** This drives browsing and the class and program suggestions.

### Parent and guardian content
- [ ] **Adult next steps.** These are written by training type (apprenticeship, short program, college, graduate school), not job by job.
- [ ] **"How you can help" tips for parents**, also written by training type.
- [ ] **Typical tasks for 32 common jobs** that aren't career pages, such as cashier, CNA, office manager and stay-at-home parent.
- [ ] **Task guesses from 17 job-title keywords**, such as "manager," "driver" or "technician."
- [ ] **The 18 everyday activities** in the parent "narrow it down" path, and the skills each one maps to.
- [ ] **"Similar jobs" suggestions** for jobs the app doesn't have (104 search terms). For example, "chef" or "pharmacist" suggests related jobs the app does have.

### CUNY College Now (added November 28, 2026)
Listed under "Find programs to help you explore college classes and campus life" for grades 10 to 12. Facts come from CUNY campus College Now pages:
- Free for NYC public high school students (and registered homeschoolers).
- Mostly juniors and seniors; some courses are open to sophomores.
- Up to 15 college credits.
- Prep workshops and summer programs are also offered.

The main cuny.edu page couldn't be read automatically, so please check the wording against it. Students outside NYC should ask about their local dual enrollment instead (already listed).

### Global competence (added November 28, 2026)
- [ ] **Which jobs count as "global" (47 jobs).** Communication and cultural awareness: teachers, counselors, school librarian, speech-language pathologist, social worker, mental health counselor, psychologist, community health worker, interpreter, nurses, paramedic, doctor, physician assistant, police, journalist, PR specialist, HR, lawyer, sales, real estate. Wide travel: flight attendant, pilot, ship's officer, military, photographer, musician, actor, athlete, event planner, logistics, wildlife biologist, geologist, environmental scientist, epidemiologist, film makeup artist. Fields with many immigrant workers: chef, hairstylist, carpenter, farm manager, software developer, data scientist, hotel manager, truck driver. Each gets one added skill, such as "Cultural awareness and communicating with people from many backgrounds."
- [ ] **Global experiences** shown in "Explore the world" when a student's jobs include a global job, filtered by grade: CBYX, YES Abroad, NSLI-Y, FLEX Abroad, Youth Ambassadors, World Food Prize Youth Institutes, Bow Seat Ocean Awareness Contest, Model UN, Seal of Biliteracy, and global or immigrant-serving internships. Checked November 28, 2026: YES Abroad recruitment for 2026-27 was paused and Youth Ambassadors wasn't taking 2026 applications, so their cards tell students to check the site. Recheck these each fall.

### Teacher content (IEP transition prep, added November 26, 2026)

**Level 1 vocational interests box (updated November 28, 2026).** The draft now comes in three paragraphs, ready to paste into an assessment form:
1. What the student said in answer to the intake questions.
2. Their reactions to the job or jobs they explored in Try a Day.
3. Their top career matches or goal, and the recommended next steps based on their data.

Paragraph breaks are kept when the box or the section is copied. A leftover lead-in before a quote (for example, typing `She said "…"`) no longer produces a stray "She said."
Review these with the special education team, ideally the transition coordinator.
- [ ] **Interview questions** for each Level 1 area: vocational interests, academic strengths and functional skills, learning style, and work-related behaviors, plus the answer choices for each.
- [ ] **Draft sentence templates** for the Level 1 table, PLOP student strengths, measurable postsecondary goals, transition needs and the coordinated set of transition activities. They follow the NYSED *Guide to Quality IEP Development and Implementation* (revised September 2023). Goals are written as "After high school, [student] will…" Transition needs and activities are written with school staff acting ("[student] will be instructed in…", "will be provided with…").
- [ ] **Interview order (updated):** directions (with a required diploma choice: Local, Regents or Advanced Regents) → the 3 intake questions → "Do you know what career you want?" → try a day. Once a job has been typed in or one job has been looked at, the teacher can skip straight to the drafts.
- [ ] **Teacher intake answers:** in the teacher interview, "What does a good day feel like?" and "What matters most in a job?" allow any number of answers (students and parents keep their limits of 2 and 1). If more than one is picked and the comment box is empty, the teacher is prompted to ask a narrowing follow-up question. Only the first "matters most" answer is used to rank job matches; all of them appear in the draft.
- [ ] **Career not in Try a Day:** a card right under the search bar says the named career still goes in the vocational assessment, and suggests trying a day in a related job. "In Try a Day" means every word the teacher typed starts a word in a job's name (so "vet tech" counts as Veterinary technician, but "marine biologist" does not count as Wildlife biologist).
- [ ] **Student report details in the Level 1 (added November 26, 2026):** the vocational interests box now ends with career details like the student report (typical pay, training and key skills for the student's career goal, or for their top 3 matches if they're unsure). A new **Recommended next steps** box comes before the PLOP: classes to take, clubs and activities, step-by-step plan for the career by grade, and programs to look into (with links). The PLOP gets one sentence summarizing the most important next steps, and the Education/Training goal mentions the same coursework. The same classes also feed the Transition Needs and Instruction drafts.
- [ ] **Third-person, school-action wording** in the Recommended next steps and Transition Needs drafts. Each student-voice step is rewritten from its first verb: "Take biology" becomes "Maya will be scheduled to take biology", "Apply to…" becomes "will be assisted in applying to…", "Volunteer…" becomes "will be connected with opportunities to volunteer…", and after-graduation steps become "will be prepared to…". All 127 jobs' steps were checked; review the verb list with your team.
- [ ] **Executive functioning questions** (added to work-related behaviors): follow-through on turning work in on time, remembering to complete and turn in assignments, and organization and planning. A "Developing" or "Needs support" rating adds executive functioning support to the drafts. If related services apply, it goes in the Related Services row as counseling. If not, it goes in Instruction as academic supports, or in Community Experiences if Instruction is also unchecked.
- [ ] **PLOP diploma sentence:** "[Name] plans on earning a [diploma] in order to reach their career goal of becoming [career]." If the student is unsure: "...as they continue to explore their career options. Their preferences indicate that they would be most suited for work as [top 3 matching jobs]."
- [ ] **Default "responsible" wording** in the activities table (for example, "School district: school counselor; ACCES-VR"). Swap in your district's actual titles.
- [ ] **Pay goal ranges** in the money question (under $30,000 up to more than $100,000).
- [ ] **The training document link** (osepartnership.org file 114) wouldn't open for me. I used the OSE Partnership *Family Guide to Transition Planning* (version 2.0) instead. Check that the drafts meet the standard in the training document you meant.
- [ ] **Quote rule:** anything typed in quotation marks is copied word for word, and the page warns the teacher if a quote is changed while revising. Confirm this matches how your team wants quotes used.
- [ ] **Privacy:** nothing is saved or sent. Student information stays in the browser tab and is erased by "New student" or closing the tab. Confirm this meets district policy before teachers use real student names.

---

## 2. Data to verify and update every year

- [ ] **Pay figures.** All 127 use U.S. Bureau of Labor Statistics median pay for May 2025, rounded. One exception: heavy equipment operator uses May 2024, the latest figure found. Update them each year when BLS releases new figures.
  - These figures came from sites republishing BLS data, not bls.gov itself. Check these first: **software developer, power line worker, logistics coordinator, farm or ranch manager, animal trainer, underwater welder (commercial diver), industrial maintenance mechanic, professional athlete, musician or singer, crane operator, insurance underwriter.**
  - Several figures cover a wider BLS group, and the cards say so: police (includes detectives), paramedic (includes EMTs), ship's officer (all water transportation workers), occupational therapy assistant (includes aides).
  - **Perfumer** has no BLS category of its own; it uses the median pay for chemists, and the card says so. **Film and TV makeup artist** uses the BLS "theatrical and performance" category, a small field with a very wide pay range; the card notes that salon and bridal artists usually earn much less. **Elevator inspector** uses all construction and building inspectors. **Wind farm site manager** uses the broad BLS group "managers, all other" ($141,900), which may run high; real job ads range from about $75K to $145K. Both cards say so. Consider replacing the wind figure with a better source. **Power plant operator** uses the BLS group that includes distributors and dispatchers. **Workplace safety technician** uses technicians only ($61,560); the card mentions that specialists with a bachelor's earn more. **Musician and actor** have hourly pay only (BLS publishes no yearly figure), so their cards show pay per hour and they sort last by pay. **Military (enlisted)** uses 2026 basic pay from the DFAS pay tables plus the Congressional Research Service average for an E-5; update both each January. **Video game designer** uses the BLS group for web and digital interface designers (O*NET 15-1255.01), and the card says so. **Small business owner** shows no pay figure on purpose, because the government publishes none; the card explains why. **Hairstylist** pay ($36K) is the government's figure for hairdressers, hairstylists and cosmetologists.
- [ ] **The budget screen** (second opening screen):
  - Rent and utilities, $1,500: Census Bureau median gross rent, 2024 ($1,487). Consider using local rent instead.
  - Groceries, $350: USDA low-cost food plan, 2026, taken from a secondary source. Confirm against USDA's own table.
  - Car, $500 a month: my estimate for a used car.
  - Take-home pay: my estimate, counting federal taxes only.
- [ ] **Adult fact screens:** World Economic Forum Future of Jobs Report 2025 (39%), Department of Labor apprenticeship data for fiscal 2021 (3 in 5 apprentices 25 or older; average age about 30), and LinkedIn surveys (62% have taken a career break).
- [ ] **Program links and deadlines.** Check the links for all 20 programs once a year. Deadlines move; NSLI-Y and YoungArts both changed dates between years.
- [ ] **Gallup report statistics** are paraphrased with credit, because the report's copyright notice restricts quoting. Ask Gallup for permission before quoting it directly.

---

## 3. Features parked for later

1. **Credentials and expertise for adults.** "Plan for me" treats a job as everyday tasks, so it undersells people with degrees and licenses, such as a speech-language pathologist.
   - Ideas: (a) ask about highest education or license and its field, and count that schooling as done; (b) ask what they know deeply, such as health, language, children or law; (c) for licensed professionals, explain that upskilling usually means a specialty certification, supervising or private practice, and point to their professional association; (d) add professional jobs to the built-in list.
   - Recommended: (a) and (c) together.
2. **Link programs to the jobs a student saves.** Each explore program is already tagged with the career groups it fits (study abroad with travel and the world, art programs with design and creativity, and so on). Next step: show "Fits jobs you saved" and put those programs first.
3. **Grade level for parents planning for a child.** Parent pages say "Junior year" instead of assuming 11th grade. With several children, each child could have a grade.
4. **More careers: next categories** (from the November 2026 category check; 127 jobs now).
   1. ~~**Science and research**~~ Done (12 jobs): chemist, medical lab scientist, environmental scientist, food scientist, meteorologist, forensic science technician, geologist, medical researcher, epidemiologist, astronomer, plus perfumer and wildlife biologist.
   2. ~~**Education and child care.**~~ Done (7 jobs) in a new group: elementary, high school, special education and preschool teacher, school counselor, librarian, plus speech-language pathologist. Still possible: teacher assistant, childcare center director, college professor.
   3. ~~**Media and communication**~~ Done (7 jobs) in a new group: journalist, public relations and social media specialist, video editor, photographer, technical writer, editor, audio and video technician. Graphic designer, interpreter and court reporter are also listed there. Not yet: camera operator, announcer.
   4. ~~**Driving and heavy equipment**~~ Done. Truck driver, heavy equipment operator and crane operator added. Not yet: bus driver.
   5. ~~**Mental health and community care.**~~ Done. Mental health counselor, psychologist and community health worker added. Not yet: home health aide, recreational therapist.
   6. ~~**Tech entry jobs.**~~ Done. IT support specialist, robotics technician and CNC machinist added. Not yet: UX designer.
   7. ~~**Hospitality, recreation and fitness.**~~ Done. Hotel manager, event planner, athletic trainer and personal trainer added, in a new Hospitality, recreation and fitness group. Not yet: park ranger.
   8. ~~**Money and insurance.**~~ Done. Actuary, insurance underwriter, loan officer and financial advisor added.
### Final check (November 24, 2026)
- All 127 jobs: valid groups, scenes, report pages and traits; each one comes up first when you search its own name.
- Every job-growth claim in the app was rechecked against the government's 2025–35 projections (released August 2026). All matched.
- Search: removed 11 duplicate search words that pointed different ways, and searches now prefer the longest matching phrase ("technical writer" no longer also pulls in every "writer" job).

5. **Real artwork.** The workday scenes are simple placeholder illustrations drawn in code.
6. **Local information.** Local rent on the budget screen, and the district's own high schools, CTE programs and dual enrollment.
7. **"Gamify" button for students** (requested by student testers). It would turn a career exploration into a game: students see a real situation someone in that job faces and guess what to do, for example "A storm knocked out power. As the line worker, what's your first move?" Each answer shows what a professional would actually do and why.
   - Questions to settle:
     - Where it lives: a button on each job, or its own mode.
     - Whether to keep score or award badges.
     - Whether students' choices should count as likes and dislikes in their matches.
     - Who writes or checks the scenarios. They need someone who knows the job, like the training steps do.
   - A good first step: write scenarios for 5 or 6 popular careers and test them with students before covering all 51.
8. **"I am a teacher" on the welcome page.** A teacher version to use when interviewing students for transition planning, especially vocational assessments.
   - Possible features:
     - An interview mode the teacher runs alongside the student. It would ask the same kinds of questions (good days, strengths, likes and dislikes on real job tasks) in plain language the teacher can read aloud.
     - Space for the teacher's notes and observations next to the student's answers.
     - A summary organized around the IEP transition plan's postsecondary goal areas: education or training, employment, and, where it applies, independent living. It would include the student's interests, preferences, strengths and the careers explored, so it can feed into the transition assessment.
     - Accessibility supports for students with disabilities, such as read-aloud, fewer choices per screen and picture-based options.
   - Questions to settle:
     - Which vocational assessment or district forms the summary should line up with.
     - Whether the teacher needs to save sessions. Today nothing is stored. Saving student information would bring in FERPA and district privacy rules, so a copy or email summary may be the safer start.
     - Who reviews the wording. A transition coordinator or special education teacher should check it.

### Parent/guardian Level 1 interview (added November 26, 2026)
- [ ] **Questions and answer choices** for the 5 topics: general questions, community integration, social development, independent living and personal management, and post-secondary planning. All 11 Guardian Transition Questionnaire questions are included and labeled by number. Every question has a free-response box, and "Not applicable" appears on questions that don't fit every family (OPWDD, care manager, Medicaid, evaluations).
- [ ] **OPWDD wording:** Front Door steps follow OPWDD's description (initial contact, eligibility, identifying needs, goals and preferences, planning, accessing services). Medicaid Service Coordination was replaced by Care Managers at Care Coordination Organizations in July 2018, so the question uses both names.
- [ ] **Drafts:** one box per questionnaire question (with the questionnaire's own answer wording), plus one summary paragraph per topic. OSIS numbers are not collected; they go directly into the student's document.

### More teacher tools (planned)
The teacher home screen has two buttons today: **Prepare vocational assessment and transition information for an IEP** and **Complete parent/guardian Level 1 vocational assessment.** Other teacher situations will get their own buttons later. Ideas to discuss:
- [ ] Classroom career exploration lesson (whole class)
- [ ] Annual update of an existing Level 1 assessment
- [ ] Teacher Level 1 assessment form

### Ideas not yet discussed
- An accessibility review with students who use screen readers.
- A Spanish version for families.
- A live job lookup that asks Claude. This would need each viewer to sign in and approve it, and wouldn't work in the school's file, so the built-in lists are the default.

---

## Answer combinations with few matching jobs (ongoing, not urgent)

**Status (November 29, 2026):** this is no longer a top priority.
- **In the app:** when no job matches all of someone's answers, the app shows the closest matches, with what matters most to them first, plus a note. For desk work + animals, a fuller note explains the outlook and points to the school's transition coordinator.
- **Ongoing:** keep adding jobs to low-match combinations over time, but this doesn't need to come first. The coverage check still runs with every batch, so no new gaps can open without anyone noticing.

**How job lists are ordered now (student, teacher interview, and parent/guardian views).**
- Jobs that match **all** of the intake answers always come first, including after "Show me three more." Jobs that match only some answers appear only after every full match has been shown.
- When no job matches everything, the answer that matters most comes first. For students, that's "What matters most to you" first, then where they want to work, then the training path. For parents, it's what they hope the job offers, then the child's strengths, then the work setting. For adults, it's the time they can spend training, then their goal, then the work setting.
- On the student matches screen, a note says when the jobs shown match only part of the answers.

**The gap.** Some answer combinations have fewer than 3 jobs that match all three answers. In those cases the first three jobs can't all fully match. The fix is to add careers (or check that existing careers are tagged correctly) for these combinations. The worst gaps are "Working with animals" and "Seeing the world" combined with desk work or a short program. Students can pick two work settings, which helps, but the list below assumes one.

Counts are for one answer to each question. "earn" = earn while I learn, "short" = a shorter program, "college" = 4 years of college, "unsure" = not sure yet.

| Where they want to work / Training path / What matters most | Jobs that match all three |
|---|---|
| Outside / 2 years or less of school / The highest pay | 1 |
| Outside / 2 years or less of school / Helping people | 1 |
| Outside / 2 years or less of school / Working with animals | 1 |
| Outside / 2 years or less of school / Seeing the world | 2 |
| Outside / 4 years of college / Helping people | 1 |
| Moving around / Earn while I learn / Working with animals | 2 |
| Moving around / 2 years or less of school / Working with animals | 1 |
| Moving around / 2 years or less of school / Seeing the world | 2 |
| At a desk / Earn while I learn / The highest pay | 2 |
| At a desk / Earn while I learn / Helping people | 1 |
| At a desk / Earn while I learn / Working with animals | 0 |
| At a desk / Earn while I learn / Seeing the world | 1 |
| At a desk / 2 years or less of school / Helping people | 2 |
| At a desk / 2 years or less of school / Working with animals | 0 |
| At a desk / 2 years or less of school / Seeing the world | 2 |
| At a desk / 4 years of college / Working with animals | 1 |
| At a desk / not sure / Working with animals | 1 |
| With people / 2 years or less of school / Working with animals | 1 |
| With people / 4 years of college / Working with animals | 1 |
| Hands-on / Earn while I learn / Working with animals | 2 |
| Hands-on / Earn while I learn / Seeing the world | 2 |
| Hands-on / 2 years or less of school / Working with animals | 2 |
| Hands-on / 4 years of college / Working with animals | 2 |
| Hands-on / 4 years of college / Seeing the world | 2 |
| Different places / 2 years or less of school / Working with animals | 1 |
| Different places / 4 years of college / Working with animals | 2 |

Parent/guardian (child) answers with fewer than 3 full matches, grouped by what they hope the job offers (each item is work setting + strength, count in parentheses):

- **Pays well:** Outside + Caring for others (1); Outside + Animals (2); Moving around + Animals (2); At a desk + Animals (0); With people + Animals (1); Hands-on + Animals (2); Different places + Caring for others (2); Different places + Animals (1)
- **A short path into work:** At a desk + Leading a group (2); At a desk + Animals (0)
- **Helps people:** Outside + Numbers and math (0); Outside + Working with their hands (1); Outside + Computers and tech (1); Outside + Solving puzzles and problems (1); Outside + Animals (2); Outside + Languages and cultures (1); Moving around + Animals (1); Moving around + Languages and cultures (2); At a desk + Working with their hands (2); At a desk + Animals (0); At a desk + Languages and cultures (1); Hands-on + Leading a group (2); Hands-on + Animals (2); Hands-on + Languages and cultures (2); Different places + Numbers and math (1); Different places + Working with their hands (2); Different places + Computers and tech (2); Different places + Animals (2)
- **Builds and fixes things:** Outside + Caring for others (1); Outside + Animals (2); Moving around + Animals (2); At a desk + Caring for others (2); At a desk + Leading a group (2); At a desk + Animals (0); At a desk + Languages and cultures (2); With people + Animals (2); Different places + Caring for others (2); Different places + Animals (1)
- **Uses technology:** Outside + Caring for others (1); At a desk + Animals (1); With people + Animals (2); Hands-on + Animals (2); Hands-on + Languages and cultures (2); Different places + Caring for others (2)
- **Takes them places:** Outside + Caring for others (1); Outside + Animals (2); Moving around + Caring for others (2); Moving around + Animals (1); At a desk + Working with their hands (2); At a desk + Caring for others (1); At a desk + Leading a group (1); At a desk + Animals (0); With people + Animals (1); Hands-on + Numbers and math (2); Hands-on + Caring for others (2); Hands-on + Computers and tech (2); Hands-on + Leading a group (1); Hands-on + Animals (0); Different places + Animals (2)

**Coverage check (added November 29, 2026).** This check runs automatically with every batch of new or edited jobs. It counts, for every single-answer combination of intake questions, how many jobs match all of the answers:
- 144 student combinations,
- 432 parent/guardian combinations,
- 60 adult combinations.

It compares the counts with a saved baseline and reports:
- **Gaps closed:** combinations that now have 3 or more full matches.
- **New gaps:** combinations that dropped below 3. A new gap counts as a failed test, and the batch isn't published until it's fixed or explained.
- **Fewer matches:** combinations that lost a match but still have 3 or more, for review.

After a batch passes, the baseline is updated. When choosing new jobs to add, start with the gaps listed above. Baseline as of November 29, 2026: 145 jobs; gaps: students 26, parent/guardian 57, adults 0. Before the gap-filling batches it was 127 jobs, with gaps of students 40 and parent/guardian 76.

**Gap-filling jobs, batch 1 (added November 29, 2026).** These five jobs were picked to fill answer combinations that had zero matches. Each one was checked as "future-proof": BLS projects it to grow, and it can't easily be replaced by technology.
- **Farrier** (horseshoer). Fills outside, or traveling, plus animals plus a short program or earn while you learn. Pay isn't tracked by BLS. The page uses the American Farriers Journal 2026 industry survey (about $136,000 gross income before business costs for full-time farriers) and says so on the page. Hands-on work that's very hard to automate.
- **Animal control officer.** Fills traveling plus animals plus earn while you learn, and helping people outside with animals. Median $45,660 (BLS May 2025, from secondary sites that cite BLS OEWS). Projected growth about 7% for 2025–35 (secondary source). **Please verify both on bls.gov.**
- **911 dispatcher** (public safety telecommunicator). Fills desk plus earn while you learn plus helping people. Median $53,040 (BLS OOH, May 2025). Projected growth 4% for 2025–35.
- **Animal scientist.** Fills desk plus animals plus college or not sure. Median $68,940 (BLS OOH, May 2025). Projected growth 6% for 2025–35.
- **Freight forwarder.** Fills desk plus earn while you learn plus seeing the world. Median $52,260 (BLS May 2025, from secondary sites citing OEWS). Projected growth 9% for 2024–34 (O*NET, from BLS projections). The page notes that software handles more of the booking now.

**Considered and left out:** fish and game warden. BLS projects fewer jobs, from about 6,200 in 2025 to 5,800 in 2035, so it doesn't pass the future-proof check.

**Gap-filling jobs, batch 2 (added November 29, 2026):**
- **Home health aide.** Fills helping people plus hands-on or traveling plus languages, and "takes them places" plus hands-on plus caring. Median $35,800 (BLS May 2025). Projected growth 18% for 2025–35 (BLS fastest-growing list); it's projected to add the most new jobs of any occupation.
- **Travel nurse.** Fills traveling plus helping people, and pays-well combinations. Pay shown is the median for all registered nurses ($97,550, BLS May 2025), and the page explains that BLS doesn't track travel nurses separately. Projected growth 6% for 2025–35 (BLS OOH, registered nurses).
- **Tour guide.** Fills helping people outside plus languages, and "takes them places" plus outside plus caring or animals. Median $38,120 (BLS May 2025, from O*NET/secondary sites; verify). Projected growth 8% for 2024–34 (BLS OOH).

**High-demand jobs, batch 3 (added November 29, 2026).** These seven jobs come from BLS's list of the 20 fastest-growing occupations for 2025–35 that weren't already in the app. Pay is the BLS May 2025 median and growth is the projected change for 2025–35, both from the BLS fastest-growing list.

| Job | Pay | Growth | Path |
|---|---|---|---|
| Nurse practitioner | $132,300 | +41%, fastest in the U.S. | RN, then graduate school |
| Solar panel installer | $53,140 | +37% (depends partly on energy policy, which the page says) | High school diploma plus training or an apprenticeship |
| Health services manager | $123,860 | +24% | Bachelor's degree |
| Physical therapist assistant | $68,380 | +23% | 2-year associate degree plus license |
| Psychiatric technician | $45,130 | +22% | Certificate or on-the-job training; varies by state |
| Computer and AI research scientist | $140,300 | +22% | Bachelor's degree plus graduate school |
| Ophthalmic medical technician | $45,570 | +21% | On-the-job training or a 1–2 year certificate |

Already in the app from the same list: data scientist, wind turbine technician, occupational therapy assistant, physician assistant, cybersecurity analyst, workplace safety technician, epidemiologist. **Batch 4 (added November 29, 2026): the rest of the BLS top-20 list.** Every job on the BLS list of the 20 fastest-growing occupations for 2025–35 is now in the app.
- **Hearing aid specialist:** $65,160, +19%. High school diploma plus training and a state license.
- **Occupational health and safety specialist:** $90,150, +18%. Bachelor's degree; the next step up from workplace safety technician.
- **College health sciences professor:** $107,310, +18%. Usually a doctoral or professional degree. BLS calls this "health specialties teachers, postsecondary."

Also from the list, and already in the app: mental health counselor (+18%), home health aide (+18%) and industrial maintenance mechanic (+18%).

Updates to jobs already in the app:
- **Occupational therapy assistant:** pay updated to $72,000 (BLS May 2025: $72,300).
- **Home health aide:** pay ($35,800) and growth (+18%, 2025–35) are now confirmed on the BLS page, so they no longer need verifying.
- **Future-proof (`fp`) data added** for 9 of the original jobs, using this list: data scientist, wind turbine technician, occupational therapy assistant, physician assistant, cybersecurity analyst, workplace safety technician, epidemiologist, mental health counselor, industrial maintenance mechanic.

**Still empty after batch 2 (9 combinations):**
- **Desk plus animals, 7 combinations:** for example, students choosing desk plus animals plus earn while you learn or a short program. The only real desk-and-animals jobs without a degree are front-desk roles at vet offices or shelters. They fail the future-proof check: BLS projects receptionists to decline 2% for 2025–35, and AI tools are taking over scheduling and phone work. So the app shows the closest matches, animals first, and these combinations stay open on purpose. When someone picks desk plus animals and no job matches all of their answers, a note appears above the jobs in all three views (student, parent/guardian, teacher interview). It explains that desk-and-animals jobs (vet or shelter front desk, pet store cashier) are expected to shrink, as computers and AI take over phones, scheduling and checkout, and usually pay under $20 an hour. It suggests talking with the school's transition coordinator, and encourages trying a day in one of the jobs shown first. The source is BLS projections for 2025–35 (receptionists −2%, cashiers −6.5%) and May 2025 pay (receptionists' median is $18.27 an hour). The note doesn't appear if any job matches all of their answers, for example desk plus animals plus college (animal scientist).
- **"Helps people" plus outside plus numbers and math:** idea for the next batch: water or wastewater treatment operator, if the outlook checks out.
- **"Takes them places" plus hands-on plus animals:** very niche; leave open unless a strong option turns up.

**Learning from what people like (part C).** As a student taps "I'd like this" or "Not for me" during Try a Day, the app works out, for each kind of task (being outdoors, working with animals, etc.), the share of their taps that were likes. Jobs whose day includes more of the liked kinds of tasks move up. Jobs heavy in disliked tasks move down, within the order set by the intake answers. Pages already shown stay the same, so "Show me three more" brings up jobs that reflect the latest likes. In the parent/guardian view, jobs added to a child's list nudge similar jobs up.

**To do (tech team / content).** Each career's weights now come from its four Try a Day moments (the share of moments tagged with each task type). Replace these with hand-set weights for each career's skills and activities (for example, a veterinarian = 40% animals, 25% careful exact work, 20% talking with people, 15% science). That will make the "percentage liked" matching much more precise. Also consider adding task tags for skills from the `skills` lists, not only the day moments.

## 4. Notes for the tech team

- **One self-contained file.** The only outside request is for two Google Fonts; if it's blocked, the app falls back to standard fonts.
- **Nothing is stored or sent.** No accounts, no tracking. Students copy or email their report before closing the page. If accounts are ever added, student privacy laws (COPPA, FERPA) and district rules apply.
- **Links in emailed and copied plans** (including the hidden plan pages, like `#td-plan-…`) go to the GitHub Pages site, https://mspinckney.github.io/Try-a-Day-Career-Support/, even when a plan is made in the Claude version. If the site moves to another web address, it switches to that address automatically. To change it by hand, edit the `SITE_URL` line near the top of the code.
- **Email buttons** open Gmail, Outlook or the computer's email app with everything filled in. Nothing is sent until the student presses Send. "Copy the email instead" is the backup.
- **Student report layout (updated November 28, 2026).** Every section of the student's report starts closed. Students open one at a time by tapping its heading or a link in the "Table of Contents for your Career Plan." Each section ends with a "Back to report table of contents" button, and the contents box has Open all / Close all links. Parent/guardian plans are unchanged.
- **Experiences that build skills (added November 28, 2026).** In "Explore the world and your interests," each card is a button that opens or closes its list of options, with a smaller "Collapse this category" link beside it and at the end of the list. Cards start closed. The global card comes first, then up to four skill cards (`SKILLX`) chosen from the skills of the jobs in the student's plan. Every job in the plan is covered first, then the most-shared skills. Skill groups: teamwork and leadership, talking with people and customer service, caring for others, hands-on work, fitness and staying calm, organization and math, creativity and writing, science and technology. Part-time job types (food service, retail and grocery, entertainment, camps, child care, landscaping and farms, lifeguard, cashier) are hidden for middle school. Inside each card, paid-job options always come last. The New York working papers note sits right above them, below the clubs, sports, classes and volunteering. Sources: NYS Department of Labor and NYSED for working papers (ages 14 to 17, issued by schools, babysitting and casual yard work exempt; digital working papers are planned for 2027, so update the note then), and the American Red Cross for the lifeguard age (15 by the last day of class) and babysitting courses (ages 11 and up). **Counselors: please confirm who issues working papers at your school** so the note can name that office.
- **Subsections in the student report (added November 28, 2026).** When a part of the report has more than three items, it splits into groups that start closed and open on tap, each with a count and a "Collapse this group" link. Saved jobs, skills, education and training, and next steps are grouped by career type ("Jobs you saved in health care careers"). Classes and clubs (grades 6 to 10) are grouped by career area. "More ways to explore" is grouped by theme ("Find programs to help you explore the world"), using the `th` field in `EXPLORE`. College help is split into getting ready and paying (`th` in `COLLEGE`). Three or fewer items show as before. Chef's main career type is now Hospitality, recreation and fitness (it was Design and creativity).
- **External links** to programs, Google searches and email open in a new tab.
- **Where content lives in the code**, for anyone editing directly:

| What | Name in the code |
|---|---|
| Careers (pay, day, steps, skills) | `CAREERS` |
| Opening screens | `INTRO` |
| Career groups | `CATS` |
| Classes, clubs, school types | `PREP` |
| Explore programs | `EXPLORE` |
| College prep and financing | `COLLEGE` |
| Common adult jobs and tasks | `COMMON` |
| Job-title keywords | `KEYWORDS` |
| Search terms and similar jobs | `ALIAS` |
| Parent activity list | `ACTS` |
| Adult fact screens | `MFACTS` |
| "New to me" careers | `RARE` |

## Copying student and parent plans into Google Docs

The **Copy** button on the student plan and on the parent/guardian list puts two versions on the clipboard:

- **Formatted (for Google Docs, Word, etc.):** the title is a big heading, each section ("Jobs you saved", "Sam's list", "Help paying for college"…) is a heading, job names in "me" plans are subheadings, and bullets nest (for example, "Jr. yr:" with its steps underneath). Links are embedded in the text: the job name links to more info, each program name links to its site, and "See every detail of my plan" and "Explore more jobs on Try a Day" are links instead of long web addresses.
- **Plain text:** the same layout as before (headings in capitals, web addresses written out). Apps that can't take formatting (texts, some email boxes) get this version automatically.

The email buttons (Gmail, Outlook, email app) can only send plain text, so emailed plans still show the web addresses written out. To send a formatted plan, use Copy and paste it into the email.

How it works (for editing): `reportLines()` / `gReportLines()` build the plan as lines, where `# ` is the title, `▸ ` is a section heading and `@link Label|URL` is a link line. `planPlain()` turns these into plain text and `planHTML()` into formatted text. `planLink()` turns "Name (who) — URL" and "Label: URL" into embedded links, and teacher drafts use it too, so a web address in a teacher bullet also becomes a link. Test: `check/rhtml.js`.

## Parent/guardian interview (teacher section): no job trying

Teachers don't do Try a Day with parents in IEP meetings, so the parent/guardian Level 1 interview has no job-trying step.

- The end of the parent interview no longer has a button that jumps into the student interview. To interview the student and try jobs together, start "Prepare vocational assessment…" from the teacher home in a separate session.
- Instead, the last topic (Post-secondary planning) and the "All done" page show a **Suggest to the family** card. The Post-secondary planning draft also ends with: "To explore careers, the IEP team suggests that [student] try a day in different jobs on the free Try a Day website ([link]), on their own or with family, and share what [student] liked with the school." When copied, "Try a Day website" is an embedded link.
- **New question** in General questions (after the confidence question): "How prepared do you think [student] will be for a future career after graduation? How happy are you with how [student] is being prepared?" The answers are Very, Mostly, Somewhat, Not very or Not prepared, or Unsure, with a box for why. The question isn't part of the 11-item Guardian Transition Questionnaire, so it shows up in the General questions summary only.
- Test: `check/pnotry.js`.

## Intake question 2: "Teach myself what I need"

- "Earn while I learn" is now **"Paid training or an apprenticeship"** (Get paid by an employer while you learn on the job), so it isn't confused with teaching yourself. On job cards it shows as "Paid training or apprenticeship". The training page group is now "Paid training and apprenticeships".
- New option: **"Teach myself what I need"** (No school: learn on my own, sell my own work or start a business). It's for students interested in entrepreneurship and students who already sell their own work. On job cards it shows as "Self-taught or my own business". The training page has a new group for it.
- Jobs tagged self-taught (8): Small business owner, Photographer, Musician or singer, Actor, Video editor, Web and digital designer, IT support specialist, Personal trainer. Each one's training text already says, or now says, that no degree is required or that people get in with a portfolio, certifications they study for on their own, or their own business. Photographer, Web and digital designer, and IT support specialist got one added sentence.
- To review: more jobs could fit this path (for example, a craft or fine artist, or a content creator). Add them using the standard new-job checks. Many combinations with this answer show the "unusual combination" note for now.
- The coverage check now includes the new answer (2,340 student combinations). The baseline was resaved. Tests: `check/self.js`, plus the updated `hidden.js` and `coverage.js`.

## Intake question 3: "Pursuing my passion"

- New option on student question 3 (and the teacher interview, which uses the same list): **"Pursuing my passion"** (Art, music, sports or my own business). Parents get the same idea as **"Follows their passion"**.
- It matches 23 jobs (the `PASSION` list in the code):
  - Entrepreneurship: Small business owner.
  - Arts and creative work: Musician or singer, Actor, Photographer, Graphic designer, Web and digital designer, Video editor, Special effects artist, Film and TV makeup artist, Video game designer, Journalist, Editor, Chef, Hairstylist or barber.
  - Sports and fitness: Professional athlete, Athletic trainer, Personal trainer.
  - Jobs research links to loving your work: Firefighter, Physical therapist, Elementary school teacher, High school teacher, Special education teacher, Psychologist. The General Social Survey report on job satisfaction (Tom W. Smith, NORC at the University of Chicago, 2007) found the most satisfied workers are in jobs that care for, teach or protect others, or are creative. Firefighters, physical therapists, authors, special education teachers, teachers, painters and sculptors, and psychologists ranked near the top. (Clergy ranked first; Try a Day has no clergy job.)
- Job cards list "a passion career" under "Fits you".
- The coverage baseline was resaved (2,730 student and 6,552 parent combinations). Every no-match combination still shows a note. Test: `check/passion.js`.

## Unusual-combination note: shorter, with an explanation in "I'm overwhelmed"

- The note above the jobs is now one short line: "🧩 Unusual combination. Few jobs mix all of these answers, so there are limited options here. You might be interested in these." Parents see "Here are the closest matches for [child]." Teachers see "Here are the closest matches. Ask [student] which answer matters most."
- Under the note, a small link, "I'm overwhelmed: learn more", opens the I'm overwhelmed panel and jumps straight to the explanation.
- The I'm overwhelmed panel (student, parent and teacher) has a new option: **What's an "unusual combination"?** It opens an explanation:
  - Why combinations are unusual: few real jobs put those things together, and some combinations show up mostly in jobs expected to shrink as technology changes. It's not just that Try a Day lacks the jobs.
  - The specific reason for the current answers, from the app's job data (for example, "Of the 145 jobs in Try a Day, none of the education and child care jobs are done outdoors…").
  - Four common kinds: opposite kinds of workdays; a field and a training path that rarely go together; priorities that pull apart; and combinations found mostly in shrinking jobs.
  - How Try a Day picks what to show: closest matches first, then related career areas, then what the user likes as they go.
  - Where to find more jobs: My Next Move, CareerOneStop occupation profiles, the Occupational Outlook Handbook, and the school counselor or transition coordinator.
- The desk + animals note is unchanged.
- Test: `check/combo.js`.
- The panel says Try a Day "leans toward" future-proof jobs, because a few jobs in the app are projected to shrink. Those jobs carry a "Not a future-proof job" flag; see the next section.

## Still to do (from the December 8 list)

All done.


## Future-proof data for every job, and a "Not a future-proof job" flag

- Every job now has growth data (`fp`). The original jobs use the BLS Employment Projections for 2025–35 (`FP_OLD` in the code names the BLS occupation used for each). Where BLS has no matching projection, there's a note instead: military (enlisted), small business owner, video game designer and wind farm site manager.
  - **Verify:** these figures were read from the BLS skills table (bls.gov/emp/skills/science.htm, column "Employment change, percent, 2025–35") through a summarizing tool. Spot checks matched the figures already in the app (wind turbine technicians +29.5% vs. +30%). Before relying on any single number, check it against the job's page in the Occupational Outlook Handbook.
- **Rule:** a job is flagged only when BLS projects it to shrink by **more than 1%**. BLS treats changes between −1% and +1% as "little or no change." That keeps jobs like teachers (−0.2% to −0.4%, mostly because fewer children are being born) from being flagged, since schools still hire to replace teachers who retire or leave. The new-job check uses the same rule.
- **Flagged jobs (11):** Network administrator (−4.1%), Graphic designer (−1.7%), Cost estimator (−3.1%), Farm or ranch manager (−3.4%), Boilermaker (−1.8%), Nuclear reactor operator (−5.9%), Power plant operator (−5.1%), IT support specialist (−3.5%), Insurance underwriter (−3.8%), Journalist (−5.9%), Editor (−1.1%). These stay in the app.
- **Where the flag shows:** student job cards and details pages, parent job cards and "Learn more" pages, and teacher interview job cards. It reads "⚠️ Not a future-proof job. The U.S. Bureau of Labor Statistics projects about X% fewer of these jobs by 2035," followed by a short reason. A "What's a future-proof job?" section explains the idea: you can still choose these jobs, since people are hired to replace workers who leave, but openings may be harder to find. It links to BLS fastest-growing jobs, O*NET Bright Outlook jobs and My Next Move.
- Tests: `check/fpflag.js`. `check/future.js` now checks every job and lists the flagged ones.

## Teacher IEP interview: "Add Try a Day job suggestions" switch

- Next to every Copy all button (on each section page and the All done page) there's a switch: **Add Try a Day job suggestions to the vocational assessment document**. It's on by default.
- When it's **off**, copying (Copy all, Copy this whole section and Copy this box) leaves out the jobs Try a Day picked on its own. These appear only when the student doesn't have a career goal yet:
  - the "Based solely on [student]'s answers and reactions, Try a Day's top career matches…" list in "Top career matches and recommendations"
  - the "Because [student] is still exploring, these recommendations are based on…" line and the "Steps toward becoming…" list for those matches in "Recommended next steps"
  - the PLOP sentence "Their preferences indicate that they would be most suited for work as…"
- These always stay: the student's own career goal and its steps, the jobs the student actually tried and their reactions, suggested classes, clubs and activities, programs, and the other sections.
- The drafts on screen don't change. The filter runs when copying, so it works before or after the teacher edits. If the teacher rewrites one of those lines, it's treated as their own text and kept. A heading is left out only when the switch empties its box.
- Test: `check/nojobs.js`.

## Student slide 2 ("Why it matters"): budget chart math fixed

- The old chart subtracted correctly, but it rounded the $35,000 paycheck down to $2,500 and never showed the $70,000 paycheck. So "about $2,450 left" couldn't be checked, and doubling $2,500 gives $2,650, not $2,450.
- The chart now compares the two jobs side by side, with every number shown:

  | | $35,000 job | $70,000 job |
  |---|---|---|
  | Paycheck after taxes | $2,525 | $4,840 |
  | Rent + utilities | − $1,500 | − $1,500 |
  | Groceries | − $350 | − $350 |
  | Used car, insurance, gas | − $500 | − $500 |
  | Left over | $175 | $2,490 |

- Paychecks are after 2026 federal income tax (single filer, standard deduction $16,100; 10% / 12% / 22% brackets) and Social Security and Medicare (7.65%). The text explains that doubling pay doesn't double the paycheck because taxes take a bigger share of higher pay. The source line notes that state and city taxes, like New York's, take more.
- The headline is now $175. Test: `check/ledger.js` re-adds both columns and recomputes the tax math, so a future edit can't break it.
- **Update every January:** the tax brackets and standard deduction change each year (2027: standard deduction $16,600).

## "Pay can go up and down" money note (variable-pay jobs)

- Freelance, own-business, commission and contract jobs (16, the `VARPAY` list) show a green note: "💵 Pay can go up and down. In this job, [reason], so income can change from month to month." The jobs are: small business owner, photographer, video editor, web and digital designer, film and TV makeup artist, interpreter or translator, musician or singer, actor, professional athlete, personal trainer, hairstylist or barber, real estate agent, sales representative, loan officer, financial advisor, and farm or ranch manager. IT support specialist is tagged self-taught but is usually a salaried job, so it has no note.
- "Managing money when pay changes" (collapsed on cards, open on details pages) covers: budget for your slowest month; save a cushion of 3 to 6 months of bills; set money aside for taxes (self-employed people usually pay 4 times a year); keep records; and talk with a **fiduciary** financial advisor, who's required to put your best interest first, or a free NYC Financial Empowerment Center counselor.
- Links:
  - NYC Department of Consumer and Worker Protection, Resources for Self-Employed Filers (free tax help, free financial counseling, recordkeeping toolkits, Freelance Isn't Free Act)
  - CFPB Money as You Grow (teen activities)
  - FDIC Money Smart for Young People
  - IRS Self-Employed Individuals Tax Center
  - SEC/investor.gov, How to Select an Investment Professional
- Shows on student, parent and teacher job cards, and on the student and parent details pages.
- Test: `check/varpay.js`.
