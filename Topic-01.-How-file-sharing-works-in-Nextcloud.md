# How file sharing works in Nextcloud

## Summary

A share grants access to a file or folder through a named recipient, a group, or a public link. Permissions define the actions available through that share.

## Detailed Overview

The file owner owns the stored item. A recipient receives access through a share. One item can have several shares, including access through a parent folder. Changing one share affects the access it grants. The administrator controls which sharing options are available.

```mermaid
flowchart TD
    A["File owner"] -->|Owns| B["File or folder"]
    A -->|Creates| C["Share and permissions"]
    C -->|Applies to| B
    C -->|Grants access to| D["Recipient"]
```

## Example

Maya is a fictional teammate used only in worked examples. The example username is `maya`, the example file is `Review-draft.odt`, and its folder is `Project Review`. A direct share can grant her viewing access. If the folder also has a share granting editing access, removing the direct share may still leave access through the folder.

## Related topics

[Choose how to share a file](https://github.com/gannazhyrnova/tcloc_indproject/wiki/Topic-02.-Choose-how-to-share-a-file)

[Share a file with a teammate](https://github.com/gannazhyrnova/tcloc_indproject/wiki/Topic-05.-Share-a-file-with-a-teammate)

## Sources

[Nextcloud User Manual](https://docs.nextcloud.com/server/stable/user_manual/en/files/sharing.html)
