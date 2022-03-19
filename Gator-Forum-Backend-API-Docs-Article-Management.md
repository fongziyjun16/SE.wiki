### /article/create

#### POST
##### Summary

Create a new article

##### Description

need token in cookie, need new article info

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| ArticleInfo | body | Create New Article | Yes | [entity.ArticleInfo](#entityarticleinfo) |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | <b>Success</b>. Create Successfully | string |
| 400 | <b>Failure</b>. Bad Parameters / Info Error | string |
| 500 | <b>Failure</b>. Server Internal Error. | string |

##### Security

| Security Schema | Scopes |
| --- | --- |
| ApiAuthToken | |

### /article/delete/:id

#### GET
##### Summary

Delete Article By ID

##### Description

need token in cookie, need new article id

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| id | query | Article ID | Yes | string |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | <b>Success</b>. Delete Successfully no matter what | string |
| 400 | <b>Failure</b>. Bad Parameters | string |

##### Security

| Security Schema | Scopes |
| --- | --- |
| ApiAuthToken | |

### /article/getone

#### GET
##### Summary

Get One Article By ID

##### Description

need token in cookie, need ID, /getone?id=

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| id | query | Article ID | Yes | integer |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | <b>Success</b>. Get Successfully | [entity.ArticleDetail](#entityarticledetail) |
| 400 | <b>Failure</b>. Bad Parameters / Not Found | string |
| 500 | <b>Failure</b>. Server Internal Error. | string |

##### Security

| Security Schema | Scopes |
| --- | --- |
| ApiAuthToken | |

### /article/search

#### GET
##### Summary

Get Articles By Search Words

##### Description

need token in cookie, need article search info

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| ArticleSearchInfo | body | Article ID | Yes | [entity.ArticleSearchInfo](#entityarticlesearchinfo) |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | <b>Success</b>. Get Successfully | [entity.ArticlesForSearching](#entityarticlesforsearching) |
| 400 | <b>Failure</b>. Bad Parameters / Not Found | string |
| 500 | <b>Failure</b>. Server Internal Error. | string |

##### Security

| Security Schema | Scopes |
| --- | --- |
| ApiAuthToken | |

### /article/update

#### POST
##### Summary

Update Article Title or Content By ID

##### Description

need token in cookie, need ID, Title, Content in article info only

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| ArticleInfo | body | Update Article Info | Yes | [entity.ArticleInfo](#entityarticleinfo) |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | <b>Success</b>. Update Successfully | string |
| 400 | <b>Failure</b>. Bad Parameters / Not Found | string |
| 500 | <b>Failure</b>. Server Internal Error. | string |

##### Security

| Security Schema | Scopes |
| --- | --- |
| ApiAuthToken | |
