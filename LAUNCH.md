# Launch checklist

Nothing has been published. "Owner" means the founder. States are: not started, drafted, blocked, done. Update this file as work is completed.

This file and the rest of this repository become public when it is pushed.

## Checklist

| Item | State | Who |
|---|---|---|
| Organization documents and issue forms | Drafted; owner approval needed | Owner |
| Founder name and contact address | Done; the address is temporary until the lab has a domain | Owner |
| GitHub organization `farabi-labs` | Done | Owner |
| Transfer of `farabi` | Done 2026-12-24; PRs #6 and #7 merged to `main` (`f126a34`), repo now at `farabi-labs/farabi` | Owner |
| `.github` repository published | Not started; needs approval and the transfer | Owner |
| `farabi-research` repository published | Not started; needs content approval | Owner |
| Hugging Face organization `farabi-labs` | Not started | Owner |
| Research agenda | [RESEARCH CONTENT: current state and link] | Research agent drafts, owner approves |
| Roadmap | [RESEARCH CONTENT: current state and link] | Research agent drafts, owner approves |
| FTR-001 | Not published. [RESEARCH CONTENT: title, current state and link] | Research agent drafts, owner approves |
| Experiment records | [RESEARCH CONTENT: list of records and current state] | Research agent drafts, owner approves |
| Website | Built in a separate local repository, `farabi-labs/website`; not deployed; tagline, mission and video approved | Owner approves and publishes |
| Soundtrack | Drafted; included in the launch video, rights not recorded | Owner |
| Launch video | Drafted; on the unpublished website, rights not recorded | Owner |

## Decisions before starting

1. Approve the policies, especially maintainer review and corrections in `GOVERNANCE.md`, and AI disclosure in `AUTHORSHIP.md`.
2. The contact address is temporary until the lab has its own domain. When it does, replace it everywhere: `grep -rnF 'rayyan.aquino26@gmail.com' .` here and in the website folder.
3. Check the commit author names and email addresses in every repository with `git log --format='%an <%ae>' | sort -u`. They become public with the history. To keep an address private, this must be dealt with before the first push.
4. Check the copyright line at the end of `LICENSE`.
5. Choose the licence for reports, website text, video and music. Apache-2.0 is confirmed only for `farabi`.
6. Decide whether this checklist should be public. Deleting it later leaves it in the Git history.
7. Decide where the website is hosted. Three repositories are planned; a separate website repository would be a fourth.

## Owner's steps, in order

### 1. Create the GitHub organization

1. On GitHub, open your profile picture menu, then **Settings**, **Organizations**, **New organization**.
2. Choose a plan and use the name `farabi-labs`. If the name is refused, stop: it appears in links throughout these documents and the website.
3. Turn on two-factor authentication for your own account if it is off.
4. Keep the recovery codes somewhere safe. There is only one owner, so losing that account means losing the organization.

### 2. Prepare to transfer `farabi`

GitHub's documentation says the following about a transfer:

| Subject | Effect |
|---|---|
| Issues, pull requests, wiki, stars, watchers, commits | Transferred. |
| Issue assignees | Kept for members of the organization; others are cleared. |
| Links and Git commands | Old web links, `git clone`, `git fetch` and `git push` redirect to the new location. |
| Redirects | **Permanently deleted if a new repository or fork is created at the old location.** Do not reuse `ray-aqno/farabi`. |
| Existing clones | Keep working through the redirect. GitHub recommends updating the remote address. |
| GitHub Pages address | Not redirected. |
| Webhooks, secrets, deploy keys | Stay with the repository. |
| Packages | May move or lose their link to the repository, depending on the registry. |
| Private repositories | On a free organization, features such as protected branches and Pages are lost. |
| Old name | GitHub may retire it permanently if the repository was heavily cloned or used as an action. |

For Actions and apps:

