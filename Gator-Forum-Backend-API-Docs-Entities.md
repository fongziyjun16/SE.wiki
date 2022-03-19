#### entity.ArticleComment

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| articleID | integer |  | No |
| commentID | integer |  | No |
| content | string |  | No |
| createDay | string |  | No |
| id | integer |  | No |
| username | string |  | No |

#### entity.ArticleCommentsInfo

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| ArticleComments | [ [entity.ArticleComment](#entityarticlecomment) ] |  | No |
| PageNO | integer |  | No |
| PageSize | integer |  | No |
| TotalPageNO | integer |  | No |

#### entity.ArticleDetail

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| CommunityName | string | _Example:_ `"big bang theory"` | No |
| Content | string | _Example:_ `"I love UF"` | No |
| ID | integer |  | No |
| NumComment | integer |  | No |
| NumFavorite | integer |  | No |
| NumLike | integer |  | No |
| Title | string | _Example:_ `"Gator Forum"` | No |
| TypeName | string | _Example:_ `"music"` | No |

#### entity.ArticleFavorite

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| articleID | integer |  | No |
| favoriteDay | string |  | No |
| id | integer |  | No |
| username | string |  | No |

#### entity.ArticleFavoritesInfo

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| ArticleFavorites | [ [entity.ArticleFavorite](#entityarticlefavorite) ] |  | No |
| PageNO | integer |  | No |
| PageSize | integer |  | No |
| TotalPageNO | integer |  | No |

#### entity.ArticleInfo

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| CommunityID | integer |  | No |
| Content | string | _Example:_ `"I love UF"` | No |
| ID | integer |  | No |
| Title | string | _Example:_ `"Gator Forum"` | No |
| TypeID | integer |  | No |

#### entity.ArticleOfES

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| Content | string |  | No |
| ID | integer |  | No |
| Title | string |  | No |
| Username | string |  | No |

#### entity.ArticleSearchInfo

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| PageNO | integer |  | No |
| PageSize | integer |  | No |
| SearchWords | string | _Example:_ `"Balala Magic Girl"` | No |

#### entity.ArticleType

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| create_Day | string |  | No |
| creator | string |  | No |
| description | string |  | No |
| id | integer |  | No |
| typeName | string |  | No |

#### entity.ArticleTypeInfo

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| Description | string | _Example:_ `"Discussion of Movie"` | No |
| TypeName | string | _Example:_ `"Movie"` | No |

#### entity.ArticlesForSearching

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| Articles | [ [entity.ArticleOfES](#entityarticleofes) ] |  | No |
| PageNO | integer |  | No |
| PageSize | integer |  | No |
| TotalPageNO | integer |  | No |

#### entity.Community

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| createDay | string |  | No |
| creator | string |  | No |
| description | string |  | No |
| id | integer |  | No |
| name | string |  | No |

#### entity.CommunityInfo

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| Creator | string | _Example:_ `"test1"` | No |
| Description | string | _Example:_ `"this is a test community"` | No |
| Name | string | _Example:_ `"community1"` | No |
| id | integer |  | No |

#### entity.CommunityMember

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| communityID | integer |  | No |
| joinDay | string |  | No |
| member | string |  | No |

#### entity.CommunityNameFuzzyMatch

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| Name | string | _Example:_ `"community1"` | No |
| PageNO | integer |  | No |
| PageSize | integer |  | No |

#### entity.NewCommentInfo

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| ArticleID | integer |  | No |
| CommentID | integer |  | No |
| Content | string | _Example:_ `"It is true"` | No |

#### entity.NewUserInfo

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| Birthday | string | _Example:_ `{}` | No |
| Department | string | _Example:_ `"CS:GO"` | No |
| Gender | string | _Example:_ `"male/female/unknown"` | No |
| Nickname | string | _Example:_ `"Peter Park"` | No |
| Username | string | _Example:_ `"jamesbond21"` | No |

#### entity.ResponseMsg

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| code | integer | _Example:_ `200` | No |
| message | string | _Example:_ `"process successfully"` | No |

#### entity.Space

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| capacity | number |  | No |
| id | integer |  | No |
| used | number |  | No |
| username | string |  | No |

#### entity.UserFiles

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| Filenames | [ string ] | _Example:_ `["\"xxx.jpg\"","\"xxx.png\"","\"xxx.gif\""]` | No |
| code | integer | _Example:_ `200` | No |
| message | string | _Example:_ `"process successfully"` | No |

#### entity.UserFollows

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| Users | [ string ] | _Example:_ `["\"spriderman\"","\"batman\"","\"ironman\""]` | No |
| code | integer | _Example:_ `200` | No |
| message | string | _Example:_ `"process successfully"` | No |

#### entity.UserInfo

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| ForAdmin | boolean |  | No |
| NewPassword | string | _Example:_ `"3ecb441b741bcd433288f5557e4b9118"` | No |
| Password | string | _Example:_ `"f9ae5f68ae1e7f7f3fc06053e9b9b539"` | No |
| Username | string | _Example:_ `"jamesbond21"` | No |
