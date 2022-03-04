# /Homepage
* Display hottest posts
* Path: `/api/queryList` (for now)
* Method: GET
* Input: 
   1. `count`: the number of pages that are loaded at once
   2. `type`: 'hottest' || 'latest'
   3. `groupName`: null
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


# /group
* basic information of a group
* Path: `/api/getGroupBasic` (for now)
* Method: GET
* Input: 
  1. groupName
* Return:
  1. groupOwner
  2. groupName
  3. groupDescription
  4. groupAvatar
  5. createdAt
  6. #member
     
# /group/component/hottest
* list of `posts` in the hottest order
* Path: `/api/getGroupPosts` (for now)
* Method: GET
* Input: 
  1. groupName
  2. type: hottest
* Return:
  1. list of posts, and each post should include postid, owner, title, logo, updatedAt, collection, like, reply, content

# /group/component/latest
* list of `posts` in the hottest order
* Path: `/api/getGroupPosts` (for now)
* Method: GET
* Input: 
  1. groupName
  2. type: lattest
* Return:
  1. list of posts, and each post should include postid, owner, title, logo, updatedAt, collection, like, reply, content
