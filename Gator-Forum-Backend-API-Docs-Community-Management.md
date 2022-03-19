### /community/create

#### POST
##### Summary

Create a new Community

##### Description

need token in cookie, need community name & description only

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| CommunityInfo | body | Create a new community needs Creator, Name & Description. | Yes | [entity.CommunityInfo](#entitycommunityinfo) |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 201 | <b>Success</b>. Create Community Success | [entity.ResponseMsg](#entityresponsemsg) |
| 400 | <b>Failure</b>. Bad Parameters or Community already exists | [entity.ResponseMsg](#entityresponsemsg) |
| 500 | <b>Failure</b>. Server Internal Error. | [entity.ResponseMsg](#entityresponsemsg) |

##### Security

| Security Schema | Scopes |
| --- | --- |
| ApiAuthToken | |

### /community/delete/:id

#### GET
##### Summary

Create a new Community

##### Description

need token in cookie, need community id only

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| id | query | Community ID | Yes | string |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | <b>Success</b>. No matter whether delete successfully, Return Success | [entity.ResponseMsg](#entityresponsemsg) |

##### Security

| Security Schema | Scopes |
| --- | --- |
| ApiAuthToken | |

### /community/get

#### GET
##### Summary

Get Communities By Name Fuzzy Match

##### Description

need token in cookie, need page info: PageNO, pageSize only

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| name | body | Get Communities Info | Yes | [entity.CommunityNameFuzzyMatch](#entitycommunitynamefuzzymatch) |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | <b>Success</b>. Get Community Success | [ [entity.Community](#entitycommunity) ] |
| 400 | <b>Failure</b>. Bad Parameters or Not Found | string |
| 500 | <b>Failure</b>. Server Internal Error. | string |

##### Security

| Security Schema | Scopes |
| --- | --- |
| ApiAuthToken | |

### /community/getmember

#### GET
##### Summary

Get Members By Community IDs

##### Description

need token in cookie, need community IDs

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| id | query | Community ID | Yes | string |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | <b>Success</b>. Get Members Success | [ [entity.CommunityMember](#entitycommunitymember) ] |
| 400 | <b>Failure</b>. Bad Parameters or Not Found | string |
| 500 | <b>Failure</b>. Server Internal Error. | string |

##### Security

| Security Schema | Scopes |
| --- | --- |
| ApiAuthToken | |

### /community/getone/:id

#### GET
##### Summary

Get One Community By ID

##### Description

need token in cookie, need community ID

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| id | query | Community ID | Yes | string |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | <b>Success</b>. Get Community Success | [entity.Community](#entitycommunity) |
| 400 | <b>Failure</b>. Bad Parameters | string |
| 500 | <b>Failure</b>. Server Internal Error. | string |

##### Security

| Security Schema | Scopes |
| --- | --- |
| ApiAuthToken | |

### /community/getonebyname

#### GET
##### Summary

Get Communities By Name Fuzzy Match

##### Description

need token in cookie, need community Name, page info: PageNO, pageSize

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| name | body | Community Name Fuzzy Match Info | Yes | [entity.CommunityNameFuzzyMatch](#entitycommunitynamefuzzymatch) |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | <b>Success</b>. Get Community Success | [ [entity.Community](#entitycommunity) ] |
| 400 | <b>Failure</b>. Bad Parameters or Not Found | string |
| 500 | <b>Failure</b>. Server Internal Error. | string |

##### Security

| Security Schema | Scopes |
| --- | --- |
| ApiAuthToken | |

### /community/join/:id

#### GET
##### Summary

Join One Community By ID

##### Description

need token in cookie, need community ID

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| id | query | Community ID | Yes | string |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | <b>Success</b>. Join Community Success | string |
| 400 | <b>Failure</b>. Bad Parameters or Not Found or Existed | string |
| 500 | <b>Failure</b>. Server Internal Error. | string |

##### Security

| Security Schema | Scopes |
| --- | --- |
| ApiAuthToken | |

### /community/leave/:id

#### GET
##### Summary

Join One Community By ID

##### Description

need token in cookie, need community ID

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| id | query | Community ID | Yes | string |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | <b>Success</b>. Leave Community Success | string |
| 400 | <b>Failure</b>. Bad Parameters | string |

##### Security

| Security Schema | Scopes |
| --- | --- |
| ApiAuthToken | |

### /community/numberofmember/:id

#### GET
##### Summary

Get the Number Of Member

##### Description

need token in cookie, need community ID

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| id | query | Community ID | Yes | string |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | <b>Success</b>. Return an Integer |
| 400 | <b>Failure</b>. Return 0 |
| 500 | <b>Failure</b>. Return 0 |

##### Security

| Security Schema | Scopes |
| --- | --- |
| ApiAuthToken | |

### /community/update

#### POST
##### Summary

Update Community Description By ID

##### Description

need token in cookie, need community ID & description only, only by creator

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| CommunityInfo | body | Update Community Description. | Yes | [entity.CommunityInfo](#entitycommunityinfo) |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 201 | <b>Success</b>. Update Success | [entity.ResponseMsg](#entityresponsemsg) |
| 400 | <b>Failure</b>. Bad Parameters or Not Creator or Not Found | [entity.ResponseMsg](#entityresponsemsg) |
| 500 | <b>Failure</b>. Server Internal Error. | [entity.ResponseMsg](#entityresponsemsg) |

##### Security

| Security Schema | Scopes |
| --- | --- |
| ApiAuthToken | |

