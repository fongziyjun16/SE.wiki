### /user/admin/delete

#### POST
##### Summary

Admin delete Users, cannot self delete

##### Description

need strings username in post request, need token in cookie

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| username | body | username in post request body | Yes | string |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 201 | <b>Success</b>. Update Password Successfully | [entity.ResponseMsg](#entityresponsemsg) |
| 400 | <b>Failure</b>. Bad Parameters | [entity.ResponseMsg](#entityresponsemsg) |
| 500 | <b>Failure</b>. Server Internal Error. | [entity.ResponseMsg](#entityresponsemsg) |

##### Security

| Security Schema | Scopes |
| --- | --- |
| ApiAuthToken | |

### /user/admin/register

#### POST
##### Summary

Register a new Admin User

##### Description

only need strings username & password & ForAdmin, need token in cookie

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| UserInfo | body | Admin User Register only needs Username, Password(encoded by md5) & ForAdmin with true. | Yes | [entity.UserInfo](#entityuserinfo) |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 201 | <b>Success</b>. User Register Successfully | [entity.ResponseMsg](#entityresponsemsg) |
| 400 | <b>Failure</b>. Bad Parameters or User Has Existed | [entity.ResponseMsg](#entityresponsemsg) |
| 500 | <b>Failure</b>. Server Internal Error. | [entity.ResponseMsg](#entityresponsemsg) |

##### Security

| Security Schema | Scopes |
| --- | --- |
| ApiAuthToken | |

### /user/follow

#### POST
##### Summary

User Follow other users

##### Description

need token in cookie, need username who is followed

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| username | body | username in post request body | Yes | string |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 201 | <b>Success</b>. Follow Successfully | [entity.ResponseMsg](#entityresponsemsg) |
| 400 | <b>Failure</b>. Bad Parameters or User not exist or User has followed. | [entity.ResponseMsg](#entityresponsemsg) |
| 500 | <b>Failure</b>. Server Internal Error. | [entity.ResponseMsg](#entityresponsemsg) |

##### Security

| Security Schema | Scopes |
| --- | --- |
| ApiAuthToken | |

### /user/followees

#### POST
##### Summary

Get User's followees

##### Description

need token in cookie

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| username | body | username in post request body | Yes | string |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 201 | <b>Success</b>. Search Successfully | [entity.UserFollows](#entityuserfollows) |
| 400 | <b>Failure</b>. Bad Parameters. | [entity.ResponseMsg](#entityresponsemsg) |
| 500 | <b>Failure</b>. Server Internal Error. | [entity.ResponseMsg](#entityresponsemsg) |

##### Security

| Security Schema | Scopes |
| --- | --- |
| ApiAuthToken | |

### /user/followers

#### POST
##### Summary

Get User's followers

##### Description

need token in cookie

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 201 | <b>Success</b>. Search Successfully | [entity.UserFollows](#entityuserfollows) |
| 400 | <b>Failure</b>. Bad Parameters. | [entity.ResponseMsg](#entityresponsemsg) |
| 500 | <b>Failure</b>. Server Internal Error. | [entity.ResponseMsg](#entityresponsemsg) |

##### Security

| Security Schema | Scopes |
| --- | --- |
| ApiAuthToken | |

### /user/login

#### POST
##### Summary

Admin / Regular User login

##### Description

only need strings username & password

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| UserInfo | body | only needs username and password | Yes | [entity.UserInfo](#entityuserinfo) |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | <b>Success</b>. User Login Successfully | [entity.ResponseMsg](#entityresponsemsg) |
| 400 | <b>Failure</b>. Bad Parameters or Username / Password incorrect | [entity.ResponseMsg](#entityresponsemsg) |
| 500 | <b>Failure</b>. Server Internal Error. | [entity.ResponseMsg](#entityresponsemsg) |

### /user/logout

#### POST
##### Summary

Admin / Regular User logout

##### Description

need strings username in post request, need token in cookie

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| username | body | username in post request body | Yes | string |

##### Responses

| Code | Description |
| ---- | ----------- |

##### Security

| Security Schema | Scopes |
| --- | --- |
| ApiAuthToken | |

### /user/password

#### POST
##### Summary

Admin & Regular Update Password

##### Description

need token in cookie, need Username, Password, NewPassword

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| UserInfo | body | need Username, Password, NewPassword | Yes | [entity.UserInfo](#entityuserinfo) |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 201 | <b>Success</b>. Update Password Successfully | [entity.ResponseMsg](#entityresponsemsg) |
| 400 | <b>Failure</b>. Bad Parameters or Password not match | [entity.ResponseMsg](#entityresponsemsg) |
| 500 | <b>Failure</b>. Server Internal Error. | [entity.ResponseMsg](#entityresponsemsg) |

##### Security

| Security Schema | Scopes |
| --- | --- |
| ApiAuthToken | |

### /user/register

#### POST
##### Summary

Register a new Regular User

##### Description

only need strings username & password

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| UserInfo | body | Regular User Register only needs Username, Password(encoded by md5) & ForAdmin with false. | Yes | [entity.UserInfo](#entityuserinfo) |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 201 | <b>Success</b>. User Register Successfully | [entity.ResponseMsg](#entityresponsemsg) |
| 400 | <b>Failure</b>. Bad Parameters or User Has Existed | [entity.ResponseMsg](#entityresponsemsg) |
| 500 | <b>Failure</b>. Server Internal Error. | [entity.ResponseMsg](#entityresponsemsg) |

### /user/unfollow

#### POST
##### Summary

User Unfollow other users

##### Description

need token in cookie, need username who is followed

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| username | body | username in post request body | Yes | string |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 201 | <b>Success</b>. Unfollow Successfully | [entity.ResponseMsg](#entityresponsemsg) |
| 400 | <b>Failure</b>. Bad Parameters or User not exist. | [entity.ResponseMsg](#entityresponsemsg) |
| 500 | <b>Failure</b>. Server Internal Error. | [entity.ResponseMsg](#entityresponsemsg) |

##### Security

| Security Schema | Scopes |
| --- | --- |
| ApiAuthToken | |

### /user/update

#### POST
##### Summary

Update user information including Nickname, Birthday(yyyy-mm-dd), Gender(male / female / unknown), Department

##### Description

need token in cookie, need Nickname, Birthday(yyyy-mm-dd), Gender(male / female / unknown), Department

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| NewUserInfo | body | need Nickname, Birthday(yyyy-mm-dd), Gender(male / female / unknown), Department | Yes | [entity.NewUserInfo](#entitynewuserinfo) |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 201 | <b>Success</b>. Update Password Successfully | [entity.ResponseMsg](#entityresponsemsg) |
| 400 | <b>Failure</b>. Bad Parameters | [entity.ResponseMsg](#entityresponsemsg) |
| 500 | <b>Failure</b>. Server Internal Error. | [entity.ResponseMsg](#entityresponsemsg) |

##### Security

| Security Schema | Scopes |
| --- | --- |
| ApiAuthToken | |