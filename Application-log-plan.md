Log structures (wrapper function):



Api events:
1. 


Application exceptions:
1. 

====

Sample

```
logger.debug('Summary of debug', {freeObj: null})
{
  'channel': 'application',
  'level': 'debug',
  'message': 'Summary of debug',
  'payload': {freeObj: null}
}
logger.info('GET /login', {params})
{
  'channel': 'application',
  'level': 'info',
  'message': 'GET /login',
  'payload': {params}
}
logger.metric('login', {likecoinID})
{
  'channel': 'metric',
  'event': 'login',
  'payload': {likecoinId}
}
logger.metric('upload', {imgSha})
{
  'channel': 'metric',
  'event': 'upload',
  'payload': {imgSha},
  'user': {userIDfromrequest}
}
```
