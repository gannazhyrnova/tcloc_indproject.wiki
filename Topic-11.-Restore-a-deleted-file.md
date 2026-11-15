If you accidentally deleted `Review-draft.odt` from **Project Review**, restore it from **Deleted files** in Nextcloud Files. If the draft is still in the folder and you need its previous contents, see **Restore an earlier version of a file**.

## Restore the draft

1. Sign in to Nextcloud in your web browser and open **Files**.
2. Select **Deleted files** in the sidebar.
3. Find `Review-draft.odt`. If several entries have the same name, use the deletion date and original location, where shown, to identify the correct entry.
4. Select **Restore** for that entry.

## Check where Nextcloud restored the file

Open **Files → All files**, then look in **Project Review**. If the original folder no longer exists or you can’t write to it, look at the top level of **All files**. If a file with the same name already exists in the destination, Nextcloud gives the restored draft a unique name.

```mermaid
flowchart TD
    A{"Can Nextcloud write to the original folder?"}
    A -->|Yes| B["Check Project Review"]
    A -->|No| C["Check the top level of All files"]
    B --> D["Look for the draft, possibly renamed"]
    C --> D
```

Open the restored draft and confirm it contains the text you expected.

## If the file is missing from Deleted files

- If someone else owns the file, ask them to check **Deleted files** in their account. A deleted shared file may appear in the owner’s trash without appearing in yours.
- If the file was permanently deleted or removed under your server’s retention policy, look for a separate copy or ask your administrator whether a backup is available.

Source: [Nextcloud User Manual — Deleted files](https://docs.nextcloud.com/server/stable/user_manual/en/files/deleted_file_management.html)