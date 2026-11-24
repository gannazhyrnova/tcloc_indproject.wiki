# Nextcloud Files | Share and manage team files

This project documents how new team members use Nextcloud Files in a web browser to prepare a folder, share a draft for review, manage access, and recover files. The same example runs through the guide: a team member uploads `Review-draft.odt` to a `Project Review` folder, shares it with a reviewer, and removes access when the review ends.

The English-language GitHub Wiki is for end users with a Nextcloud account who are new to the Files app. The Swagger project provides a companion reference for developers who want to create and remove shares through the Nextcloud OCS Share API. The guide focuses on the web interface and assumes that the instance already has file sharing enabled.

## Wiki topic plan

The Wiki Home page introduces the guide and links to the 15 topics below. Each topic has its own page and follows the instructor’s template for its topic type. The sidebar groups pages by user goal.

| # | Wiki section | Topic | Type | Planned improvement |
|---|---|---|---|---|
| 1 | Understand sharing | How file sharing works in Nextcloud | Concept | Use a diagram to show the relationship between a file, its owner, a share, and its recipient. |
| 2 | Understand sharing | Choose how to share a file | Decision guide | Compare individual, group, and public-link sharing by audience, access needs, and how long access should last. |
| 3 | Prepare files | Create a project folder | Task | Specify the starting screen, use the shared example folder name, and show how to verify that the folder exists. |
| 4 | Prepare files | Upload a file to the project folder | Task | Show where to upload the example file and describe how a successful upload appears in Files. |
| 5 | Share and manage access | Share a file with a teammate | Task | Show how to confirm the recipient’s identity and check the access granted before moving on. |
| 6 | Share and manage access | Create a public link for an external reviewer | Task | Put guidance on permissions, passwords, and expiration alongside the relevant choices. Identify settings controlled by the administrator. |
| 7 | Share and manage access | Open a file shared with you | Task | Give the recipient a clear starting point and link to troubleshooting if the file is missing. |
| 8 | Share and manage access | Change a teammate’s access to a file | Task | Demonstrate changing editing access to viewing access and show how to verify the new permission. |
| 9 | Share and manage access | Remove a share after a review | Task | Show how to identify the correct recipient or link when a file has several shares. Explain the effect of removing the selected share. |
| 10 | Recover files | Restore an earlier version of a file | Task | Explain how to select the right version and check the contents after restoring it. |
| 11 | Recover files | Restore a deleted file | Task | Start from the case of a missing file. Link to version history when the file still exists and the user needs earlier contents. |
| 12 | Reference and troubleshooting | Sharing options and permissions | Reference | Pair interface labels with plain-language descriptions of what recipients can do. |
| 13 | Reference and troubleshooting | Troubleshoot access to a shared file | Troubleshooting | Organize the page by visible symptoms. Give the quickest check first and identify who can resolve each issue. |
| 14 | API reference | Create a share through the API | API reference | Show the required header and fields, an example request, and the share ID returned in the response. |
| 15 | API reference | Remove a share through the API | API reference | Reuse the share ID from the create example. Document the path parameter and show success and error responses. |

The plan includes one concept, nine tasks, one decision guide, one permissions reference, one troubleshooting topic, and two API references. The Wiki Home page is separate from the 15 topics.

## Documentation approach

- **Use consistent examples and terms.** Reuse the project folder and draft across the guide. Match interface labels to the tested Nextcloud version and define terms such as *share*, *recipient*, and *permission* when they first appear.
- **Help readers make decisions.** Start the decision guide with who needs access. In the procedures, put permission choices where readers make them and describe the result they can expect.
- **Use images where they help readers act.** Create a diagram for the concept topic and capture cropped screenshots of Files, the sharing panel, and version history. Add descriptive alt text and use sample accounts and files.
- **Verify the workflow.** Record the tested Nextcloud version and relevant sharing settings. Walk through the tasks as the file owner and the recipient, confirm the expected results, and check links and images in the Wiki.

## Swagger project

The companion **Nextcloud File Sharing API** project covers two operations on distinct paths.

| Operation | Purpose |
|---|---|
| `POST /shares` | Create a share for `Review-draft.odt` and return its share ID. |
| `DELETE /shares/{share_id}` | Use that ID to remove the Share after the review. |

Use the official OCS Share API as the source for request fields, headers, and response examples. Validate the OpenAPI definition in Swagger and link the project from the two Wiki API topics. Mark examples as illustrative if they have not been run against a live instance.

## Project milestones

1. Submit the product, audience, and scope to Jordan for approval.
2. Set up the Wiki Home page, sidebar, and topic pages using the instructor’s templates.
3. Verify the workflows in a test instance, capture screenshots, and draft the guide.
4. Create the Swagger project, validate the two operations, and review the Wiki for consistency.
5. Prepare the evaluation walkthrough. Use **Choose how to share a file**, **Create a public link for an external reviewer**, and **Troubleshoot access to a shared file** to show how the documentation helps users choose, act, and recover.
6. If time allows, record a short video showing how to upload a draft, share it, and remove access.

## Official sources

- [Nextcloud Files user documentation](https://docs.nextcloud.com/server/stable/user_manual/en/files/index.html)
- [Nextcloud file sharing](https://docs.nextcloud.com/server/stable/user_manual/en/files/sharing.html)
- [Nextcloud version control](https://docs.nextcloud.com/server/stable/user_manual/en/files/version_control.html)
- [Nextcloud OCS Share API](https://docs.nextcloud.com/server/stable/developer_manual/client_apis/OCS/ocs-share-api.html)

## Updated navigation and review

[Topic index](https://github.com/gannazhyrnova/tcloc_indproject/wiki/Home)

[AI use and review record](https://github.com/gannazhyrnova/tcloc_indproject/wiki/AI-use-and-review-record)