- **Workflows.** The organization's Actions policy applies. A policy that allows only the organization's own actions blocks even GitHub's `actions/checkout`. Look for `ray-aqno` in workflow files.
- **Cloud sign-in from Actions (OIDC).** The identity in the token includes the owner, and transfers after 15 July 2026 use a new format with owner and repository IDs. Any cloud trust rule must be updated.
- **GitHub Apps** are installed on an account. The transfer documentation does not say what happens to an app installed on the old account. Expect to install each one on `farabi-labs` and give it access to `farabi`.
- **OAuth apps.** New organizations restrict them by default, so each may need owner approval.
- **Not covered by the pages checked:** Actions history and caches, environments, self-hosted runners and rulesets. Record these settings before the transfer and compare them afterwards.

Before continuing:

1. Write down the repository's visibility, branch rules, Actions secrets, environments, runners, webhooks, deploy keys, Pages settings, packages and installed apps.
2. Make a backup: `git clone --mirror https://github.com/ray-aqno/farabi.git`. This does not include issues or pull requests.
3. Make sure no workflow or release is running.

### 3. Transfer `farabi`

1. In `ray-aqno/farabi`, open **Settings**. At the bottom, under **Danger Zone**, choose **Transfer**.
2. Choose **Select one of my organizations**, then `farabi-labs`. Keep the name `farabi`.
3. Read the warnings, type the repository name and confirm.
4. In each local clone, run `git remote set-url origin https://github.com/farabi-labs/farabi.git`, then `git fetch`.
5. Open the old address and check that it redirects.
6. Compare the settings with the list from step 2. Install the apps again where needed.
7. Run one workflow and check that it passes.

### 4. Publish `.github`

1. Finish the decisions above, commit the changes and read every file once more.
2. Create a **public** repository named `.github` in `farabi-labs`. Leave the README, licence and ignore-file options off, because the local repository already has a history.
3. From this folder, run:

   ```sh
   git remote add origin https://github.com/farabi-labs/.github.git
   git push -u origin main
   ```

4. Check the organization page, every link on it, and the three issue forms under **New issue**.
5. If `farabi` has its own files in `.github/ISSUE_TEMPLATE`, it will not use the shared forms. Its own contributing, conduct and security files also take priority.
6. In every public repository, open **Settings**, then **Advanced Security**, and enable **Private vulnerability reporting**. `SECURITY.md` depends on this.

### 5. Publish `farabi-research`

1. Approve its contents and licence.
2. Create the repository in `farabi-labs` and push it in the same way.
3. Pin `farabi` and `farabi-research` on the organization page.

### 6. Create the Hugging Face organization

1. Sign in and open <https://huggingface.co/organizations/new>. Use the name `farabi-labs`.
2. If you want a public description, create a public Space named `README` in the organization. Its `README.md` is shown on the organization page.
3. Do not create a placeholder model page. Farabi-0 has not been released.

### 7. Publish the rest

1. Publish the approved research agenda, roadmap and experiment records in `farabi-research`.
2. Publish FTR-001 when it is approved. Check authors, AI disclosure, licence, commit links and limitations against `AUTHORSHIP.md`.
3. Clear the rights to all music, footage, fonts and voices in the soundtrack and video, and record their licences. Add captions to the video.
4. Publish the website by following the README in its repository. Change links marked "not open yet" as each destination opens.
5. Check every public link while signed out.
6. Announce only after these checks pass.

## Sources

- [Transferring a repository](https://docs.github.com/en/repositories/creating-and-managing-repositories/transferring-a-repository)
- [Creating a new organization](https://docs.github.com/en/organizations/collaborating-with-groups-in-organizations/creating-a-new-organization-from-scratch)
- [Default community health files](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file)
- [Actions policies for an organization](https://docs.github.com/en/organizations/managing-organization-settings/disabling-or-limiting-github-actions-for-your-organization)
- [OIDC reference](https://docs.github.com/en/actions/reference/security/oidc)
- [Installing a GitHub App](https://docs.github.com/en/apps/using-github-apps/installing-a-github-app-from-a-third-party)
- [OAuth app access restrictions](https://docs.github.com/en/organizations/managing-oauth-access-to-your-organizations-data/about-oauth-app-access-restrictions)
- [Hugging Face organizations](https://huggingface.co/docs/hub/organizations-managing) and [organization cards](https://huggingface.co/docs/hub/organizations-cards)
