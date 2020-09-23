23-Sep-2020, KAB

General observations (no particular order; my opinions)

* Meeting times and attendance probably need to be flexible.  Meeting minutes can help keep track of what was discussed.
  * We were able to keep to a single Daily meeting time during Sprint 1, though.
* Scrum team members need to understand that each Sprint will be focused on a limited set of deliverables, and those may not be directly connected to other things that we are working on (or want to work on)
* It may sometimes be hard to resist the temptation to rush ahead with an implementation (reasons not to do so: needed discussions, assignment of work, waiting on a component from another Team member)
* We haven’t yet understood how to interface with asynchronous but related development.  Features in a separate package are probably straightforward (probably Sprint boundary), but asynchronous changes to the repo under development need more thought.  
* I believe that it is currently important for the Product Owner to also be part of the Scrum Team (developers).  When team members are new to the DUNE DAQ environment and the modified-Scrum development model, the P.O. has to be able to contribute.  This does not relieve the P.O. from the usual organizational and interfacing-with-Stakeholders responsibilities.
* Sprints may need to have a few days between them to allow for Retrospective and Planning meetings to take place, given our locations in different time zones.
* Reminder that it is important to list the goals of whatever sample applications will be part of a Sprint.
* Ideally, the P.O. or Scrum Manager would describe the needs of the subsystem pieces under development, the interfaces to other parts of the project, the history of previous choices, and technical details like the build environment before a Sprint starts, but the reality is that these might need to be discussed as we go in the Daily meeting or in dedicated meetings.
  * In Sprint 1, we were successful in including these sorts of background discussions in the Daily meeting while still keeping that meeting under 1/2 hour.
* At the beginning of a project, it may be a little hard to come up with parallel work because we are building pieces that depend on each other.
* It’s not yet clear how useful the modified-Scrum documentation that we created in Sprint 1 (e.g. Scrum Board) is to the full Scrum Team.
* Being in different time zones makes things harder.  Good communication and planning can help avoid bottlenecks.
* Should we be creating/assigning dedicated “learning” tasks, or is learning better handled as part of delivering something?
* We will continue to learn which aspects of the development model we want to prioritize.  For example, should deadlines be very firm?  if so, then roles might need to be more flexible (to allow people to step in to help get things done).

Choices that we made:
* Using Slack for communication (along with Issues, Pull Requests, emails, Daily meetings, etc)
* Using branches and Pull Requests to manage development.  A second developer needs to validate changes and approve a Pull Request.
