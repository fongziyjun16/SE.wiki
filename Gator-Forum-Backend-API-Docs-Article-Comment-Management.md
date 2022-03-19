### /articlecomment/create

#### POST
##### Summary

Create a new comment to article or comment

##### Description

need token in cookie, need new article comment info, if comment to article, no need CommentID

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| ArticleInfo | body | Create New Comment | Yes | [entity.NewCommentInfo](#entitynewcommentinfo) |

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

### /articlecomment/delete/:id

#### POST
##### Summary

Delete a comment by id

##### Description

need token in cookie, need comment ID

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| id | query | Comment ID | Yes | string |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | <b>Success</b>. Delete Successfully | string |
| 400 | <b>Failure</b>. Bad Parameters / Info Error | string |

##### Security

| Security Schema | Scopes |
| --- | --- |
| ApiAuthToken | |

### /articlecomment/getbyarticleid

#### GET
##### Summary

get direct comments by article id

##### Description

need token in cookie, need article id, pageno, pagesize in url: "/articlecomment/getbyarticleid?id=&pageno=&pagesize="

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| articleid | query | Article ID | Yes | string |
| pageno | query | PageNO | Yes | string |
| pagesize | query | PageSize | Yes | string |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | <b>Success</b>. Search Successfully | [entity.ArticleCommentsInfo](#entityarticlecommentsinfo) |
| 400 | <b>Failure</b>. Bad Parameters / Info Error | string |
| 500 | <b>Failure</b>. Server Internal Error. | string |

##### Security

| Security Schema | Scopes |
| --- | --- |
| ApiAuthToken | |

### /articlecomment/getsub

#### GET
##### Summary

get sub comments by article id and comment id

##### Description

need token in cookie, need article id, comment id, pageno, pagesize in url: "/articlecomment/getbyarticleid?articleid=&commentid=&pageno=&pagesize="

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| articleid | query | Article ID | Yes | string |
| commentid | query | Comment ID | Yes | string |
| pageno | query | PageNO | Yes | string |
| pagesize | query | PageSize | Yes | string |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | <b>Success</b>. Search Successfully | [entity.ArticleCommentsInfo](#entityarticlecommentsinfo) |
| 400 | <b>Failure</b>. Bad Parameters / Info Error | string |
| 500 | <b>Failure</b>. Server Internal Error. | string |

##### Security

| Security Schema | Scopes |
| --- | --- |
| ApiAuthToken | |

