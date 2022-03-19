### /articlelike/create/:articleID

#### POST
##### Summary

User like Article

##### Description

need token in cookie, need article id

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| ArticleID | query | 233333 | Yes | integer |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | <b>Success</b>. Create Successfully | string |
| 400 | <b>Failure</b>. Bad Parameters or Not Found | string |
| 500 | <b>Failure</b>. Server Internal Error. | string |

##### Security

| Security Schema | Scopes |
| --- | --- |
| ApiAuthToken | |

### /articlelike/delete/:articleID

#### POST
##### Summary

User cancel like Article

##### Description

need token in cookie, need article id

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| ArticleID | query | 233333 | Yes | integer |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | <b>Success</b>. Delete Like Successfully | string |
| 400 | <b>Failure</b>. Bad Parameters | string |

##### Security

| Security Schema | Scopes |
| --- | --- |
| ApiAuthToken | |
