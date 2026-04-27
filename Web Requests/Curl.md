## Curl

To view the full HTTP request and response, we can simply add the **`-v`** verbose flag to our earlier commands, and it should print both the request and response:

```
curl inlanefreight.com -v
```

and more...

```
curl inlanefreight.com -vvv
```

If we were only interested in seeing the response headers, then we can use the `-I` flag to send a `HEAD` request and only display the response headers. Furthermore, we can use the `-i` flag to display both the headers and the response body (e.g. HTML code). The difference between the two is that `-I` sends a `HEAD` request (as will see in the next section), while `-i` sends any request we specify and prints the headers as well.

```
curl -I https://www.inlanefreight.com
```

use the `-A` to set our `User-Agent`

```
curl https://www.inlanefreight.com -A 'Mozilla/5.0'
```

`-i` to view the response headers:

```
curl -i http://<SERVER_IP>:<PORT>/
```

To provide the credentials through cURL, we can use the `-u` flag,

```
curl -u admin:admin http://<SERVER_IP>:<PORT>/
```

```
curl http://admin:admin@<SERVER_IP>:<PORT>/
```

```
curl -H 'Authorization: Basic YWRtaW46YWRtaW4=' http://<SERVER_IP>:<PORT>/
```

&nbsp;

Solution post

```bash
curl -X POST -d 'username=admin&password=admin' http://154.57.164.81:31688/ -i

```

```bash
curl -X POST -d '{"search":"flag"}' -b 'PHPSESSID=jn7uvtpb9kkqni1ulb444mq9q0' -H 'Content-Type: application/json' http://154.57.164.81:31688/search.php
```

```
curl http://<SERVER_IP>:<PORT>/api.php/city/london
```

## Read

We see that the result is sent as a JSON string. To have it properly formatted in JSON format, we can pipe the output to the `jq` utility, which will format it properly. We will also silence any unneeded cURL output with `-s`, as follows:

```
curl -s http://<SERVER_IP>:<PORT>/api.php/city/london | jq
```

```
curl -s http://<SERVER_IP>:<PORT>/api.php/city/le | jq
```

## Create

```
curl -X POST http://<SERVER_IP>:<PORT>/api.php/city/ -d '{"city_name":"HTB_City", "country_name":"HTB"}' -H 'Content-Type: application/json'
```

## Update

```
curl -X PUT http://<SERVER_IP>:<PORT>/api.php/city/london -d '{"city_name":"New_HTB_City", "country_name":"HTB"}' -H 'Content-Type: application/json'

```

## Delete

```
curl -X DELETE http://<SERVER_IP>:<PORT>/api.php/city/New_HTB_City
```

&nbsp;

```
curl -s http://154.57.164.74:30190/api.php/city | jq

curl -X PUT http://154.57.164.74:30190/api.php/city/london -d '{"city_name":"flag", "country_name":"(UK)"}' -H 'Content-Type: application/json'

curl -X DELETE http://154.57.164.74:30190/api.php/city/Birmingham
```