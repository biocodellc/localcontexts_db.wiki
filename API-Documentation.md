## Local Contexts Hub API
The Local Contexts Hub (LC Hub) API's purpose is to fetch Labels and Notices associated with a particular Local Contexts Hub Project via a GET request. <br>

### Base URLs
API base url for the official Local Contexts Hub:<br>

```
https://localcontextshub.org/api/v1/
``` 
<br>
API base url for the test site:<br>

```
https://anth-ja77-lc-dev-42d5.uc.r.appspot.com/api/v1/
```
<br>

### List of Projects
This call will return a project's title, providers_id, project_privacy, date_added and date_modified as well as the unique_id, which will be used to fetch the detailed view of a project.<br>
To get a list of all public and discoverable projects: <br>
```
/projects/
```
 <br>

Example dummy response that returns all available projects:
```json

[
    {
        "unique_id": "3dbf5acc-e602-45a6-a45a-13c14efgbe8d",
        "providers_id": tk-66fqj,
        "title": "Sample Project One",
        "project_privacy": "Public",
        "date_added": "2022-01-05T18:18:17.078138Z",
        "date_modified": "2022-01-05T18:18:17.078194Z"
    },
    {
        "unique_id": "6dbf5acc-e602-45a6-a45a-13c14efgbe8d",
        "providers_id": null,
        "title": "Sample Project Two",
        "project_privacy": "Discoverable",
        "date_added": "2022-01-05T18:18:17.078138Z",
        "date_modified": "2022-01-05T18:18:17.078194Z"
    },
    {
        "unique_id": "6dbf5acc-e602-45a6-a45a-13c14efgbe8d",
        "providers_id": null,
        "title": "Sample Project Three",
        "project_privacy": "Public",
        "date_added": "2022-01-05T18:18:17.078138Z",
        "date_modified": "2022-01-05T18:18:17.078194Z"
    },
]

```

### Project List Filtering
Project list can be filtered by `unique_id`, `providers_id` or `title` with the following call:
```
/projects/?search=<UNIQUE_ID/PROVIDERS_ID/TITLE>
```
This will return all the relevant projects.

### About Project IDs
When you create a Project in the Local Contexts Hub, it will automatically be assigned a randomly generated 36 alphanumeric UUID  to the `unique_id` field in the following format: `8-4-4-4-12`, where each of the numbers represent the number of randomized alphanumerics (hyphens are constant) with all letters always being lowercase.
Here are some examples of what this id would look like:<br>
```
2303177e-ff5c-11eb-9a03-0242ac130003
acef9b22-5a8d-4536-a624-fe3f68d140d4
d03cce00-9e36-4ad1-98bc-1abaf1e0e983
```

### Project Detail (Notices and Labels)
Use the `unique_id` to see the project detail: <br>

```
/projects/<PROJECT_UNIQUE_ID>/
```

A Project with a TK Notice will look like this: <br>

```json
{
    "unique_id": "acef9b22-5a8d-4536-a624-fe3f68d140d4",
    "title": "Example Project from an Institution",
    "providers_id": null,
    "project_privacy": "Public",
    "date_added": "2021-10-22T18:15:41.507481Z",
    "date_modified": "2021-10-22T18:15:41.507513Z",
    "notice": [
        {
            "notice_type": "traditional_knowledge",
            "bc_img_url": null,
            "bc_default_text": null,
            "tk_img_url": "https://storage.googleapis.com/anth-ja77-local-contexts-8985.appspot.com/labels/notices/tk-notice.png",
            "tk_default_text": "The TK (Traditional Knowledge) Notice is a visible notification that there are accompanying cultural rights and responsibilities that need further attention for any future sharing and use of this material. The TK Notice may indicate that TK Labels are in development and their implementation is being negotiated.",
            "placed_by_researcher": null,
            "placed_by_institution": {
                "id": 1,
                "institution_name": "Example Institution"
            },
            "created": "2021-10-15T21:59:09.563499Z",
            "updated": "2021-10-15T21:59:09.566868Z"
        }
    ]
}

```

A Project can also have an Institution Notice which would look like this:
```json

{
    "unique_id": "d03cce00-9e36-4ad1-98bc-1abaf1e0e983",
    "title": "Example Project from an Institution",
    "providers_id": null,
    "project_privacy": "Public",
    "date_added": "2021-10-22T18:15:41.507481Z",
    "date_modified": "2021-10-22T18:15:41.507513Z",
    "institution_notice": [
        {
            "notice_type": "attribution_incomplete",
            "institution": {
                "id": 17,
                "institution_name": "Example Institution"
            },
            "attribution_incomplete_img_url": "https://storage.googleapis.com/anth-ja77-local-contexts-8985.appspot.com/labels/notices/ci-notice-attribution-incomplete.png",
            "attribution_incomplete_default_text": "Collections and items in our institution have incomplete, inaccurate, and/or missing attribution. We are using this notice to clearly identify this material so that it can be updated, or corrected by communities of origin. Our institution is committed to collaboration and partnerships to address this problem of incorrect or missing attribution.",
            "created": "2021-12-08T22:41:59.582505Z",
            "updated": "2021-12-08T22:41:59.587288Z"
        }
    ]
}

```

**A project can have both a `notice` and `institution_notice`**

