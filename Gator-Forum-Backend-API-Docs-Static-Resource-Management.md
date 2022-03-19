### /file/delete

#### POST
##### Summary

Delete User File, only have permission to delete self data

##### Description

need token in cookie, need filename in json

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| filename | body | filename in post request body | Yes | string |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 201 | <b>Success</b>. Delete Successfully | [entity.ResponseMsg](#entityresponsemsg) |
| 400 | <b>Failure</b>. Bad Parameters or Other | [entity.ResponseMsg](#entityresponsemsg) |
| 500 | <b>Failure</b>. Server Internal Error. | [entity.ResponseMsg](#entityresponsemsg) |

##### Security

| Security Schema | Scopes |
| --- | --- |
| ApiAuthToken | |

### /file/download

#### POST
##### Summary

User Downloads File, only self data for now

##### Description

need token in cookie, need filename in json

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| filename | body | filename in post request body | Yes | string |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 201 | <b>Success</b>. Upload Successfully | [entity.ResponseMsg](#entityresponsemsg) |
| 400 | <b>Failure</b>. Bad Parameters or No Enough Space | [entity.ResponseMsg](#entityresponsemsg) |
| 500 | <b>Failure</b>. Server Internal Error. | [entity.ResponseMsg](#entityresponsemsg) |

##### Security

| Security Schema | Scopes |
| --- | --- |
| ApiAuthToken | |

### /file/scan

#### POST
##### Summary

Scan User files

##### Description

need token in cookie, only get self files

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 201 | <b>Success</b>. Scan Successfully | [entity.UserFiles](#entityuserfiles) |
| 400 | <b>Failure</b>. Bad Parameters. | [entity.ResponseMsg](#entityresponsemsg) |
| 500 | <b>Failure</b>. Server Internal Error. | [entity.ResponseMsg](#entityresponsemsg) |

##### Security

| Security Schema | Scopes |
| --- | --- |
| ApiAuthToken | |

### /file/space/info

#### POST
##### Summary

Browse User Space Info

##### Description

need token in cookie

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 201 | <b>Success</b>. Get User Space Info Successfully | [entity.Space](#entityspace) |
| 400 | <b>Failure</b>. Bad Parameters or User not exists. | [entity.ResponseMsg](#entityresponsemsg) |
| 500 | <b>Failure</b>. Server Internal Error. | [entity.ResponseMsg](#entityresponsemsg) |

##### Security

| Security Schema | Scopes |
| --- | --- |
| ApiAuthToken | |

### /file/space/update

#### POST
##### Summary

Expand User Capacity, only admin user can do this

##### Description

need token in cookie, need target user and  new capacity in json

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| username | body | username in post request body | Yes | string |
| capacity | body | capacity(e.g. 16.8) in post request body | Yes | number |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 201 | <b>Success</b>. Update Successfully | [entity.ResponseMsg](#entityresponsemsg) |
| 400 | <b>Failure</b>. Bad Parameters or Other | [entity.ResponseMsg](#entityresponsemsg) |
| 500 | <b>Failure</b>. Server Internal Error. | [entity.ResponseMsg](#entityresponsemsg) |

##### Security

| Security Schema | Scopes |
| --- | --- |
| ApiAuthToken | |

### /file/upload

#### POST
##### Summary

User Uploads files including images, video etc.

##### Description

need token in cookie, html file type input element include name attribute with value "uploadFilename"

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 201 | <b>Success</b>. Upload Successfully | [entity.ResponseMsg](#entityresponsemsg) |
| 400 | <b>Failure</b>. Bad Parameters or No Enough Space | [entity.ResponseMsg](#entityresponsemsg) |
| 500 | <b>Failure</b>. Server Internal Error. | [entity.ResponseMsg](#entityresponsemsg) |

##### Security

| Security Schema | Scopes |
| --- | --- |
| ApiAuthToken | |

### /resources/userfiles/{username}/{filename}

#### GET
##### Summary

Request User Files

##### Description

Static files request, need to claim the username and filename in the url

##### Responses

| Code | Description |
| ---- | ----------- |
