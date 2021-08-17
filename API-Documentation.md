## Local Contexts Hub API
The Local Contexts Hub (LC Hub) API's purpose is to fetch Labels and Notices associated with a particular Local Contexts Hub Project via a GET request. <br>

The API url is currently:<br>
```
https://anth-ja77-local-contexts-8985.uc.r.appspot.com/api/v1
``` 
<br>

### List of Projects
This call will return a project's title and unique_id, which will be used to fetch the detailed view of a project.<br>
To get a list of all public and discoverable projects: <br>
```
/projects
```
 <br>

Sample response that returns all available projects:
```json

[
    {
        "unique_id": "8594a290-1527-4894-bbbc-3ddbdd220628",
        "title": "Sample Project One"
    },
    {
        "unique_id": "9ab2ec55-e073-41b3-8116-24a00dfdefd2",
        "title": "Sample Project Two"
    },
    {
        "unique_id": "e4c0de12-978a-4957-865b-d1f624983637",
        "title": "Sample Project Three"
    },
]

```

### Project Detail (Notices and Labels)
When you create a project in the LC Hub, it will automatically be assigned a `unique_id` that will look something like `2303177e-ff5c-11eb-9a03-0242ac130003`, this is the id that will be used to make this call: <br>

```
/projects/<PROJECT_UNIQUE_ID> 
```

Sample response that returns a TK Notice, a TK and a BC Label:

```json

{
    "unique_id": "e4c0de12-973a-4957-865b-d1f624983637",
    "title": "Sample Project Two",
    "bcnotice": [],
    "tknotice": [
        {
            "img_url": "https://storage.googleapis.com/anth-ja77-local-contexts-8985.appspot.com/labels/notices/tk-notice.png",
            "default_text": "The TK Notice is a visible notification that there are accompanying cultural rights and responsibilities that need further attention for any future sharing and use of this material. The TK Notice may indicate that TK Labels are in development and their implementation is being negotiated.",
            "placed_by_researcher": null,
            "placed_by_institution": {
                "id": 1,
                "institution_name": "Sample Institution"
            },
            "created": "2021-08-10T11:37:45.533711Z",
            "updated": "2021-08-13T13:21:42.051006Z"
        }
    ],
    "bclabels": [
        {
            "name": "BC Open to Commercialization (BC C)",
            "label_type": "commercialization",
            "default_text": "This Label is being used to indicate that [community name or authorizing party] is open to commercialization opportunities that might derive from any information, collections, data and DSI to which this Label is connected. As a primary party in any partnership and collaboration opportunities that emerge from the use of these resources, we retain an express interest in any future negotiations.",
            "img_url": null,
            "community": "Sample Community",
            "created": "2021-07-08T19:54:22.262903Z",
            "updated": "2021-07-08T20:44:10.229491Z"
        },
    ],
    "tklabels": [
        {
            "name": "TK Attribution (TK A)",
            "label_type": "attribution",
            "default_text": "This label is being used to correct historical mistakes or exclusions pertaining to this material. This is especially in relation to the names of the people involved in performing or making this work and/or correctly naming the community from which it originally derives. As a user you are being asked to also apply the correct attribution in any future use of this work.",
            "img_url": null,
            "community": "Sample Tribe",
            "created": "2021-07-07T18:42:44.789165Z",
            "updated": "2021-07-08T20:44:59.150527Z"
        },
    ]
}

```
The response includes default text for each Notice and Label, as well as who placed the Notice (`placed_by_researcher`, `placed_by_institution`) and who created the Label (`community`)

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
```
/projects/users/<USERNAME>
```

### Projects by Community
Projects can not be fetched by Community at this time.