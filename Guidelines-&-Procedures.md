# Guidelines & Procedures
_Here are Team BlackBox's guidelines and procedures. Information will be updated as necessary. Some images may appear compressed._
## General Guidelines
* PRs are to be taken over by a different developer if they’re past their QC deadline.
* Otherwise, PRs require TWO developers to approve before merging unless agreed otherwise.

## Scrum Status Updates Guideline
Submit the following for asynchronous Scrum status updates reporting to the #b-scrum channel on CollaborAITE:
* 1-2 sentences about where you are at with what you're working on.
* Any current obstacles and what's being done to tackle them. 
* What you plan to work on next.

_Example:_<br>
_**XX/XX/2026 Scrum Status Update**_<br>
* _**Currently:** Reviewing notes & [_issue with_] task that's being held up._
* _**Obstacles:** Need to figure out where to start on [_blank_] issue. Going to look over past entries to compare._
* _**What's Next:** Discuss next steps on [_blank_] task in impromptu meeting and revise the last part of [_blank_] deliverable._

## GitHub Documentation Guideline
Remove ___**ALL**___ of the following PII before uploading assignment docs to the team's Repo "Documentation" _(see this [task](https://github.com/COS420-F25/F26-TeamB/issues/203) for a step-by-step)_: 
* Remove _**ALL**_ personal names 
* Internal links such as Google docs, CollaborAITE, etc. 
* Remove/delete _**ALL**_ comments
Allow PRs to be taken over by a different dev if they’re past their QC deadline
## Task Management Procedures
_The following are procedures on how to use the task management board, manage tasks, etc._
### Creating Tasks / Issues:
_See image reference below for highlighted items from the steps below._
1. Go to "[Issues](https://github.com/COS420-F25/F26-TeamB/issues)".
2. Add a simple descriptive title (i.e. "Problem Statement 1: Revise...", "'User Story' doc: Add 1 User Story") (see other "[issues](https://github.com/COS420-F25/F26-TeamB/issues)" for examples).
3. Add a description with further details, including any non-PII links, checklist, etc., whatever might help assignee & QC to understand the task.
4. Assign to the appropriate team member, if applicable.
5. Add the appropriate "Label(s)" field (e.g., "documentation", etc.), unless it's a task or bug (see next step). 
6. Add the appropriate "Type" field (e.g., "task" for tasks, "bug" for bugs, etc.), if applicable. 
7. Add the appropriate "Priority" field (e.g., "Urgent", "High", "Medium", or "Low" for relative matters).
8. Add the appropriate "Effort" field (e.g., "High", "Medium", or "Low" for amount of effort/work).
9. Add the team's [Kanban Project Board](https://github.com/orgs/COS420-F25/projects/23) "F26 TeamB" under "Projects".
10. Add the appropriate "Milestone" sub field. _("Deliverable X Quality Checking (QC)" for tasks being QC'd on or prior to T-96hrs. sprint deadline, otherwise "Deliverable X".)_ 
11. Click the "Create" button. **NOT DONE YET!**
12. Set the appropriate [Kanban Project board](https://github.com/orgs/COS420-F25/projects/23) column (e.g., "Todo/Sprint Backlog") on the "Projects: Status" dropdown or on the project board. (It is currently at "No status".)
13. From the "Projects" dropdown, choose the appropriate "Deliverable / Sprint" iteration (e.g., "D1") sub field.
14. Set the "Priority" sub field to the appropriate field (from the step above). _(Redundant for consistency and the only way for it to show up on the [Kanban Project board](https://github.com/orgs/COS420-F25/projects/23) & Sprint Backlog.)_
14. Set the "Start Date" (typically Sprint Planning day) and "End Date (ready for QC by day (T-96hrs. from deadline))" "Projects" sub fields.
15. For items to display in the Project Backlog (e.g., User Stories), set the "User Story" to "Yes" within the "Projects" sub field.
16. Set the "QC" sub field under "Projects" to the appropriate team member assigned to QC the task.
17. Set the "Dev QC" sub field under "Projects" to the appropriate team member assigned to QC the task, if applicable.
18. _If the task is not being addressed during the **current** sprint: Set the "User Story" sub field to "Yes" (so it shows up in the Product Backlog)._

<img width="1761" height="709" alt="An image of a GitHub task that highlights all the areas to be filled." src="https://github.com/user-attachments/assets/86829c43-e94b-4a7b-a16b-d1ac2071e49e" />


### Tasks / Issue Ownership:
_Note: See image references below. If tasks have the "hold" label on it, look to see what the hold is for and/or remove if task is ready to be worked._
1. Check mark any checklists ([task example](https://github.com/COS420-F25/F26-TeamB/issues/33)), if applicable.
2. Comment with **any** progress, as appropriate.
3. Move tasks / issues along the [F26 Kanban Project Board](https://github.com/orgs/COS420-F25/projects/23) to each appropriate column as progress is made (e.g., "Todo/Sprint Backlog", "In Progress", "QC", "Done"). _For closing tasks, see "[Closing Tasks / Issues](https://github.com/COS420-F25/F26-TeamB/wiki/Guidelines-&-Procedures#closing-tasks--issues)"._

<img width="1286" height="330" alt="An example of a task's description." src="https://github.com/user-attachments/assets/6c34fa70-6107-4ebe-b6d4-4bd434fea3d6" /><br>

<img width="878" height="269" alt="An imaging displaying examples of commenting progress." src="https://github.com/user-attachments/assets/a60d249d-84b9-452c-b811-84c3380c6cab" /><br>

<img width="1464" height="307" alt="Two displays of two ways of updating progress for a task." src="https://github.com/user-attachments/assets/79e7dc1a-0fb9-4795-bd82-128c461e8849" /><br>

#### Team Shared Calendar:
_The following is the shared team calendar for a visual display of task deadlines (see image and legend below)._
<img width="1173" height="219" alt="An image of a calendar example for tasks and a legend." src="https://github.com/user-attachments/assets/92ee2c6a-a232-4a29-9e8e-a5576ddac10f" />

### Closing Tasks / Issues: 
**When a task / issue is complete, perform the following (see image reference above):**
1. Comment on the task / issue with a link to the commit or document that resolved it, if applicable. _(When you make a commit message, if you include in the commit message "Fixed #X", issue #X will be automatically closed and linked to the commit.)_ 
2. Click on "Close issue".
3. Move the task / issue to the appropriate column on the team’s [Kanban Project Board](https://github.com/orgs/COS420-F25/projects/23) (e.g., “_Done_”), if not automatically done by GitHub when selecting "Close issue" _(see third image down under "[Tasks / Issue Ownership](https://github.com/COS420-F25/F26-TeamB/wiki/Guidelines-&-Procedures#tasks--issue-ownership)"_.
4. Check that the task / issue is in the "Deliverable X" milestone _(see "[Prepping for a QC Request](https://github.com/COS420-F25/F26-TeamB/wiki/Guidelines-&-Procedures#closing-tasks--issues)" (below))._

<img width="1630" height="387" alt="An image showing examples of closing ticket comments and how to tell if it is closed." src="https://github.com/user-attachments/assets/8c6eaef5-1dd8-4beb-afb3-e9d33c03e240" />

#### Task Deletion:
**For tasks / issues that will not be addressed or were made in mistake, do **not** delete them! Instead, do the following:**
1. Mark with the appropriate label (e.g., “duplicate”, “not valid”, “wontfix”).
2. Leave a comment on the task / issue for the reason for closure. _(Note: If duplicate, add the link to the ticket that was duplicated, as such "Closing as duplicate of #XX...". (See [example](https://github.com/COS420-F25/F26-TeamB/issues/136#issuecomment-6093099509).))_
3. Close the "issue".
4. Move the task / issue to the appropriate column on the team’s [Kanban Project Board](https://github.com/orgs/COS420-F25/projects/23) (e.g., “Done”).

## QC Policy Procedures
_The following are procedures on QC task execution._<br>

### Viewing QC Overview:
To view an overall list of those assigned as a QC or Dev QC team member, see the "[QC](https://github.com/orgs/COS420-F25/projects/23/views/6)" and/or "[Dev QC](https://github.com/orgs/COS420-F25/projects/23/views/10)" tab(s) on the [F26 TeamB Project Board](https://github.com/orgs/COS420-F25/projects/23). *Note: These tabs reflect those assigned as a QC or Dev QC team member on tasks in the "QC" and "Dev QC" sub fields under the "Projects" field, respectively.*

<img width="1065" height="258" alt="Displays an example of a GitHub Project Board 'QC' and 'Dev QC' tabs where a name is listed and their assigned tasks associated with 'QC' and 'Dev QC'." src="https://github.com/user-attachments/assets/10719051-9782-4a2b-bc1e-286bbca09a9e" />

### Prepping for a QC Request:
The task owner will do **ALL** of the following to ready their task for a QC request (see image reference below):
1. Comment on their task with the **describing the work completed** (e.g., 1-2 sentences, bullet points) with a **commit #** [_link, if possible_] and/or **the document name** [_no internal link_] that “**resolved the issue**”. _(This is so the QC team member knows where to find the work.)_
2. Move their task to the “Quality Checking” column on the [F26 Kanban Project Board](https://github.com/orgs/COS420-F25/projects/23). _(See "Flow of Tasks" image reference above.)_
3. Change the task’s milestone from "Deliverable X Quality Checking (QC)" to "Deliverable X" (from step #10 under [Creating Tasks / Issues](https://github.com/COS420-F25/F26-TeamB/wiki/Guidelines-&-Procedures#creating-tasks--issues)).

<img width="1312" height="730" alt="Displays examples of each QC requesting steps with highlighting and steps stated." src="https://github.com/user-attachments/assets/a66c59fd-938a-453b-bbf7-4b1b005e8bb3" />

### Requesting a QC Review:
The task owner will do **both** of the following when requesting a QC review:
1. A ping on their task needing the QC, either with the progress update comment (see step above) or in a separate comment (_i.e. “@X, task ready for QC"_) (see [example](https://github.com/COS420-F25/F26-TeamB/issues/29#issuecomment-5978270065)).
2. **And** a message in the CollaborAITE #B-general channel pinging the task owner _(i.e. “@X, XX task ready for QC”)_.

### Leaving QC Feedback:
QC team members will leave feedback via one of the following:
1. Comments on the Google doc.
2. On the pull request (PR) in a comment (for commits & merges).

<img width="993" height="301" alt="Displays Google doc comment and GitHub pull request comment examples." src="https://github.com/user-attachments/assets/6b72e199-e721-4392-8224-315a5ee77be9"/>

### Completing a QC Task:
The QC team member performing a QC on a task will do **both** of the following when finished with their QC:
1. Ping the task owner on their task in a comment _(i.e. “@X, feedback given”)_ (see [example](https://github.com/COS420-F25/F26-TeamB/issues/29#issuecomment-5983716356)).
2. **And** a message in the CollaborAITE #teamB-general channel pinging the task owner _(i.e. “@X, QC complete”)_.