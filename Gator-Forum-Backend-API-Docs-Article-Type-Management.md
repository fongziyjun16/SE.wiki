### /articletype/all

#### GET
##### Summary

Get All Article Types

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | <b>Success</b>. Get Successfully | [ [entity.ArticleType](#entityarticletype) ] |
| 400 | <b>Failure</b>. Bad Parameters / Type has existed | [entity.ResponseMsg](#entityresponsemsg) |
| 500 | <b>Failure</b>. Server Internal Error. | [entity.ResponseMsg](#entityresponsemsg) |

### /articletype/create

#### POST
##### Summary

Create a new article type by admin user

##### Description

need token in cookie, need new article type information, cannot repeat type name

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| ArticleTypeInfo | body | New Article Type Information | Yes | [entity.ArticleTypeInfo](#entityarticletypeinfo) |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | <b>Success</b>. Create Successfully | [entity.ResponseMsg](#entityresponsemsg) |
| 400 | <b>Failure</b>. Bad Parameters / Type has existed | [entity.ResponseMsg](#entityresponsemsg) |
| 500 | <b>Failure</b>. Server Internal Error. | [entity.ResponseMsg](#entityresponsemsg) |

##### Security

| Security Schema | Scopes |
| --- | --- |
| ApiAuthToken | |

### /articletype/remove

#### POST
##### Summary

Admin user removes article type

##### Description

need token in cookie, need type name

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| TypeName | body | Type Name | Yes | string |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | <b>Success</b>. Remove Successfully | [entity.ResponseMsg](#entityresponsemsg) |
| 400 | <b>Failure</b>. Bad Parameters | [entity.ResponseMsg](#entityresponsemsg) |
| 500 | <b>Failure</b>. Server Internal Error. | [entity.ResponseMsg](#entityresponsemsg) |

##### Security

| Security Schema | Scopes |
| --- | --- |
| ApiAuthToken | |

### /articletype/update

#### POST
##### Summary

Admin user update article type description

##### Description

need token in cookie, need type name & new description

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| TypeName | body | Type Name | Yes | string |
| Description | body | Description | Yes | string |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | <b>Success</b>. Update Successfully | [entity.ResponseMsg](#entityresponsemsg) |
| 400 | <b>Failure</b>. Bad Parameters | [entity.ResponseMsg](#entityresponsemsg) |
| 500 | <b>Failure</b>. Server Internal Error. | [entity.ResponseMsg](#entityresponsemsg) |

##### Security

| Security Schema | Scopes |
| --- | --- |
| ApiAuthToken | |
