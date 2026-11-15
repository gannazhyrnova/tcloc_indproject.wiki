When you need a teammate to review a draft, you can give them access to the file in Nextcloud Files. A **share** connects a file or folder to a recipient or a public link. The share’s **permissions** define what people can do with the shared item, such as view or edit it.

## What a share connects

In this example, you own `Review-draft.odt` in the `Project Review` folder. You share the draft with a teammate and give them view permission.

```mermaid
flowchart LR
    A["File owner"] -->|Owns| B["Review-draft.odt"]
    A -->|Creates| C["Share with view permission"]
    C -->|Applies to| B
    C -->|Grants access to| D["Teammate"]
```

The **file owner** owns the item in Nextcloud. The **recipient** is the person or group given access through a share. In this example, the teammate is the recipient, and the view permission applies to the shared draft.

## How people get access

| Sharing method | Who gets access | Example |
|---|---|---|
| Share with a person | A specific Nextcloud user | One teammate reviews the draft. |
| Share with a group | Members of a Nextcloud group | The project team reviews the draft. |
| Share through a public link | People who have the link and meet its access conditions | An external reviewer opens the draft using the link and, if required, a password. |

Your administrator controls which sharing options are available. For example, your organization may restrict public links or require them to expire.

## How access changes

A file can be available through several shares. For example, your teammate might have direct access to `Review-draft.odt` and also have access through a share on the `Project Review` folder.

Changing or removing a share affects the access it grants. If you remove the teammate’s direct share, they may still have access through the shared folder. When checking who can access a file, consider both the file’s own shares and access it inherits from its parent folders.

## Next steps

- **Choose how to share a file** to find the right sharing method for your reviewer.
- **Share a file with a teammate** when you’re ready to give a specific person access.

Source: [Nextcloud User Manual — File sharing](https://docs.nextcloud.com/server/stable/user_manual/en/files/sharing.html)