# Troubleshoot access to a shared file

## Summary

If a reviewer can’t find, open, or edit `Review-draft.odt`, start with the symptom below. For an internal share, check the recipient’s Nextcloud account. For a public link, check the specific URL the reviewer received.

| What you see | Check first | Who can fix it |
|---|---|---|
| The draft is missing from **Shares**. | Sign in to the account the sender used. Check the notification bell for a share you still need to accept. If the sender shared **Project Review**, open that folder under **Shares** and look for the draft inside. | The recipient can switch accounts or accept the share. The sender can confirm the username and that the share still exists. |
| The public link no longer opens the draft. | Open the original URL in a private browser window. If it still fails, check whether that exact link expired or was removed. | The sender can check the link in the sharing panel and provide an active one if access is still needed. |
| The public link asks for a password. | Use the password the sender provided for that link. If it fails, ask whether the password changed. | The sender can confirm the current password or arrange a replacement link. |
| The draft opens, but the reviewer can’t edit it. | Ask the sender to check whether editing is allowed on the share the reviewer is using. If editing is allowed, check whether your Nextcloud setup supports editing this file type in the browser. | The sender can change the share permissions. The administrator can confirm which editing apps are available. |
| A teammate can still open the draft after their direct share was removed. | Check for another route, such as a group share, a public link, or access through the **Project Review** folder. | The person who manages the relevant share can change or remove it. |

## Check access through a parent folder

In **Files → All files**, open **Project Review** and select **Share** next to `Review-draft.odt`. If **Others with access** appears in the sharing panel, expand it to see access granted through parent folders. Check which folder grants access before changing its share, since the change can affect other people and files.

![Nextcloud shows details of access granted through a parent folder](https://docs.nextcloud.com/server/stable/user_manual/_images/sharing_others-with-access__details.png)

*Inherited access details in the Nextcloud User Manual.*

## If the problem persists

Tell the file owner or Nextcloud administrator which file you tried to open, whether you used an internal share or a public link, and what message you saw. For an internal share, include the Nextcloud username you used. Share any link or screenshot only through a channel intended for support, and keep passwords out of the report.

## Related topics

- [Open a file shared with you](https://github.com/gannazhyrnova/tcloc_indproject/wiki/Topic-07%3A-Open-a-file-shared-with-you)
- [Change a teammate’s access to a file](https://github.com/gannazhyrnova/tcloc_indproject/wiki/Topic-08.-Change-a-teammate%E2%80%99s-access-to-a-file)
- [Remove a share after a review](https://github.com/gannazhyrnova/tcloc_indproject/wiki/Topic-09.-Remove-a-share-after-a-review)

Source: [Nextcloud User Manual — File sharing](https://docs.nextcloud.com/server/stable/user_manual/en/files/sharing.html)