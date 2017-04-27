Welcome to the hackathon_team_shazaam wiki!

# Installation

Lancement du serveur (port 3001):

```sh
% cd hackathon_team_shazaam/server
% npm start
```

# Usage

## Prepare videos

## REST API

#### Example with positive response

```sh
% curl localhost:3001/id/snippet/123
{"status":{"msg":"Success","code":0,"version":"1.0"},"metadata":{"music":[{"external_ids":{"isrc":"USA371534400","upc":"886788355668"},"play_offset_ms":21940,"release_date":"2010-09-01","artists":[{"name":"Anton Karas"}],"genres":[{"name":"Jazz"}],"external_metadata":{"deezer":{"album":{"id":1614654},"artists":[{"id":7377}],"genres":[{"id":129}],"track":{"id":17261919}},"spotify":{"album":{"id":"7cO3hLk6fJ1awZ6ewz9B7X"},"artists":[{"id":"1N6hAy84Nd6KdUhr4BjXWS"}],"track":{"id":"2bU2KPpaJ37yQVK3jzyulz"}},"itunes":{"album":{"id":489209257},"track":{"id":489210368}}},"label":"Jackpot Records","title":"Holly Runs After Harry’s Shadow","duration_ms":141200,"album":{"name":"The Third Man (Original Motion Picture Soundtrack) [Bonus Track Version]"},"acrid":"ae709e61746ef003d1e40e75011af79b","result_from":1,"score":100},{"external_ids":{"isrc":"QM4TW1741585","upc":"191018674564"},"play_offset_ms":21760,"release_date":"1948-12-16","artists":[{"name":"Anton Karas"}],"label":"Poppydisc","external_metadata":{"deezer":{"album":{"id":"15204359"},"artists":[{"id":"7377"}],"track":{"id":"140983379"}}},"title":"Holly Runs After Harry's Shadow","duration_ms":141000,"album":{"name":"The Third Man: Anton Karas at the Zither"},"acrid":"2dd340ad3a9a7ffb734840a54787f714","result_from":1,"score":100}],"timestamp_utc":"2017-04-27 11:28:52"},"result_type":2}
```

#### example with no match

```sh
% curl localhost:3001/id/snippet/156
{"status":{"msg":"No result","code":1001,"version":"1.0"}}
```