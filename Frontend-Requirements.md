# /user/login (+)
* user login interface
* Path: `/api/user/login` (login.js)
* Method: POST
* Input:
  1. `autoLogin`: true or false
  2. `username`
  3. `password`
  4. `type`: "account"
* Return:
  1. `code`: 
    * 200: success
    * 400: bad request || bad parameters
    * 500: server error
  2. `message`: token, used to set cookies; all request must carry this token

# /Homepage  (+)
* Display some posts (random right now)
* Path: `/api/article/getarticlelist` 
* Method: GET
* Input: 
   1. `PageNO`
   2. `PageSize`: how many posts are displayed at one page
* Return:
   1. `id`: post id
   2. `name`: the owner of this post
   3. `groupID`: group id
   4. `title`: title of the post
   6. `logo`: user profile photo (-)
   7. `group`: group name 
   8. `createdAt`: create time
   9. `content`: Content
   10. `updatedAt`: last update time (-)
   11. `collection`: number of collections 
   12. `like`: number of likes 
   13. `reply`: number of replies 
   14. `createdAt`: CreateDay

# /group/post (+)
* post page
* Path: `api/article/getone` (getPost.js)
* Method: GET
* Input: 
  1. `ID`: post id
  2. `username` (-)
* Return:
  1. `CommunityName`: group name
  2. `Title`
  3. `Content`
  4. `Owner` 
  5. `avatar` (-)
  6. `UpdatedAt` 
  7. `Liked`: if this user liked this post, return true; else return false 
  8. `Favorited`: if this user collected this post, return true; else return false
  9. `NumLike`: number of likes of this post
  10. `NumComment`: number of replies of this post
  11. `NumFavorite`: number of collections of this post
  12. `ID`: post id
  13. `TypeName`

# /group/post/components/collection (+)
* get users who collected this post
* Path: `/api/getCollection`
* Method: GET
* Input: 
  1. ID: post id
* Return:
  1. list of users:
    * `avatar` (-)
    * `name`

# /group/post/components/like (+)
* get users who liked this post
* Path: `/api/getLike`
* Method: GET
* Input: 
  1. ID: post id
* Return:
  1. list of users:
    * `avatar` (-)
    * `name`

# /group/post/components/reply (+)
* get reply list
* Path: `/api/articlecomment/getbyarticleid` (getPost.js)
* Method: GET
* Input: 
  1. `ID`: post id
  2. `PageNO`
  3. `PageSize`
* Return:
  1. `ArticleComments`:
    * ArticleID: post id
    * CommentID
    * ID
    * Username
    * avatar (-)
    * Content
    * CreateDay
    * likes (-)
  2. `PageNO`
  3. `PageSize`
  4. `TotalPageNO`

# /group/contents (+)
* basic information of a group
* Path: `/api/community/getone` (getGroupInfo.js)
* Method: GET
* Input: 
  1. `groupID`
  2. `username`
  3. `pageNO`
  4. `pageSize`
* Return:
  1. groupOwner: Creator
  2. groupName: Name
  3. groupDescription: Description
  4. groupAvatar (-)
  5. createdAt: CreateDay
  6. groupMember: Count
  7. id: data.ID
  8. ifexit: true || false; if this user a member of this group

# /group/component/latest (+)
* list of `posts` in the latest order
* Path: `/api/article/getarticlelistbycommunityid` (getGroupInfo.js)
* Method: GET
* Input: 
  1. id: groupID
  2. type: latest || hottest (-)
  3. pageNO
  4: pageSize
* Return:
  1. `posts`
    * id: ID
    * name: Username
    * title: Title
    * avatar (-)
    * updatedAt (-)
    * createdAt: CreateDay
    * collection: CountFavorite
    * like: CountLike
    * reply: CountComment
    * content: Content

# /account/center (+)
* include basic information, and tabs <Collection, Following, Follower, Blacklist>
* Path: `/api/user/getuserinfo` (user.js)
* Method: GET
* Input:
  1. username
* Return
  0. name 
  1. birthday 
  2. avatar (-)
  3. email (-) 
  4. signature (-)
  5. major: Department 
  6. country: (-)
  7. province/county: (-)
  8. city: (-)
  9. grade: (-)
  10. phone: (-)
  11. interests, in the format of {key:..., label:...} (-)
  12. courses, in the format of {key:..., label:...} (-)

# /search
* search
* Path: `/api/search` (for now)
* Method: GET
* Input: 
   1. `count`: the number of pages that are loaded at once
   2. `values`: search string
* Return:
   1. `id`: post id
   2. `owner`: the owner of this post
   4. `title`: title of the post
   6. `logo`: user profile photo
   7. `group`: group name
   9. `content`: first 100 words of the post
   10. `updatedAt`: last update time
   11. `collection`: number of collections
   12. `like`: number of likes
   13. `reply`: number of replies

