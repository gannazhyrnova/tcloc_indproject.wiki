# Nextcloud File Sharing API

## Summary

The API reference documents creating and removing a user share in Nextcloud.

[Open the rendered Swagger UI reference](https://gannazhyrnova.github.io/tcloc_indproject/api/)

[View or download the OpenAPI YAML](https://github.com/gannazhyrnova/tcloc_indproject/blob/main/nextcloud-file-sharing-api.yaml)

## Operations

| Operation | Purpose |
|---|---|
| POST /shares | Grant a Nextcloud user access to a file. |
| DELETE /shares/{share_id} | Remove a share using the ID returned by the creation request. |

The example host is illustrative. Running requests requires your own Nextcloud instance and credentials. Maya, username `maya`, and `Review-draft.odt` are sample values.

## Related topics

- [Create a share through the API](https://github.com/gannazhyrnova/tcloc_indproject/wiki/Topic-14.-Create-a-share-through-the-API)
- [Remove a share through the API](https://github.com/gannazhyrnova/tcloc_indproject/wiki/Topic-15.-Remove-a-share-through-the-API)
