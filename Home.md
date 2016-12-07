BASE_URL: http://54.201.41.40:5000/

# Publish

1. POST BASE_URL/stream

   Request body: not required

   Response:

   ```json
   {
     "stream_id": 12
   }
   ```

2. Publish to rtmp://54.201.41.40/live/stream_id

# Play

1. GET BASE_URL/stream

   Response:

   ```json
   {
     "cover_ready": 1,
     "playing_num": 0,
     "status": "stop",
     "stream_id": 10
   }
   ```

2. If cover_ready == 1, get cover on BASE_URL/images/stream_id.jpg  

3. If status != "stop" then Play on rtmp://54.201.41.40/live/stream_id  
   else  Play on rtmp://54.201.41.40/vod/stream_id.flv  

# Register Phone
POST BASE_URL/register  
```json
{
	"reg_id": "test"
}
```

# Comment
POST BASE_URL/comment  
```json
{
	"content": "test",
        "stream_id": 10  
}
```