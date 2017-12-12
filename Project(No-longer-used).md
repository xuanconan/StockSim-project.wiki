# Project Description

## Project Name
Gamehub

## Collaborator
Yu Liu, Xuan Ke, Dujia Guo

## Problem Statement
Nowadays, there is a phenomenon that game is more and more popular not only because it can be played, but because people could watch teams playing games, which is similar to traditional games like NBA, NFL, etc. Therefore, there will be huge demand for people watching games and get information of their favorite teams. Therefore, it's meaningful to build a gamer-oriented website under the circumstances.

## Proposed Solution
The solution to the above problem is creating a platform where people can choose their preference and optimize their source of information. We will use API to get related information from different source and sort them into organized columns. Then we will render information to user's website according to the preference. 

## Domain Object
* Games
* Teams
* News
* Articles
* Videos

## Users
* Anonymous
* General users
* Member users
* Media
* Administrators
* Senior administrators

## User Goals
| User Goal                         | Anonymous | General User | Member User | Media | Administrator | Advance Administrator |
|-----------------------------------|-----------|--------------|-------------|-------|---------------|-----------------------|
| Login to the website              |           | *            | *           | *     | *             | *                     |
| Send message to a user            |           | *            | *           | *     | *             | *                     |
| Search other users                | *         | *            | *           | *     | *             | *                     |
| View profile of other users       | *         | *            | *           | *     | *             | *                     |
| Follow a user                     |           | *            | *           |       |               |                       |
| View general content              | *         | *            | *           | *     | *             | *                     |
| View content exclusive for member |           |              | *           | *     | *             | *                     |
| Post articles                     |           | *            | *           | *     | *             | *                     |
| Manage users                      |           |              |             |       | *             | *                     |
| Manage administrators             |           |              |             |       | *             | *                     |


## User Relations

| User Relation (From/To) | Anonymous | General User                        | Member User                         | Media        | Administrator                      | Advance Administrator             |
|-------------------------|-----------|-------------------------------------|-------------------------------------|--------------|------------------------------------|-----------------------------------|
| Anonymous               |           |                                     |                                     |              |                                    |                                   |
| General User            |           | follow,unfollow,send message, block | follow,unfollow,send message, block | send message | Delete,Send message,Manage content | Delete,Sendmessage,Manage content |
| Member User             |           | follow,unfollow,send message, block | follow,unfollow,send message, block | send message | Delete,Sendmessage,Manage content  | Delete,Sendmessage,Manage content |
| Media                   |           | follow,unfollow,send message        | follow,unfollow,send message        |              | Delete,Sendmessage,Manage content  | Delete,Sendmessage,Manage content |
| Administrator           |           |                                     |                                     |              |                                    | Add,Delete                        |
| Advance Administrator   |           |                                     |                                     |              |                                    |                                   |


## User/Domain Object Relation

| User/Domain Object Relation (From/To) | Anonymous          | General User                    | Member User            | Media            | Administrator    | Advance Administrator |
|---------------------------------------|--------------------|---------------------------------|------------------------|------------------|------------------|-----------------------|
| Games                                 | View(Partial),Like | View(Partial),Comment,Like      | View,Comment,Like      | View,Post,Manage | View,Post,Manage | View,Post,Manage      |
| Teams                                 | View(Partial),Like | View(Partial),Comment,Like      | View,Comment,Like      | View,Post,Manage | View,Post,Manage | View,Post,Manage      |
| News                                  | View(Partial),Like | View(Partial),Comment,Like      | View,Comment,Like      | View,Post,Manage | View,Post,Manage | View,Post,Manage      |
| Articles                              | View(Partial),Like | View(Partial),Comment,Post,Like | View,Comment,Post,Like | View,Post,Manage | View,Post,Manage | View,Post,Manage      |
| Videos                                | View(Partial),Like | View(Partial),Comment,Post,Like | View,Comment,Post,Like | View,Post,Manage | View,Post,Manage | View,Post,Manage      |


## Object Relations

| Object Relation (From/To) | Games                                 | Teams                                 | News                      | Articles                      | Videos                      |
|---------------------------|---------------------------------------|---------------------------------------|---------------------------|-------------------------------|-----------------------------|
| Games                     |                                       | A team has its game list              | News are grouped by games | Articles are grouped by games | Videos are grouped by games |
| Teams                     | A game has a list of related teams    |                                       | News are grouped by teams | Articles are grouped by teams | Videos are grouped by teams |
| News                      | A game has a list of related news     | A team has a list of related news     |                           |                               |                             |
| Articles                  | A game has a list of related articles | A team has a list of related articles |                           |                               |                             |
| Videos                    | A game has a list of related videos   | A team has a list of related videos   |                           |                               |                             |


