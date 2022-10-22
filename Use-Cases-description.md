# Use Case Diagram

![](https://github.com/hse-wasd-team/werec/blob/main/systemAnalysis/task5/useCaseDiagram.png)

# Use Cases Description

## Feature #0
Main functional of the web-client is available after authorization.

### Use case #0

| Use case Name | Sign Up |
| :---: | :-------: |
| **Actor** | Caretaker |
| **Description** | When first visiting web-application, User has to sign up  |
| **Pre-condition** |  User visits web-application for the first time |
| **Primary scenario** | 1a. User enters email and password in a registartion form |
|                  | 1b. User logs in using third-party source |
|                  | 2. User verifies email |
| **Post-condition** | User is logged in successfully, personal account is created |
| **Alternatives** | -- |

### Use case #1

| Use case Name | Login |
| :---: | :-------: |
| **Actor** | Caretaker |
| **Description** | User can access full functional of the web-client after authorization |
| **Pre-condition** |  User is signed up |
| **Primary scenario** | 1. User visits web-application |
|                  | 2a. User logs in via email & password |
|                  | 2b. User logs in using third-party source |
| **Post-condition** | User is logged in successfully |
| **Alternatives** | 2a. System displays error message if account does not exist, user may try to login again |

## Feature #1 
Personal video feed creation. Set up the feed by specifying: links to content creators, key word, mode (random videos, newest videos, etc.), quantity of videos per request.

### Use case #2

| Use case Name | Create feed |
| :---: | :-------: |
| **Actor** | Caretaker |
| **Description** | User can create personal video feed by setuping feed configuration |
| **Pre-condition** |  User is logged in |
| **Primary scenario** | 1. User creates new feed, specifying its name, description, visibility (public, private) |
|                  | 2. User adds configurations and fills the configuration form: provides keyword, list of sources related to this keyword and quantity of videos per request |
|                  | 3. User may add several configs to the created feed (optional) |
|                  | 4. User saves changes |
| **Post-condition** | 1. Feed is now displayed in User's personal account |
|                  | 2. Information on created feed with its configs is being sent to the database |
| **Alternatives** | 2. If feed doesn't contain any configurations, feed page displays 'No videos yet' message |

![](https://github.com/hse-wasd-team/werec/blob/main/systemAnalysis/finalpres/activityCreateFeed.png)

![](https://github.com/hse-wasd-team/werec/blob/main/systemAnalysis/finalpres/coopeartionCreateFeed.png)


## Feature #2
Manage feeds in personal account.

### Use case #3. 

| Use case Name | Edit feed |
| :---: | :-------: |
| **Actor** | Caretaker |
| **Description** | User can edit feed components and configurations |

### Use case #4

| Use case Name | Delete feed |
| :---: | :-------: |
| **Actor** | Caretaker |
| **Description** | User can delete feed from list of feeds in personal account |

## Feature #3
Connect ward's messenger to a bot. Type keyword in messenger and receive portion of videos.

### Use case #5 

| Use case Name | Connect to WeRec-bot |
| :---: | :-------: |
| **Actor** | Ward |
| **Description** | User should connect to a chot-bot to consume videos |

### Use case #6 

| Use case Name | Subscribe to feed |
| :---: | :-------: |
| **Actor** | Ward |
| **Description** | User can subscribe to shared feeds |
| **Pre-condition** | 1. User is connected to chat-bot |
|                   | 2. User had got unique code of feed |
| **Primary scenario** | 1. User connects to feed by typing unique code of the new feed |
|                      | 2. User subscribes to selected feed |
| **Post-condition** | 1. Feed is now in the User's subscriptions list |
| **Alternatives** | If unique code is not correct, bot will notify user about it |

### Use case #7

| Use case Name | Get videos |
| :---: | :-------: |
| **Actor** | Caretaker |
| **Description** | User can consume verified video content prepared specially for him |
| **Pre-condition** | 1. User is connected to chat-bot |
| **Primary scenario** | 1. User connects to feed from the list of subscriptions |
|                  | 2. User requests the list of available keywords |
|                  | 3. User selects keyword and gets portion of videos |
| **Post-condition** | |
| **Alternatives** | If no more videos are available, user will be notified |

![](https://github.com/hse-wasd-team/werec/blob/main/systemAnalysis/finalpres/cooperationGetvideos.png)

## Feature #4
Wards without caretakers can use prebuild feed.

### Use case #8 

| Use case Name | Share feed |
| :---: | :-------: |
| **Actor** | Caretaker |
| **Description** | User can make his feed public for others to watch and leave a review |

### Use case #9 

| Use case Name | View public feed |
| :---: | :-------: |
| **Actor** | Ward, Caretaker |
| **Description** | User can view public feeds, get unique codes to subscribe and leave a review |

### Use case #10 

| Use case Name | Leave review |
| :---: | :-------: |
| **Actor** | Ward |
| **Description** | User can rate and comment public feeds |

## Feature #5
Dump subscriptions data from external system. Login with your external platform account on WeRec, click on "import subscriptions" and choose channels that you want to add to your bot configuration.

### Use case #11

| Use case Name | Import subscriptions |
| :---: | :-------: |
| **Actor** | Caretaker |
| **Description** | User can add sources to feed configuration automatically by dumping subscription list from third-party platform |

## Feature #6
Export subscriptions to external system. Like the previous one but backwards, choose the channels (from any bot sources list) that you want to subscribe to on some external platform and in one click you will add all of them to your subscription list at once.

### Use case #12

| Use case Name | Export subscriptions |
| :---: | :-------: |
| **Actor** | Caretaker |
| **Description** | User can extend subscription list on third-party platform with channels from prefered feeds |

## Feature #7
Public channels compilations. Collect a subscriptions pool of your taste and publish it for others use. Score stars on your compilation, that will show people's appreciation.

## Feature #8 
Extend your bot from other people channels compilations. From a sources list of any shared bot you can easily add new channels to your own configuration.
