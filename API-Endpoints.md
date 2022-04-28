# List of all API endpoints
| URI                    | Method | Description                                   |
|------------------------|--------|-----------------------------------------------|
| /                      | GET    | main api index                                |
| /trees                 | GET    | returns a list of all trees                   |
| /trees                 | POST   | creates a single tree                         |
| /trees/:id             | GET    | returns a single tree                         |
| /trees/:id             | DELETE | deletes a single tree                         |
| /trees/:id/name        | PATCH  | updates the name of a tree                    |
| /trees/:id/description | PATCH  | updates the description of a tree             |
| /trees/:id/branches    | POST   | create a new branch for a tree                |
| /trees/:id/branches    | GET    | returns a list of all the branches in a tree  |
| /branches/:id          | GET    | returns a single branch                       |
| /branches/:id          | DELETE | deletes a single branch                       |
| /branches/:id/name     | PATCH  | updates the name of a branch                  |
| /branches/:id/position | PATCH  | updates the position of a branches endpoint   |
| /branches/:id/leaves   | GET    | returns a list of all the leaves for a branch |
| /branches/:id/leaves   | POST   | creates a new leaf for a branch               |
| /leaves/:id            | GET    | returns a single leaf                         |
| /leaves/:id            | DELETE | deletes a single leaf                         |
| /leaves/:id/name       | PATCH  | updates the name of a leaf                    |
| /leaves/:id/content    | PATCH  | updates the content of a leaf                 |
| /leaves/:id/position   | PATCH  | updates the position of a leaf                |
## Get All Trees
Returns a list of all existing trees
### Headers
Requires a valid user token
### URI
`/trees`
### Method
`GET`
## Create A Tree
## Get A Single Tree
## Delete A Tree
## Update Tree Name
## Update Tree Description
## Create A Branch
## Get All Tree Branches
## Get A Single Branch
## Delete A Branch
## Update Branch Name
## Update Branch Position
## Get All Branch Leaves
## Create A Leaf
## Get A Single Leaf
## Delete A Leaf
## Update Leaf Name
## Update Leaf Content
## Update Leaf Position