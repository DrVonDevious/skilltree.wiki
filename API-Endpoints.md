### List of all API endpoints
| URI                    | Method | Description                                   |
|------------------------|--------|-----------------------------------------------|
| /                      | GET    | main api index                                |
| /trees                 | GET    | returns a list of all trees                   |
| /trees/:id             | GET    | returns a single tree                         |
| /trees/:id             | DELETE | deletes a single tree                         |
| /trees/:id/name        | PATCH  | updates the name of a tree                    |
| /trees/:id/description | PATCH  | updates the description of a tree             |
| /trees/:id/tiers       | POST   | create a new tier for a tree                  |
| /trees/:id/tiers       | GET    | returns a list of all the tiers in a tree     |
| /tiers/:id             | GET    | return a single tier                          |
| /tiers/:id             | DELETE | deletes a single tier                         |
| /tiers/:id/branches    | POST   | creates a new branch for a tier               |
| /tiers/:id/branches    | GET    | returns a list of all the branches for a tier |
| /branches/:id          | GET    | returns a single branch                       |
| /branches/:id          | DELETE | deletes a single branch                       |
| /branches/:id/position | PATCH  | updates the position of a branches endpoint   |
| /branches/:id/leaves   | GET    | returns a list of all the leaves for a branch |
| /branches/:id/leaves   | POST   | creates a new leaf for a branch               |
| /leaves/:id            | GET    | returns a single leaf                         |
| /leaves/:id            | DELETE | deletes a single leaf                         |
| /leaves/:id/name       | PATCH  | updates the name of a leaf                    |
| /leaves/:id/content    | PATCH  | updates the content of a leaf                 |