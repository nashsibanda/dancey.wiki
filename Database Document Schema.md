# Database Document Schema

## Model Schemas

### User

| property   | datatype | info                                                              |
| ---------- | -------- | ----------------------------------------------------------------- |
| username   | string   | required                                                          |
| firstName  | string   | required                                                          |
| lastName   | string   | required                                                          |
| birthday   | date     |
| email      | string   | required                                                          |
| location   | string   | required; from enumerated countries list                          |
| password   | string   | required, hashed on signup                                        |
| comments   | refArray |
| reviews    | refArray |
| deleted    | bool     |                                                                   |
| isAdmin    | bool     | for top-level site admins only                                    |
| sellerId   | ref      | refers to seller account this user administrates; default is null |
| timestamps | datetime | auto-generated on creation and update                             |

### Release

| property               | datatype    | info                                              |
| ---------------------- | ----------- | ------------------------------------------------- |
| title                  | string      | required                                          |
| mainArtists            | refsArray   | refers to personnel                               |
| personnel              | objectArray | refers to personnel, with roles (see below)       |
| trackListing           | object      | object keys are track order, values are track IDs |
| label                  | string      |
| description            | text        |
| releaseCountry         | string      | from enumerated countries list                    |
| originalReleaseCountry | string      | from enumerated countries list                    |
| format                 | string      | from enumerated formats list                      |
| releaseYear            | number      | between 1890 and 2030                             |
| images                 | objectArray | array of image objects (see below)                |
| reviews                | refArray    |
| comments               | refArray    |
| deleted                | bool        |                                                   |
| timestamps             | datetime    | auto-generated on creation and update             |

### Track

| property        | datatype  | info                                            |
| --------------- | --------- | ----------------------------------------------- |
| title           | string    | required                                        |
| mainArtists     | refsArray | refers to main artist/s on release listing      |
| personnel       | refsArray | refers to personnel                             |
| writers         | refsArray | refers to personnel                             |
| duration        | number    | required; stored in seconds, displayed in MM:SS |
| originalVersion | ref       | points to original version of cover songs       |
| comments        | refArray  |
| reviews         | refArray  |
| deleted         | bool      |                                                 |
| timestamps      | datetime  | auto-generated on creation and update           |

### Personnel

| property        | datatype    | info                                  |
| --------------- | ----------- | ------------------------------------- |
| name            | string      | required                              |
| alsoKnownAs     | stringArray |
| dateOfBirth     | date        |
| countryOfOrigin | string      | from enumerated countries list        |
| images          | objectArray | array of image objects (see below)    |
| comments        | refArray    |
| reviews         | refArray    |
| deleted         | bool        |                                       |
| timestamps      | datetime    | auto-generated on creation and update |

### Product

| property    | datatype    | info                                      |
| ----------- | ----------- | ----------------------------------------- |
| releaseId   | ref         | required                                  |
| price       | int         | required                                  |
| currency    | string      | required; from enumerated currencies list |
| condition   | string      | from enumerated list                      |
| description | string      |
| sellerId    | ref         | required                                  |
| images      | objectArray | array of image objects (see below)        |
| comments    | refArray    |
| deleted     | bool        |                                           |

### Seller

| property     | datatype | info                                     |
| ------------ | -------- | ---------------------------------------- |
| sellerName   | string   | required                                 |
| adminUserIds | refArray | users who can administer this seller     |
| location     | string   | required; from enumerated countries list |
| comments     | refArray |
| reviews      | refArray |
| deleted      | bool     |                                          |
| timestamps   | datetime | auto-generated on creation and update    |

### Review

| property     | datatype | info                                  |
| ------------ | -------- | ------------------------------------- |
| rating       | int      | required, from 1 to 5                 |
| body         | string   | optional                              |
| userId       | ref      | required; review author ID            |
| username     | ref      | required; review author username      |
| comments     | refArray |
| likes        | map      | userIds are keys, deleted on unlike   |
| resourceType | string   | required; from enumerated model list  |
| resourceId   | ref      | required; resource id                 |
| deleted      | bool     |                                       |
| timestamps   | datetime | auto-generated on creation and update |

### Comment

| property        | datatype | info                                  |
| --------------- | -------- | ------------------------------------- |
| userId          | ref      | required; comment author ID           |
| username        | ref      | required; comment author username     |
| body            | ref      | required                              |
| parentCommentId | ref      |                                       |
| deleted         | bool     |                                       |
| likes           | map      | userIds are keys, deleted on unlike   |
| resourceType    | string   | required; from enumerated model list  |
| resourceId      | ref      | required; resource id                 |
| timestamps      | datetime | auto-generated on creation and update |

## Sub-Document Schemas

### Images

| property    | datatype | info                                                        |
| ----------- | -------- | ----------------------------------------------------------- |
| description | string   |                                                             |
| imageUrl    | string   | URI to image file                                           |
| mainImage   | bool     | denotes the main image for this document; defaults to false |

### Release Personnel

| property    | datatype | info                |
| ----------- | -------- | ------------------- |
| personnelId | ref      | refers to personnel |
| role        | string   |                     |

## Dependencies

- User
  - Seller
    - Product
  - Review
  - Comment
