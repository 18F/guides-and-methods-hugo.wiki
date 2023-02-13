This is an outline of the technical sections:
* Why Hugo?
* Getting access
* ADRs
* Checking Performance
* Best practices
* Prototypes demonstrated (loose, performance test, new IA)
* Creating new pages
* Creating new sections
* How the navigation works
* Running accessibility checks
* Roadmap to production
* CMS Research

# Getting Access

## Repository Access
All  of the repositories are public, so you can access each one by going to the GitHub link listed in the [18F guides index 🔐 ](https://docs.google.com/spreadsheets/u/0/d/1qANYlQOgwwjuut4OofNE761Z6SKKYC8TJyYrwD5P6hU/edit). (?Double check if you need a GitHub account to see files and PRs. If so, add those instructions.) 
To make changes to content or code (known as “write access”), ask…should this be Claire or Anne? Or both?
Preview links
If you’re asked to review a change (also known as a “pull request” or a “PR”), visit the Federalist Preview link to see the proposed changes. At the bottom of a PR, click on View details > federalist/build > Details. Also, share these URLs when you’re asking for feedback or approval on a change. You do not need a GitHub account to view a preview link.

## Federalist preview URL

## Local development
Existing sites
See each repository’s README.md to get started locally. Minimum system requirements are Ruby, Bundler, and Node Package Manager (NPM).
Hugo prototype
See repository README.md 
Federalist build history and logs
Request to be added to the federalist-users group. You can ask in the #federalist-support channel in Slack or fill out the [Contact | Federalist](https://federalist.18f.gov/contact/) form. 
Accept the Federalist invitation. You should receive it by email. Or go to: https://github.com/orgs/federalist-users/invitation.
Log into your FederalistApp dashboard at https://federalistapp.18f.gov/sites. Click the Add site button and enter the guide’s repository url.
Once added, you should see the repository in your list of managed sites.
Now, you’ll have access to the Federalist build logs and preview urls.

Federalist Dashboard list of sites
Site build history with logs


## Analytics
[How analytics work for the Guides doc](https://docs.google.com/document/d/1A4bOjm4fNF40JYt2dvkvyAUl2XsE6fYC5_6ajxvoq_s/edit). [Recording here](https://drive.google.com/file/d/1EWOMJXockNhZa3kJI8pzVfwa-iR62U4Q/view?usp=share_link).
DAP
GA4
Search.gov Results
Email ___ for access. Once you have access, log in and look up the name of the site.
## Touchpoints

## Migrating to cloud.gov Pages
Organization, Managers and Users
If you’re an organization manager, you can add users and assign them roles of manager or user. You’ll need their id (for example, mine is 902). 
Sandbox Environment
Sandbox is an org – used under my github account, not under 18F repo
Update webhooks
Go to Settings > webhooks
Click Add webhook
Enter Payload URL: https://pages.cloud.gov/webhook/github
Select application/json as the Content Type
Cloud.gov Pages team will provide you with Secret
Keep the rest of default settings and click Add webhook to save changes.
If successfully added, you’ll notice a check icon in front of the webhook with the label “Last delivery was successful.”

Successful webhook addition

Manage webhook settings
Branch protection
Settings > Branches
Apply to main branch. Branch protection rules > Require branches to be up to date before merging: pages/build
Once this settings is updated, you’ll the the build status under “View all checks”

## Notifications
Manage your notification from your Pages dashboard.
Keeping your repository healthy 
Not just about the latest versions of dependencies, helps keep your site safe with the latest security updates. Dependabot alerts, you should receive email notifications. Dependabot will create a new branch and a pull request but you have to merge it into the main branch.
Regularly merging in dependabot updates prevents your repo from being “frozen”. Also, having outstanding pull requests is just a bad look. These are public repositories.
Make sure you enable branch protection and apply the following to your `main` branch: 
Minimum setup
Require a pull request before merging
Require approvals (at least one)
Require status checks to pass before merging
Security – security/snyk (TTS) 
Accessibility – ??? (pa11y)
Build deployment – pages/build (cloud.gov) 
If you don’t feel comfortable doing this yourself, submit a #help-wanted ticket via slack.

# Architectural Decision records
Guides Team - Using Architectural Decision Records (ADR)	
Workflow for new records 
Add here as status Proposed https://github.com/18F/guides-and-methods-hugo/tree/main/doc/adr 
Review in team cowork or other ceremony.
One other person changes Status to approved and removes ‘proposed’ tag
Prevent auto-archiver
Add the topic `maintained` to a repo to prevent the repository from auto-archiving it.