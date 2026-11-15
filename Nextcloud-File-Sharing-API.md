[nextcloud-file-sharing-api.yaml](https://github.com/gannazhyrnova/tcloc_indproject/blob/main/nextcloud-file-sharing-api.yaml) is the OpenAPI 3.0.3 definition for the API examples in this Wiki. It describes the requests and responses for creating and removing an individual share in Nextcloud.

The examples follow the same review workflow as the user guide. First, give Maya read access to `Review-draft.odt` in **Project Review**. After the review, use the share ID returned by Nextcloud to remove that access.

| Operation | What it does |
|---|---|
| `POST /shares` | Creates an individual share for Maya. The example grants read access and shows where to find the new share ID in `ocs.data.id`. |
| `DELETE /shares/{share_id}` | Uses that ID to remove Maya’s direct share. The file remains in **Project Review**. |

The YAML also defines the base URL, HTTP Basic authentication, the required `OCS-APIRequest: true` header, and example JSON responses. The server URL and sample values are illustrative. To send real requests, you need access to a Nextcloud instance and permission to manage the share.

## View the definition in Swagger Editor

1. Open the [YAML file on GitHub](https://github.com/gannazhyrnova/tcloc_indproject/blob/main/nextcloud-file-sharing-api.yaml) and download or copy its contents.
2. Open [Swagger Editor](https://editor.swagger.io/) and import the file or paste its contents into the editor.
3. Expand either operation to inspect its inputs and example responses.

## Related Wiki topics

- **Topic 14 — Create a share through the API**
- **Topic 15 — Remove a share through the API**