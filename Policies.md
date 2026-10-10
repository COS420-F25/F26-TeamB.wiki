# Policies
_Here are Team BlackBox's policies. Some information may be redacted for privacy reasons. Information will be updated as the team moves communication platforms and other necessary changes._

## Communication Policy
* See the "Team Schedule" for scheduling times, deadlines, and meeting information ([Home Wiki page](https://github.com/COS420-F25/F26-TeamB/wiki#team-schedule).
* All members are expected to submit Scrum status updates before their scheduled deadlines on the applicable days. See [Guidelines & Procedures](https://github.com/COS420-F25/F26-TeamB/wiki/Guidelines-&-Procedures#scrum-status-updates-guideline) for submission guidelines. 
* Members should have the Discord app installed on their mobile devices with notifications set up for the Discord group chat and DMs with teammates; all real-time & important information is communicated in the Discord group chat.
* Members shall check Discord group chat at minimum twice per day and direct messages from the PM / Co-PM at minimum once per day. During encroaching deadlines, members are expected to respond more often / quickly.
* Ping members as necessary and use "@everyone" for important or urgent matters in the Discord group chat. Avoid unnecessary or excessive pings.
* Members are expected to acknowledge "@everyone" pings and announcements by the PM, Co-PM or Lead with a ":thumbs up:" reaction to confirm the message has been seen and read. 
* When members are not directly named / pinged in the group chat for posted questions, anyone is free to respond. Those who know the answer should respond firstly. Questions directed at a specific member or their area of expertise / responsibility should be the one to address it. 
* Members should have the GitHub app installed on their mobile devices with notifications set up for receiving/being pinged on tickets (e.g., to QC, to let someone know QC is complete). 

## Meeting Policies
### Meeting Documentation:
* All documentation (Meeting Notes, Agendas, Updates, Scrum Participation Reporting, etc.) is archived in "Meeting Notes & Agendas Archive" on Google Docs _[redacted link]_ within 24 hours and on the [Meeting Notes & Updates](https://github.com/COS420-F25/F26-TeamB/wiki/Meeting-Notes-&-Updates) Wiki page within 48 hours.
* Meeting Agendas will usually be posted the day prior to a meeting, but no less than 2 hours prior in the Discord group chat. 
* Members shall review the Meeting Agenda prior to meetings and any other posts thereafter.
* After submissions for assignments, deliverables will be archived on GitHub with PII & relative information removed in accordance to [GitHub Documentation Guideline](https://github.com/COS420-F25/F26-TeamB/wiki/Guidelines-&-Procedures#github-documentation-guideline).

### General Expectations:
* Members are free to bring up topics as needed during meeting, however, time-consuming troubleshooting or collaboration should be left to toward the end or schedule a meet up as needed. 
* Members shall take initiative in scheduling meet ups with the respective team members as needed outside of regular meetings.
* It is expected that members keep the scheduled flex times / overflow available when during encroaching deadlines.

### Attendance | Schedule Changes:
* Attendance is recorded during synchronous meeting and logged in the Meeting Notes (see [links](https://github.com/COS420-F25/F26-TeamB/wiki/Policies/_edit#meeting-documentation) above).
* Members are expected to attend regularly scheduled meetings, unless due to changes outside their control which should be communicated with the team in the Discord **group chat** immediately. 
* Absent members are expected to check Discord group chat and DMs by end of day post hold-ups. It is expected they review and address anything missed.  

## Task Management Policy
* Tasks will be assigned during Sprint Planning meetings. Members shall manage ownership of their tasks by updating their progress, and closing them out when complete after QC feedback and task revisions are satisfactory (see [Quality Control (QC) Policy]() below).
* As progress is made on a task, add a simple comment stating what work was done each day (see[ Guidelines & Procedures](https://github.com/COS420-F25/F26-TeamB/wiki/Guidelines-&-Procedures#tasks--issue-ownership)).
See [Quality Control (QC) Policy]() (below) for QC needs.
* When available, members should proactively take open tasks or check with the team rather than wait for a task to be assigned.
* Members should bring **any** task hold-ups (i.e. issue, obstacle, frustration, confusion) to the team or an appropriate team member to help address it by end of day of hold-up.
* If tasks feel too large or the workload feels uneven, members should raise concern immediately.

### Quality Control (QC) Policy:
* Tasks that need QC will be assigned to a minimum of one QC team member upon task creation (see step #14 under [Creating Tasks / Issues](https://github.com/COS420-F25/F26-TeamB/wiki/Guidelines-&-Procedures#creating-tasks--issues) to see which team member is assigned). _(Secondary QC team members will typically be a lead.)_
* Task due dates reflect when tasks need to be ready for QC. Typical due dates are set for a minimum of T-96hrs. prior to the deliverable’s due date.
* QC team members will review the task owners work against the task’s description for the rubric information (i.e. checklist), leaving feedback via one of the following:
1. Comments on the Google doc.
2. Or on the PR in a comment (for commits and merges).
* When a task is ready to be QC reviewed, the task owner will do all of the following:
1. Comment on their task with the **describing the work completed** (e.g., 1-2 sentences, bullet points) with a **commit #** [_link, if possible_] and/or **the document name** [_no internal link_] that “**resolved the issue**”. _(This is so the QC team member knows where to find the work.)_
2. Move their task to the “Quality Checking” column on the [F26 Kanban Project Board](https://github.com/orgs/COS420-F25/projects/23).
3. Change the task’s milestone from “DX QC” to “DX” (see step #8 under [Creating Tasks / Issues](https://github.com/COS420-F25/F26-TeamB/wiki/Guidelines-&-Procedures#creating-tasks--issues)).
4. _See the next step._
* Task owners will inform their assigned QC team member via _**both**_ of the following when ready for QC:
1. A ping on their task needing the QC, either with the progress update comment (see step above) or in a separate comment (_i.e. “@X, task ready for QC"_) (see [example](https://github.com/COS420-F25/F26-TeamB/issues/29#issuecomment-5978270065)).
2. **And** a message in the Discord group chat.
* When the QC is done, the QC team member will communicate with the task owner in the exact manner as in the step above with a comment such as, _“@X, feedback given”_.
* The two steps above will repeat until satisfaction is reached between the task owner and their QC team member before the task can be closed out.
* When all feedback has been corrected by the QC team member (if minor fixes) and all revisions finalized, the task can be closed (see [Closing Tasks / Issues](https://docs.google.com/document/d/1J_JPpquzq5f-yWmhva7fVLJEXPR-YujiMLy8O7DaJN4/edit?tab=t.bo7avjn3pig3#heading=h.m3wam04pk1x2)).
* All software QC’s will be conducted by dev leads (see [Development Policy]() below).
* At T-48hrs. prior to the deliverable’s due date, the appropriate leads (e.g., PM, Dev Lead) will conduct a final QC to ensure consistent and cohesive look (i.e. formatting, flow between sections) for submission.
* Outstanding tasks past QC after T–96 hours deadline are flagged during Sprint Review.

## Development Policy
* All merges and pull requests must be reviewed by at least **two** developers before being completed (Copilot or any other AI does **not** count). Developer rank does not change the number of reviews required.
* AI generated code blocks/snippets **must** be noted as such for further review by the team.
* Defects must be resolved whenever a pull request with said fix/feature is merged. If the issue is not resolved within 24 hours, the issue will be escalated.