You can choose between two different sources to start the translation process:

### 1. Translating from repository source files

Add new text resource to translate with Transifex:

- Create the JSON key:value pair on English resource file. It is recommended to have an empty translation on the target languages.
- Copy the same key:value pair to the target language/folder
- Push it to the repository master branch, content will be automatically loaded into Transifex engine
- Wait to the Transifex engine to make translation and generate the pull request on Github
- Review and merge the incoming pull request to the master branch 

Add existing translations that should be corrected or modified

- Locate the corresponding target language file and add the JSON key:value pair with empty string ("")
- Push it to the repository
- Wait to the engine to make translation and generate the PR
- Review and merge the incoming pull request to the master branch 



### 2. Translating directly at Transifex UI

- Navigate to project sidebar > Resources
- Select the file you want to translate:
![file selection](https://cdn.transifex.com/docs-images/editor_filters_resources.png)
- Pick the target language:
![select lang](https://cdn.transifex.com/docs-images/editor_filters_1.png)
- Start editing the strings you want:
![editor](https://cdn.transifex.com/docs-images/editor_filters_untranslated.png)

At this point, you can either:
  - Manually edit the translation
  - Hit the "Machine Translation" button to force it

By saving this edit a pull request will be fired to the source repository.


### 3. Preventing re-translations and string lock

If you want to prevent any re-editing, machine translating or just want to force a string to stay untranslated, you must set it to `REVIEWED` and Transifex will ignore it. _It is recommended to start the translation and review mark as soon as the file is synced with Transifex in order to avoid the automatic translation_.

### 4. Modify/correct previous translation

In the case of machine translation is not accurate you can reedit the entries with previous text from sources or check in the `history` tab to get the original text. Once the edit is finished and saved you must press the `REVIEWED` button as stated on step #3 in order to avoid future editing.


### 5. Notifications for new strings available to translate

Navigate to `User settings > Notification settings > Project & Language Activity`

You can set on your profile several options to get notified by email,

* When resources are added or removed from projects
* When new content is detected for a live project
* When a file has been 100% translated in one of its target languages
* When a resource file is updated or autofetch for a resource failed.


***

# Appendix 

### Resources translation statuses

There are several status for each resource:
![image](https://cdn.transifex.com/docs-images/colorcode_Editor.png)

* Untranslated: original strings that comes from source repository.
* Translated: newly translated either by manual or machine edition.
* Reviewed: text previously translated and marked as reviewed by an editor, it could be done by the same original translator but it is recommended to be achieved by another one in order to ensure a higher translation quality. Once a string in Transifex has been marked as reviewed, it can't be edited by translators.
**Only Admins, Project Maintainers, Language Coordinators, and Reviewers can review strings and edit strings that are reviewed.**

* Proofread: text previously reviewed and marked as read by some native speaker or QA team member. Proofreading is an optional final step of a translation workflow and can be set on the project configuration panel.

_By default, projects in Transifex follow a two-step workflow: translate and review._