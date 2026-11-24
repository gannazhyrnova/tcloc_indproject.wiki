# Remove a share through the API

## Summary

Remove a specific share using its share ID. Access through other shares may continue.

## Endpoint

`DELETE /ocs/v2.php/apps/files_sharing/api/v1/shares/{share_id}`

Authenticate with HTTP Basic authentication using a Nextcloud username and app password. Use an account that can remove the share, such as the account that created it.

| Input | Value |
|---|---|
| `share_id` | Required path parameter. Use the ID returned in `ocs.data.id` by [Create a share through the API](https://github.com/gannazhyrnova/tcloc_indproject/wiki/Topic-14.-Create-a-share-through-the-API). The example ID is `42`. |
| `OCS-APIRequest` | Required header. Set it to `true`. |
| `Accept` | Set to `application/json` to request a JSON response. |

Send the request with an empty body.

## Example request

The examples use a fictional recipient Maya (username `maya`) and a sample file. Replace these values and the server URL with those from your instance.

Replace the host, username, and share ID with values from your test instance. When curl prompts for a password, enter your app password.

```bash
curl --include --request DELETE --user review-owner \
  --header 'OCS-APIRequest: true' \
  --header 'Accept: application/json' \
  'https://cloud.example.com/ocs/v2.php/apps/files_sharing/api/v1/shares/42'
```

## Response

| HTTP status | Meaning |
|---|---|
| `200 OK` | Nextcloud removed the share. The response contains OCS status metadata and no share details. |
| `403 Forbidden` | The authenticated account lacks permission to remove the share. Check which account created or manages it. |
| `404 Not Found` | Nextcloud could not find or access the share using this account. Check the share ID and whether the share was already removed. |

An illustrative `200 OK` response for the OCS v2 endpoint looks like this:

```json
{
  "ocs": {
    "meta": {
      "status": "ok",
      "statuscode": 200,
      "message": "OK"
    },
    "data": []
  }
}
```

## Verify the result

In Nextcloud Files, open the sharing panel for `Review-draft.odt` and confirm that Maya’s direct share is gone. If she can still open the file, check for access through a group, another link, or a shared parent folder. See [Troubleshoot access to a shared file](https://github.com/gannazhyrnova/tcloc_indproject/wiki/Topic-13.-Troubleshoot-access-to-a-shared-file).

Sources: [Nextcloud OCS Share API](https://docs.nextcloud.com/server/stable/developer_manual/client_apis/OCS/ocs-share-api.html#delete-share), [OCS APIs overview](https://docs.nextcloud.com/server/stable/developer_manual/client_apis/OCS/ocs-api-overview.html), and [Nextcloud Share API controller](https://github.com/nextcloud/server/blob/master/apps/files_sharing/lib/Controller/ShareAPIController.php).