# /account/selectGroups/created
* get **created** groups
* Path: `/api/getCreatedGroup` (for now)
* Method: GET
* Input: 
  1. userName
* Return:
  1. group id
  2. groupName
  3. groupDescription
  5. groupAvatar
  6. createdAt
  7. numberOfMember
  8. numberOfPost

# /account/selectGroups/joined
* get **joined** groups
* Path: `/api/getJoinedGroup` (for now)
* Method: GET
* Input: 
  1. userName
* Return:
  1. group id
  2. groupName
  3. groupDescription
  5. groupAvatar
  6. createdAt
  7. numberOfMember
  8. numberOfPost

# /form/createGroup
* create a new group, no duplicate name, maximum 5 groups per user
* Path: `/api/createGroup` (for now)
* Method: POST
* Input: 
  1. groupName
  2. groupDescription
  3. time (create time)
  4. userId
* Return:
  1. message 
    - Ok: success
    - Name: duplicate name
    - Count: more than 5 

# /form/createPost
* create a post
* Path: `/api/createPost` (for now)
* Method: POST
* Input: 
  1. groupName
  4. username
  2. title
  5. content
  3. time (create time)
* Return:
  1. message (success or not)
  2. postid (if success) 



     
# /group/component/hottest
* list of `posts` in the hottest order
* Path: `/api/getGroupPosts` (for now)
* Method: GET
* Input: 
  1. groupName
  2. type: hottest
* Return:
  1. list of posts, and each post should include postid, owner, title, avatar, updatedAt, collection, like, reply, content



# /group/management/components/analysis
* pending, haven't decide the content yet

# /group/management/components/basicInfo
* manage basic information of a group, can update information or delete group
## getBasicInfo()  
* get basic information of a group
* Path: `/api/getBasicInfo` (for now)
* Method: GET
* Input: 
  1. groupName
* Return:
  1. groupId
  2. name
  3. owner
  4. avatar
  5. description
  6. createdAt
## updateGroupInfo()
* update group information, note that only `name`, `avatar`, `description` are changeable
* Path: `/api/updateGroupInfo` (for now)
* Method: POST
* Input: 
  1. id
  2. owner
  3. name
  4. description
  5. createdAt
* Return:
  1. successful or not
## deleteGroup()
* Path: `/api/deleteGroup` (for now)
* Method: POST
* Input: 
  1. groupName
* Return:
  1. successful or not

# /group/management/components/member
* manage group members, can delete a member
## getMember()
* Path: `/api/getMember` (for now)
* Method: GET
* Input: 
  1. groupName
* Return:
  1. A list of members, each member has a avatar and username
## deleteMember()
* Path: `/api/deleteMember` (for now)
* Method: POST
* Input: 
  1. groupName
  2. username
* Return:
  1. successful or not

# /group/management/components/notification
PENDING

# /group/management/components/post
* manage posts, can delete a post
* Path: `/api/deletePost` (for now)
* Method: POST
* Input: 
  1. postid
* Return:
  1. successful or not

#/account/center/components/Collection
* Collection tab
## getPersonalCollection()
* Path: `/api/getPersonalCollection` (user.js)
* Method: GET
* Input:
  1. username
* Return
  1. lists of posts, each post has <id, owner, title, logo, group, updatedAt, collection, like, reply, content>
## removeCollection()
* Path: `/api/removeCollection`
* Method: POST
* Input: 
  1. username
  2. postid
* Return:
  1. successful or not

#/account/center/components/Follower
* Follower tab
## getPersonalFollower()
* Path: `/api/getPersonalFollower` (user.js)
* Method: GET
* Input:
  1. username
* Return
  1. lists of followers, each follower includes username and avatar, in the order of time
## removeFollower()
* Path: `/api/removeFollower` (user.js)
* Method: POST
* Input:
  1. username
  2. followerName
* Return
  1. successful or not

#/account/center/components/Following
* Following tab
## getPersonalFollowing()
* Path: `/api/getPersonalFollowing` (user.js)
* Method: GET
* Input:
  1. username
* Return
  1. lists of followings, each follower includes username and avatar, in the order of time
## removeFollowing()
* Path: `/api/removeFollowing` (user.js)
* Method: POST
* Input:
  1. username
  2. followingName
* Return
  1. successful or not

#/account/center/components/Blacklist
* Blacklist tab
## getPersonalBlacklist()
* Path: `/api/getPersonalBlacklist` (user.js)
* Method: GET
* Input:
  1. username
* Return
  1. lists of Blacklists, each Blacklist includes username and avatar, in the order of time
## removeBlacklist()
* Path: `/api/removeBlacklist` (user.js)
* Method: POST
* Input:
  1. username
  2. BlacklistName
* Return
  1. successful or not