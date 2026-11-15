Share `Review-draft.odt` with a reviewer who doesn’t have an account on your Nextcloud instance. For this review, give them viewing access and set the link to expire after the review deadline.

## Before you begin

- Sign in to Nextcloud in your web browser.
- Make sure `Review-draft.odt` is in **Project Review** and you have permission to share it.
- Decide when the reviewer’s access should end.

## Create and configure the link

1. In **Files → All files**, open **Project Review**.
2. Select the **Share** icon next to `Review-draft.odt`.
3. In the sharing panel, create a **Share link** for the file.
4. Open the options menu for the new link. Keep editing disabled so the reviewer can view the draft without changing it.

   ![Nextcloud public file share options, including password protection and an expiration date](https://docs.nextcloud.com/server/stable/user_manual/_images/sharing_public_file.png)

   *Public file share options in the Nextcloud User Manual.*

5. If **Password protect** is available, enable it and set a password. Anyone who receives the link can use it if they meet the link’s access conditions.
6. If **Set expiration date** is available, enable it and select the date when access should end. If the option is unavailable, plan to remove the link after the review.
7. Save the changes if prompted, then copy the link.

## Verify and send the link

Open the copied link in a private browser window. If you set a password, check that Nextcloud prompts for it. After entering the password, confirm the link gives access to `Review-draft.odt` and offers no editing controls. Depending on your Nextcloud setup, the reviewer may need to download the draft to view it.

Send the verified link to the reviewer. If you set a password, send it separately.

If **Share link** is unavailable, ask your Nextcloud administrator whether public sharing is enabled for your account.

## After the review

If you need to end access before the expiration date, or the link has no expiration date, see **Remove a share after a review**.

Source: [Nextcloud User Manual — Public link shares](https://docs.nextcloud.com/server/stable/user_manual/en/files/sharing.html#public-link-shares)