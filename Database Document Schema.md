# Database Document Schema

## User

| property     | datatype | info                                     |
| ------------ | -------- | ---------------------------------------- |
| username     | string   | required                                 |
| first name   | string   | required                                 |
| last name    | string   | required                                 |
| birthday     | date     |
| email        | string   | required                                 |
| location     | string   | required; from enumerated countries list |
| passwordHash | string   | required, generated on signup            |
| dateCreated  | date     | required, generated on signup            |

## Release

| property     | datatype  | info                                                        |
| ------------ | --------- | ----------------------------------------------------------- |
| title        | string    | required                                                    |
| main artist  | refsArray | required; refers to personnel                               |
| personnel    | refsArray |
| releaseDate  | date      |
| trackListing | object    | required; object keys are track order, values are track IDs |
| label        | string    |
| coverArt     | url       | AWS blog reference                                          |
| description  | text      |
| duration     | int       | required; generated from track lengths                      |

## Track

| property        | datatype  | info                                                 |
| --------------- | --------- | ---------------------------------------------------- |
| title           | string    | required                                             |
| artist          | refsArray | required; refers to main artist/s on release listing |
| releases        | refsArray | required                                             |
| length          | int       | required; stored in seconds, displayed in MM:SS      |
| originalVersion | ref       | points to original version of cover songs            |

## Personnel

| property        | datatype    | info                                                 |
| --------------- | ----------- | ---------------------------------------------------- |
| name            | string      | required                                             |
| alsoKnownAs     | stringArray |
| dateOfBirth     | date        |
| countryOfOrigin | string      | from enumerated countries list                       |
| appearsOn       | object      | required; object properties are "release" and "role" |

## Product

| property    | datatype | info                                      |
| ----------- | -------- | ----------------------------------------- |
| release     | ref      | required                                  |
| price       | int      | required                                  |
| currency    | string   | required; from enumerated currencies list |
| condition   | string   | required; from enumerated list            |
| description | string   |
| seller      | ref      | required                                  |

## Seller

| property | datatype | info                                        |
| -------- | -------- | ------------------------------------------- |
| name     | string   | required                                    |
| user     | ref      | for individuals registered as general users |
| location | string   | required; from enumerated countries list    |

## Review

| property | datatype | info                                                       |
| -------- | -------- | ---------------------------------------------------------- |
| rating   | int      | required, from 1 to 5                                      |
| body     | string   | optional                                                   |
| entity   | ref      | required; either seller, track, user (as buyer) or release |
