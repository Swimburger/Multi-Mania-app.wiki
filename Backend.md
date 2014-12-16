# Backend #
## Intro ##

For the backend we chose for an MVC framework called [SLIM framework](http://www.slimframework.com/).
We chose this framework because we highly prefer MVC structured applications, its very lightweight and it is very loose.

Though we don't create an extra Model layer but directly return SQL Data objects because of the very small requirements of the backend. The view is simply JSON.

## Structure ##

* index.php: Contains all routes, the controller with actions. The Repositories are called by the routes to perform data access.
* Repository: Contains a repository class for each model with all the required database interaction.
* Utilities: Contains utility functions for getting a PDO connection and contains a Params class where you can change the database parameters and debug parameter. The readme file on the project page gives more clarification for the parameters.
* Data: Contains a class that parses the data.xml file for importing and updating data into the database.

### Controller ###

Here is an example route.

```
#!php

$app->get('/speakers', 'getSpeakers');
...
/**
 * Gets the speakers for the talks
 */
function getSpeakers(){
    echo json_encode(SpeakerRepository::getSpeakers());
}

```
1. Define your route and corresponding function. You can also request a parameter in your route by prefixing it with a ':', fe: '/speakers/:id'
2. Define your function. You can accept the parameter with the same name and order as in your route, fe: getSpeakerById($id).

### Repository ###
Here is an example repository.

```
#!php

namespace Repositories;

use Utilities\Utilities;


/**
 * The repository contains all methods for interacting with the database for the Tag model
 *
 * Class TagRepository
 * @package Repositories
 */
class TagRepository{

    /**
     * @return array Return all tags
     */
    public static function getTags(){
        $sql_query = "SELECT * FROM tag";
        $con=Utilities::getConnection();
        $stmt   = $con->query($sql_query);
        return $stmt->fetchAll(\PDO::FETCH_ASSOC);
    }

    /**
     * @param $id int The id of the tag
     * @return mixed|null Returns the tag if found, else return null
     */
    public static function getTagById($id)
    {
        $sql_query = "SELECT * FROM tag WHERE id=:id;";
        $con=Utilities::getConnection();
        $stmt = $con->prepare($sql_query);
        if($stmt->execute(array(':id'=>$id))){
            return $stmt->fetch(\PDO::FETCH_ASSOC);
        }
        return null;
    }

    /**
     * @param $id int The id of the tag
     * @param $name string The name of the tag
     * @return bool Returns true if successful
     */
    public static function insertTag($id, $name)
    {
        $sql_query = "INSERT INTO tag VALUES (:id,:name);";
        $con=Utilities::getConnection();
        $stmt = $con->prepare($sql_query);
        return $stmt->execute(array(':id'=>$id,':name'=>$name));
    }

    /**
     * @param $id int The id of the tag
     * @param $name string the name of the tag
     * @return bool Returns true if successful
     */
    public static function updateTag($id, $name)
    {
        $sql_query = "UPDATE tag SET name=:name WHERE id=:id;";
        $con=Utilities::getConnection();
        $stmt = $con->prepare($sql_query);
        return $stmt->execute(array(':name'=>$name,':id'=>$id));
    }


}
```
The functions are all static. Always use parametrized queries when using a user provided parameter.
You can get a PDO connection with the Utilities::getConnection(); function.

## API ##
### talks ###

**GET /talks**

Return all talks.
* id: The id of the talk
* title: The title of the talk
* from: The start time of the talk
* to: The end of the talk
* content: The description of the talk
* room_id: The id of the room that the talk will occur at
* isKeynote: Is the talk a keynote or not?

Response:

```
#!json

[
    {
        "id":"1",
        "title":"Title of the talk",
        "from":"2014-05-19 09:30:00",
        "to":"2014-05-19 10:30:00",
        "content":"Description of the talk",
        "room_id":"1",
        "isKeynote":"true"
    },
    ...
]
```

### Tags ###

**GET /tags**

Return all tags.
* id: The id of the tag
* name: The name of the tag

Response:

```
#!json

[
    {
        "id":"1",
        "name":"INSP"
    },
    ...
]
```

### Rooms ###

**GET /rooms**

Return all rooms.
* id: The id of the room
* name: The name of the room

Response:

```
#!json

[
    {
        "id":"1",
        "name":"ROOM 1"
    },
    ...
]
```

### Speakers ###

**GET /speakers**

Return all speakers.
* id: The id of the speaker
* name: The name of the speaker

Response:

```
#!json

[
    {
        "id":"1",
        "name":"Mihai Corlan"
    },
    ...
]
```

### TalkTags ###

**GET /talk_tags**

Return all talkTags. This is to associate multiple tags with multiple talks
* talk_id: The id of the talk
* tag_id: The id of the tag

Response:

```
#!json

[
    {
        "talk_id":"1",
        "tag_id":"1"
    },
    ...
]
```

### TalkSpeakers ###

**GET /talk_speakers**

Return all talkSpeakers. This is to associate multiple speakers with multiple talks
* talk_id: The id of the talk
* speaker_id: The id of the speaker

Response:

```
#!json

[
    {
        "talk_id":"1",
        "speaker_id":"1"
    },
    ...
]
```

### News ###

**GET /news**

Return all newsItems.
* id: The id of the newsItem
* title: The title of the newsItem
* img: The image of the newsItem, a url to a online image resource
* short_description: Plain text short description of the news
* long_description: Plain text or HTML full description of the news

Response:

```
#!json

[
    {
        "id": "39",
        "title": "AFTERPARTY @ HOOCHIE COOCHIE",
        "img": "http://multi-mania.be/14/wp-content/uploads/hoochie-coochie-3-470x470.jpg",
        "short_description": "The Official Afterparty of the Multi-Mania conference will take place on May 20th, 2014 starting from 20:30 at Hoochie Coochie (Jan Persijnstraat 12, 8500 Kortrijk)..",
        "long_description": "<p>The Official Afterparty of the Multi-Mania conference will take place on May 20th, 2014 starting from 20:30 at Hoochie Coochie (Jan Persijnstraat 12, 8500 Kortrijk). Meet some of the Multi-Mania speakers, enjoy your free drink and show us your party moves.</p>",
        "importance": "0",
        "order": "0"
    },
    ...
]
```

### Users ###

**POST /users/:id**

Inserts a user.

Response: The response body will be the ":id" if inserted successfully

**GET /users/:userId/talks**

Response: The response looks like the GET /talks response with the difference that you get an extra property, isFavorite.

```
#!json

[
    {
        "id": "1",
        "title": "the title of the talk",
        "from": "2014-05-19 09:30:00",
        "to": "2014-05-19 10:30:00",
        "content": "The description of the talk.",
        "room_id": "1",
        "isKeynote": "true",
        "isFavorite": "true"
    },
    ...
]
```

**POST /users/:userId/talks/:talkId**

Favorite a talk for a user.

Response: The response will either be "success" or an error message.

**DELETE /users/:userId/talks/:talkId**

Unfavorite a talk for a user

Response: The response will either be "success" or an error message.

**GET /users/:userId/lastupdated**

Get the last time a user modified his favorites.

Response: The response will return the date like this "2014-12-16 23:06:43"