Q1: An issue highlight the changes needed in the code in the repo with clear definitions on what need to be done like context, acceptance, result and what not to be expected. A pull request helps connect the raised issue which will allow peer review and discussion among collaborators before merging it onto main. This ensure traceability across all file changes.



Q2: It happen because same file from both branch are modified in the same line with different text or content. Git couldn't decide on its own which version to merge so it resorts to manual override for manual conflict resolution. Reducing it would just always pull the latest repo from the main and clear communication on who is editing what files.



Q3: No checkpoint that causes a feature to break or something breaking. Traceability is impossible as it losses what approved changes, the feedback, what causes it to fail. In the end, the main branch is too unstable to maintain.

