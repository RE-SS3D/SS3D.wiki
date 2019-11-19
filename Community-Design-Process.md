The community design process explains how features are created, developed, and integrated into SS3D. The process needs:
- Community involvement so features reflect what the community wants
- Rigorous development that ensures a quality application
- Distributed roles so work is done quickly

# Feature Development

Feature development has two stages: design, and implementation. We start with feature ideas, which have few details and are prioritised based on community desire. Someone will take this idea, design it with community involvement, and write up a page about it on this wiki. This 'proposal' is then opened for community submission from anyone, and ultimately voting to accept it, at which point the design is finished.

Implementation starts with designed features placed into a 'future backlog', ordered in terms of priority. A feature ready to be worked on is split up into a series of implementable tasks placed into the 'current backlog'. Anyone can take a task in the 'active backlog' and start working on it [using the normal GitHub PR process](https://gist.github.com/Chaser324/ce0505fbed06b947d962). Tasks are then reviewed by a Developer and merged into the project.

To see what this looks like, look at our GitHub project board: There are 8 columns that represent each of these stages.

## Example of the Project Board

| Feature Ideas | In Design | Design Review | Future Backlog | Current Backlog | In Impl. | Impl. Review | Done |
| ------------- | --------- | ------------- | -------------- | --------------- | -------- | ------------ | ---- |
| Multiple levels | Combat (assigned to Milly) | Gravity (assigned to Dhyr, in-vote) | Health | Inventory 2 - Clothing & Pockets | Limb Severing (assigned to Connie) | Airlock Opening (impl. by maxyo, review assigned to Eiko) | Inventory 1 - holding object |
| | | | | Inventory 3 - External Containers | | | |

Note that in this example, the Inventory feature has been split up into 3 inventory tasks, which should be implemented separately.

## Voting and Discussion

All voting and discussion will occur either on the community Discord, or the wiki proposal page.

# Roles

There are only two roles that matter in SS3D:

## Community Members

Everyone is a community member, and all community members can give their opinion on proposed features, vote on proposed features, request to design features or implement tasks, request new features.

## Developers

Developers are proven contributors to the project that are trusted with maintaining the project quality. Any developer can review Pull Requests, and assign users (including themselves) to write up designs or implement tasks.

Whilst ultimately it is up to Developers whether or not to assign someone to write up a design or implement a task, they need a good reason NOT to assign you if you ask them directly.

# How to Contribute (A step by step guide)

To create and/or work on a design:

1. (if feature idea not listed,) petition community and developers to add your feature idea, with enough support it gets added
2. Ask a developer to assign you to writing up the feature (they should say yes unless they have a *very* good reason not to).
3. Write up a [Feature Proposal] page on the GitHub wiki.
4. Notify a developer that you have finished the proposal, they will open it for community discussion and then a vote.
5. If the submission is rejected, don't worry! Changes to the proposal will be requested, the proposal will be placed back into 'in design' and then the proposal can be re-submitted for community discussion
6. Once the submission is accepted, congrats! Your design will be placed into the backlog, and eventually split up into tasks to implement.

To implement a created design:

1. Look for a task in the 'Current Backlog', and request a developer assign you to it they should say yes unless they have a *very* good reason not to)
2. Work on the task in your own fork <https://gist.github.com/Chaser324/ce0505fbed06b947d962>
3. Submit a PR for the task, which will be reviewed by the developers
4. Work on any changes requested by the developer/s reviewing your task
5. Once the task is submitted, your change will be in the project!