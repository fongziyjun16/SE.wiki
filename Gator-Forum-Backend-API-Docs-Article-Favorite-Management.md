### /articlefavorite/create/:articleID

#### POST
##### Summary

User Favorite Article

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
| 400 | <b>Failure</b>. Bad Parameters or Not Found or Existed | string |
| 500 | <b>Failure</b>. Server Internal Error. | string |

##### Security

| Security Schema | Scopes |
| --- | --- |
| ApiAuthToken | |

### /articlefavorite/delete/:articleID

#### POST
##### Summary

User cancel favorite Article

##### Description

need token in cookie, need article id

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| ArticleID | query | 233333 | Yes | integer |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | <b>Success</b>. Delete Favorite Successfully | string |
| 400 | <b>Failure</b>. Bad Parameters | string |

##### Security

| Security Schema | Scopes |
| --- | --- |
| ApiAuthToken | |

### /articlefavorite/get
