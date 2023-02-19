## Where the content is

In this GitHub repository, find content organized by section under `content/en` folder, or use the GitHub search feature to find the file. All content files end in `.md` for Markdown. 

🤓 **Fun fact**: Hugo also supports Emacs Org-Mode, AsciiDoc, RST and Pandoc [content formats](https://gohugo.io/content-management/formats/#list-of-content-formats).

For this prototype, multi-language support is enabled: `en` and `es` (English and Spanish) folders. Within that directory, it’s in the structure of the information architecture. Section 1, 2, for right now.

_[Screenshot directory of the folders]_

## Updating content from the GitHub UI 

Once you've navigated to the page you want to edit, cick on the ✏️ edit pencil in top right of the document. 

_[screenshot]_

At the top of the document between the three dashes at the top of the document, is the _front matter_ where we see our page options, including **Title**. Most of the options are Boolean values, so turn them on or off typing `true` or `false` there.

Changing the document title here will show up throughout the site. Even if the page appears in different types of navigation, such as the main navigation or side navigation: the change once, change everywhere principle is applied here.

After the _front matter_, the actual content appears, which is all in Markdown. Read the GitHub docs for a [tutorial in Markdown](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax).

After making changes, scroll down to the bottom to the Commit changes box. Give it a meaningful commit message to show what you’ve done. Then select **Create a new branch for this commit** to start a pull request. This will create a new branch after you click **Propose Changes**. 

💡 **Governance tip:** When naming branches, leave your username at the beginning of the branch name, but rename the end from `patch-1` to a meaningful description, using dashes between words.

_[screenshot]_

On the next screen, it will say “Open a pull request” at the top. This should contain an issue template, prepopulating the comment section with instructions about what to include (often asking for things like what was changed and why, preview URL which you may leave blank for now, or a few other items).
Clicking Create pull request will generate a preview URL. Select who to review on the right: the current team should have a standard about who to add.

After clicking Create pull request, you’ll see the page for the Pull request. Scroll down to make sure that all checks have passed. Click on Show all checks: you’ll see cloud.gov Pages built, saying build is complete, and for the Preview URL, click Details to see the version of the page with what you changed in its new branch. 

Check your work, then copy the URL of that page, and go back one page to the Pull request itself, and edit your pull request (top right above your message) to add the Preview URL to the body of the pull request itself. When clicking into the Pull request tab at the top, you can then see the list of Pull requests which should now include the one you just created.
It will be waiting for approval until someone reviews it and merges it into the main branch. At least one approving review is required, and all checks must pass (though admins may be able to bypass this —though typically shouldn’t). Only after that will it be viewable on the main site. 

The Check process now uses GitHub actions, but in the future may decide on using CircleCI. Security, dependencies, accessibility should fall under the Checks in all Pull requests. The Preview URL won’t be generated until the last check completes, which is all part of the build. Hugo typically has seconds of build time rather than minutes.
Make content changes. 

Attach files by dragging and dropping, selecting or pasting them.
Save your changes by clicking the Commit changes button. This will create a new branch for this commit to start a pull request.
The `guides-admins` group is set as the default reviewers.
Preview your changes using the cloud.gov Pages preview link.
[front matter: turning on and off options. Mentioned earlier ([link here](https://docs.google.com/document/d/1FZLIN7kgF69Mp_cpr2aEz1wsE2YtphJbPw9G2UJLU04/edit#heading=h.l53lsebr55lq))]

## Reviewing pull requests

Go to the pull request page, click on the Preview URL to review and/or switch to the Files changed tab to look at the Markdown that has changed and make sure there are no mistakes or changes you would recommend. If there are, the reviewer may make the change, the reviewer may just use a GitHub comment about what the change should be, the reviewer may Slack the originator to talk about it (or otherwise discuss), or otherwise ask the originator to make the change. If no changes are necessary, you can just click Approve and add a comment to that effect: often “LGTM” for “looks good to me.”
After you have done a review, added your comment and clicked Approve, the next step would be to Merge that branch. 
Each team may decide differently if they want the requester or the approver to make the changes and/or do the merging which will make that change live. That should be a governance decision and done in a standard way. We recommend the reviewer do the merging and deleting of the branch.
In this repository, you can’t Merge without checks passing — this is a setting at the repo level.

[Comment
Submit general feedback without explicit approval.

Approve
Submit feedback and approve merging these changes.

Request changes
Submit feedback that must be addressed before merging.]

Expect to see:
[​​Changes approved
1 approving review by reviewers with write access. 
1 approval
All checks have passed
1 successful check
This branch has no conflicts with the base branch
Merging can be performed automatically.]
If there’s a drop-down, the default “Create a merge commit” is what you want: just don’t click the dropdown arrow and use Merge pull request.
The next message will default to the proposed change text: you can just leave that there and click Confirm merge.
A successful result will show “Pull request successfully merged and closed
You’re all set—the ‘new’ branch can be safely deleted.” and you’ll get an email confirming. 
Delete your branch once it has been successfully merged. (part of Keeping your repository healthy) This is the responsibility of the person doing the merge. After doing that, you should see “deleted the ‘new’ branch now”

## Creating new pages

Until we implement a content management system, creating new pages manually. Using the GitHub UI, navigate to section within the  `content` folder.  click `Add new`  to create a new markdown page. Add the following as front matter:
```
---
title: "New page"
breadcrumb: true
inpagenav: true
sidenav: true
categories: "Buy better"
tags: [accessibility, methods]
---
```
We also created a  `default` archetype to make it easier for engineers to create new pages prepopulated with front matter. 
Run the following command via the command line from root: 
`hugo new <SECTIONNAME>/<FILENAME>.<FORMAT>`
The above command invokes the `archetypes > default.md` template to create a new page with the `basic` content type, adds a `title` front matter variable, and sets the `title` value to a string of text from the file name. 
For example, if we have want to create a new page called My First Page under Section1, run the following command: 
hugo new section1/my-first-page.md
Creating new sections
Currently, we can only create new sections from the command line using the following command from root:
`hugo new --kind section-bundle <SECTIONNAME>`