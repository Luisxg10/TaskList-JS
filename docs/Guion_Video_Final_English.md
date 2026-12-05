# Final video script — TaskList JS (English)

**Target duration:** 9–10 minutes. Speak naturally; use the notes as a guide, not as text to read word for word. Keep your face visible while sharing the screen. Replace `[your name]` with your name and make the recording yourself.

## 0:00–0:50 — Introduction (camera on)
“Hello, my name is [your name]. This is my TaskList JS project, a small web application for managing personal tasks. In this presentation I will show how I built and tested it, how continuous integration and deployment work, and what I learned from monitoring and performance measurements.”

## 0:50–2:00 — Project and features
“Users can add tasks, mark them as completed, remove a task, filter pending and completed tasks, and clear completed tasks. The application stores its data in the browser using local storage. The project uses HTML, CSS and JavaScript, with Node.js built-in tests. I will open the GitHub repository and point out the application files, test file, package configuration and workflow files.”

**Show:** repository, `index.html`, `styles.css`, `app.js`, `test/app.test.js`, `package.json`.

## 2:00–3:10 — Tests and continuous integration
“When a change is pushed to the main branch or a pull request is opened, GitHub Actions runs the automated tests with `npm test`. A successful test job is required before the deployment job runs. Here is the workflow and a successful Actions run. The automated tests cover the task operations and validation rules.”

**Show:** `.github/workflows/ci.yml`, latest successful CI run, and test output. Briefly mention the earlier controlled CI failure and its correction only if you can explain it clearly from your own commit history.

## 3:10–4:10 — Deployment and live application
“After validation, GitHub Actions publishes the static site to GitHub Pages. The deployed application is available at [show the URL]. I will demonstrate adding a task, marking it complete, switching filters and clearing completed tasks. The version shown in the footer is 1.0.2.”

**Show:** the live page and perform the actions. Avoid showing private browser data.

## 4:10–5:20 — Monitoring
“I added an hourly availability workflow, which can also be started manually. It requests the public page, records the HTTP status, time to first byte and total response time, and checks for expected page content. It fails if the site is unavailable, the content is missing, or the response takes more than three seconds. The successful run shown here returned HTTP 200 with a total time of about 0.146 seconds. This is a point-in-time check; repeated runs are needed to describe long-term availability.”

**Show:** `.github/workflows/monitor.yml`, the successful monitoring run and its summary.

## 5:20–6:40 — Performance evaluation
“I used Lighthouse in desktop mode for three runs on the deployed version before and after the change. Both versions scored 100 out of 100. Median First Contentful Paint was 254 milliseconds before and 250 milliseconds after; median Largest Contentful Paint was the same. Total Blocking Time was zero in both groups. The four network requests also remained the same. This means the page-level Lighthouse results were already strong and did not show a meaningful change.”

“I also measured loading a list of one thousand tasks in seven browser trials. The median DOM content loaded time changed from 52.7 milliseconds to 47.7 milliseconds, about a 9.5 percent reduction. The values overlap, so this is a small observed improvement and not proof of a broad performance gain. A twenty-request concurrent availability check returned twenty HTTP 200 responses with no errors; its batch finished in about 207 milliseconds.”

**Show:** report tables and, if helpful, the saved JSON evidence in `output/performance/`.

## 6:40–7:50 — Implemented improvement
“The rendering code now filters the tasks once, builds list items in a document fragment, and replaces the list in one operation. Before this change, it cleared the list and appended each task separately. This is a reasonable improvement for larger lists because it reduces repeated updates to the live DOM. The application was redeployed as version 1.0.2 and then measured again.”

**Show:** the change in `app.js` and live app. Explain the actual implementation in your own words.

## 7:50–8:50 — Opportunities and limitations
“Two future improvements are virtualized rendering for very large task lists, so only visible rows are added to the page, and more durable asynchronous storage, such as IndexedDB, if the application grows beyond local storage. Monitoring is currently an hourly availability check, not a full error-reporting or real-user monitoring platform. The benchmark used a small number of repeated runs on one machine, so results can vary.”

## 8:50–9:20 — Conclusion
“This project helped me practice version control, automated tests, continuous deployment, monitoring and performance analysis. The current live application is version 1.0.2. Thank you for watching.”

### Recording checklist
- Record for 8–12 minutes; this script is paced for approximately 9–10 minutes.
- Keep your face visible while sharing the screen and speak in English.
- Show your repository, CI/CD workflow, live application, monitoring run and performance comparison.
- Explain the implementation and results in your own words. Do not claim the video is included until you record and save it.
