# Create a share through the API

## Summary

Create an individual user share for a file using the Nextcloud OCS Share API. Save the returned share ID to manage that share later.

## Endpoint

`POST /ocs/v2.php/apps/files_sharing/api/v1/shares`

Send the request to your Nextcloud base URL. Authenticate with HTTP Basic authentication using your Nextcloud username and an app password. The authenticated account must be able to share the file.

| Header | Value |
|---|---|
| `OCS-APIRequest` | `true` (required) |
| `Accept` | `application/json` to request a JSON response |
| `Content-Type` | `application/x-www-form-urlencoded` for the example below |

## Form fields

| Field | Type | Value in this example |
|---|---|---|
| `path` | String, required | `/Project Review/Review-draft.odt`, relative to the authenticated account’s Files root |
| `shareType` | Integer, required | `0` for a share with an individual Nextcloud user |
| `shareWith` | String, required for this share type | `maya`, the recipient’s Nextcloud username |
| `permissions` | Integer, optional | `1` for read access. Supply it explicitly for this review. |

## Example request

The examples use a fictional recipient Maya (username `maya`) and a sample file. Replace these values and the server URL with those from your instance.

Replace the example host and usernames with values from your test instance. When curl prompts for a password, enter your app password.

```bash
curl --user review-owner \
  --header 'OCS-APIRequest: true' \
  --header 'Accept: application/json' \
  --data-urlencode 'path=/Project Review/Review-draft.odt' \
  --data-urlencode 'shareType=0' \
  --data-urlencode 'shareWith=maya' \
  --data-urlencode 'permissions=1' \
  'https://cloud.example.com/ocs/v2.php/apps/files_sharing/api/v1/shares'
```

## Response

A successful request returns HTTP `200 OK`. The example below shows the fields you need to verify the share and save its ID. The server returns additional fields.

```json
{
  "ocs": {
    "meta": {
      "status": "ok",
      "statuscode": 200
    },
    "data": {
      "id": "42",
      "path": "/Project Review/Review-draft.odt",
      "share_with": "maya",
      "permissions": 1
    }
  }
}
```

Read the share identifier from `ocs.data.id`. In this example it is `42`. Use that value as `share_id` in [Remove a share through the API](https://github.com/gannazhyrnova/tcloc_indproject/wiki/Topic-15.-Remove-a-share-through-the-API).

| If the request fails | What to check |
|---|---|
| `400 Bad Request` | Check `shareType` and the form fields required for that type. |
| `403 Forbidden` | Check whether the authenticated account is allowed to share the item. |
| `404 Not Found` | Check the file path and recipient username. Review `ocs.meta.message` for the server’s explanation when available. |

Sources: [Nextcloud OCS Share API](https://docs.nextcloud.com/server/stable/developer_manual/client_apis/OCS/ocs-share-api.html#create-a-new-share) and [OCS APIs overview](https://docs.nextcloud.com/server/stable/developer_manual/client_apis/OCS/ocs-api-overview.html).