Example:
```json
{
    "unique_id": "d03cce00-9e36-4ad1-98bc-1abaf1e0e983",
    "title": "Example Project with a Notice and Institution Notice",
    "notice": [
        {
            "notice_type": "biocultural",
            "bc_img_url": "https://storage.googleapis.com/anth-ja77-local-contexts-8985.appspot.com/labels/notices/bc-notice.png",
            "bc_default_text": "The BC (Biocultural) Notice is a visible notification that there are accompanying cultural rights and responsibilities that need further attention for any future sharing and use of this material or data. The BC Notice recognizes the rights of Indigenous peoples to permission the use of information, collections, data and digital sequence information (DSI) generated from the biodiversity or genetic resources associated with traditional lands, waters, and territories. The BC Notice may indicate that BC Labels are in development and their implementation is being negotiated.",
            "tk_img_url": null,
            "tk_default_text": null,
            "placed_by_researcher": null,
            "placed_by_institution": {
                "id": 17,
                "institution_name": "Example Institution"
            },
            "created": "2021-12-08T22:41:59.571083Z",
            "updated": "2021-12-08T22:41:59.576622Z"
        }
    ],
    "institution_notice": [
        {
            "notice_type": "attribution_incomplete",
            "institution": {
                "id": 17,
                "institution_name": "Example Institution"
            },
            "attribution_incomplete_img_url": "https://storage.googleapis.com/anth-ja77-local-contexts-8985.appspot.com/labels/notices/ci-notice-attribution-incomplete.png",
            "attribution_incomplete_default_text": "Collections and items in our institution have incomplete, inaccurate, and/or missing attribution. We are using this notice to clearly identify this material so that it can be updated, or corrected by communities of origin. Our institution is committed to collaboration and partnerships to address this problem of incorrect or missing attribution.",
            "created": "2021-12-08T22:41:59.582505Z",
            "updated": "2021-12-08T22:41:59.587288Z"
        }
    ]
}
```

Once Labels have been applied they replace the Notice so the response will look like this.<br>
This is an example response that returns a TK and a BC Label:<br>


```json

{
    "unique_id": "e4c0de12-973a-4957-865b-d1f624983637",
    "title": "Sample Project Two",
    "bclabels": [
        {
            "name": "BC Open to Commercialization (BC C)",
            "label_type": "commercialization",
            "language_tag": "en",
            "language": "English",
            "default_text": "This Label is being used to indicate that [community name or authorizing party] is open to commercialization opportunities that might derive from any information, collections, data and DSI to which this Label is connected. As a primary party in any partnership and collaboration opportunities that emerge from the use of these resources, we retain an express interest in any future negotiations.",
            "img_url": "https://storage.googleapis.com/anth-ja77-local-contexts-8985.appspot.com/labels/bclabels/bc-open-to-commercialization.png",
            "community": "Sample Community",
            "created": "2021-07-08T19:54:22.262903Z",
            "updated": "2021-07-08T20:44:10.229491Z"
        },
    ],
    "tklabels": [
        {
            "name": "TK Attribution (TK A)",
            "label_type": "attribution",
            "language_tag": "en",
            "language": "English",
            "default_text": "This label is being used to correct historical mistakes or exclusions pertaining to this material. This is especially in relation to the names of the people involved in performing or making this work and/or correctly naming the community from which it originally derives. As a user you are being asked to also apply the correct attribution in any future use of this work.",
            "img_url": "https://storage.googleapis.com/anth-ja77-local-contexts-8985.appspot.com/labels/tklabels/tk-attribution.png",
            "community": "Sample Tribe",
            "created": "2021-07-07T18:42:44.789165Z",
            "updated": "2021-07-08T20:44:59.150527Z"
        },
    ]
}

```
<br>
The response includes default text for each Notice and Label, an image URL, as well as who placed the Notice (`placed_by_researcher`, `placed_by_institution`) and who created the Label (`community`)

### Projects by Researcher or Institution ID
Institution or researcher IDs can be found in Project Detail response JSON in Notice information (`placed_by_researcher`, `placed_by_institution`) or by going to your institution or researcher dashboard and looking at the URL. The url will have a number at the end, this is the institution ID that will be used for this call: <br>
```
/projects/institutions/<INSTITUTION_ID>
```
<br>

```
/projects/researchers/<RESEARCHER_ID>
```

### Projects by Username
Projects can also be fetched by username. This will fetch a list of public or discoverable projects by a particular LC Hub user's username.
**NOTE: Usernames are case sensitive!**
```
/projects/users/<USERNAME>
```

### Projects by Community
Projects can not be fetched by Community at this time.

## Examples For Testing
Real sample projects from the sandbox hub that have been set up for testing

Project with one TK Notice
```
https://anth-ja77-lc-dev-42d5.uc.r.appspot.com/api/v1/projects/2a3a0d6e-70a2-40fd-a128-d2cf8811f9eb/
```

Project with two Notices
```
https://anth-ja77-lc-dev-42d5.uc.r.appspot.com/api/v1/projects/71d0464e-0dec-4ba1-a552-e32a8de28acc/
```

Project with three Labels
```
https://anth-ja77-lc-dev-42d5.uc.r.appspot.com/api/v1/projects/6bc77d6b-dcd1-4367-8ed7-8c1b5c028ade/
```
