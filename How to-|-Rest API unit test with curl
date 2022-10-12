## What is curl? 

cURL (`curl`) is command line utility for supporting HTTP, HTTPS, FTP, SFTP, SMTP, ect.

## curl installation

```bash
sudo apt install curl
```

## curl usage for TANGO Rest API unit test

For unit test of Rest APIs provided and exposed by TANGO containers, following options might be used.
* `-d, --data:<data>`: send specified data in HTTP `POST` request
* `-h, --header:<header>`: headers to supplied with HTTP request 
* `-X, --request`: the request method to use: [`GET` | `POST`]


### Usage example for HTTP GET style

```bash
cur -X GET "http://localhost:8080/hello?age=30"
```
* HTTP GET request had no body.
* URL should be surrounded by double quotes(`"`).

### Usage example for HTTP POST style
```bash
cur -d "key1=value1&key2=value2" \
    -H "Content-Type: application/x-www-form-urlencoded" \
    -X POST http://localhost:8000/data
```

You can use JSON formatted data with `-d` option as follows;

```bash
curl -d '{"key1":"value1", "key2":"value2"}' \
     -H "Content-Type: application/json" \
     -X POST http://localhost:8000/data
```

----

## References

For further information on curl, refer to 
* [curl POST examples - gists · GitHub](https://gist.github.com/subfuzion/08c5d85437d5d4f00e58)
* [Everything curl](https://everything.curl.dev/) - online book on curl