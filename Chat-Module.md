# CHAT Module Description
This module serves as an interface to manage messages in a chat between two users. It handles attachments upload to blob storage and the messages databases. 

# API methods 
The following methods build the module and take care of data management and error handling. 

## upload_message
<span style="color:orange">POST</span>

Uploads a message to the database under the *messages* collection. If message has any attachmenst like voice or video recordings, this function only takes in the link to the blob storage where this were prevoiously stored. 

*upload_message(sender_id, receiver_id, text, voice, video, timestamp)*

Inputs:
- sender_id: user id from sender of message
- receiver_id: user id from receiver of message 
- text: text content of the message 
- voice: link to voice attachment (optional)
- video: link to video attachment (optional)
- timestamp: time when message was sent 

Outputs:
A confirmation message to the user that the message was successfully uploaded into the database

In the case of an <span style="color:red">ERROR</span> the function returns a message to the user that the message and or receipients are invalid

Sample Call:
Send a POST request to the server with the needed input 
```
{
    "sender_id" : "<user_given_id>",
    "receiver_id" : "<user_given_id>",
    "text" : " This is a message",
    "voice" : null,
    "video" : "blob_storage/video/video1.mp4",
    "timestamp" : "12:45"
}
```

## retrieve_message
<span style="color:GREEN">GET</span>

Retrives all messages given a receiver_id. 

*retrieve_message(receiver_id)*

Inputs: 
- receiver_id: user id of the receiver of the messages

Outputs:
A json structure list with all messages with the given user id. 

```
[
    {
        "sender_id" : "<user_given_id>",
        "receiver_id" : "<user_given_id>",
        "text" : " This is a message",
        "voice" : null,
        "video" : "blob_storage/video/video1.mp4",
        "timestamp" : "12:45"
    },
    {
        "sender_id" : "<user_given_id>",
        "receiver_id" : "<user_given_id>",
        "text" : " This is a second message",
        "voice" : null,
        "video" : null,
        "timestamp" : "12:55"
    }
]
```

In the case of an <span style="color:red">ERROR</span> the function returns a message to the user that there are no messages or that the user is not a registered user. 

Sample Call:
Send a GET request to the server with the needed input 
```
{
    "receiver_id" : "<user_given_id>",
}
```

## search_by_keyword
<span style="color:GREEN">GET</span>

Searches inside a collection of messages for messages with the given keyword. The contsraint here is that user can only look at one conversation at a time, thus the input of receiver_id

*search_by_keyword(receiver_id, keyword)*

Inputs:
- receiver_id: user given id of the receiver of the messages 
- keyword: string for filter messages  

Outputs:
A json structure with the requested data. 
```
[
    {
        "sender_id" : "<user_given_id>",
        "receiver_id" : "<user_given_id>",
        "text" : " This is a message with keyword HELLO",
        "voice" : null,
        "video" : "blob_storage/video/video1.mp4",
        "timestamp" : "12:45"
    },
    {
        "sender_id" : "<user_given_id>",
        "receiver_id" : "<user_given_id>",
        "text" : " HELLO there",
        "voice" : null,
        "video" : null,
        "timestamp" : "4:35"
    },
    {
        "sender_id" : "<user_given_id>",
        "receiver_id" : "<user_given_id>",
        "text" : " This is a message",
        "voice" : "blob_storage/voice/voice1.mp3",
        "video" : "blob_storage/video/video2.mp4",
        "timestamp" : "2:34"
    },
]
```

In the case of an <span style="color:red">ERROR</span> the function returns a message to the user that the inputs are incorrect.

Sample Call: 
```
{
    "receiver_id" : "<user_generated_id>",
    "keyword" : string keyword
}
```

## blob_storage
Need to incorporate DataBase before implementing this function 