# Sharing options and permissions

## Summary

Use this reference to check who can access a file or folder in Nextcloud Files and what they can do with it. The sharing method determines who can get access. Permissions determine which actions they can take.

## Sharing methods

| Method | Who can access the item | What to check |
|---|---|---|
| Share with a user | The Nextcloud account you select. | Confirm the username and the permissions on that person’s share. |
| Share with a group | Members of the Nextcloud group you select. | Check the group’s membership before granting access. |
| Share through a public link | Anyone who has the link and meets its access conditions. | Check the permissions, password, and expiration date for that specific link. |

## Internal share permissions

An internal share gives access to a Nextcloud user or group. The permissions you can grant depend on the item and your Nextcloud configuration.

| Permission | What it allows |
|---|---|
| View | Open or read the item. |
| Edit | Modify an existing item. Editing in the browser also depends on the file type and available apps. |
| Create | Add files or subfolders to a shared folder. |
| Delete | Delete items from a shared folder when the share grants permission to do so. |
| Share | Give other people access to the shared item, if your Nextcloud setup allows resharing. |

## Public link options

| Option | Effect |
|---|---|
| **Read only** | People using the link can view or download the shared content without editing it. |
| **Allow upload and editing** | People using a folder link can add files and edit shared content. |
| **File drop** | People can upload files to the folder without seeing what it already contains. |
| **Hide download** | Hides download controls where supported. People may still be able to save a copy by other means. |
| **Password protect** | Requires a password to open the link. |
| **Set expiration date** | Disables the link automatically when it expires. |

![Nextcloud public folder sharing menu showing Read only, Allow upload and editing, and File drop](https://docs.nextcloud.com/server/stable/user_manual/_images/sharing_public_folder.png)

*Public folder options in the Nextcloud User Manual. Available controls depend on the shared item and your administrator’s settings.*

## Access through more than one share

Suppose Maya has a direct share for `Review-draft.odt` and also has access through the **Project Review** folder. Changing or removing the direct share affects only that path. To check access granted through a parent folder, look for **Others with access** in the sharing panel, if available.

## Related topics

- [Choose how to share a file](https://github.com/gannazhyrnova/tcloc_indproject/wiki/Topic-02.-Choose-how-to-share-a-file) to match the sharing method to your audience.
- [Change a teammate’s access to a file](https://github.com/gannazhyrnova/tcloc_indproject/wiki/Topic-08.-Change-a-teammate%E2%80%99s-access-to-a-file) to update an existing share.
- [Remove a share after a review](https://github.com/gannazhyrnova/tcloc_indproject/wiki/Topic-09.-Remove-a-share-after-a-review) to end access through a specific share or link.

Source: [Nextcloud User Manual — File sharing](https://docs.nextcloud.com/server/stable/user_manual/en/files/sharing.html)