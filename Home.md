Welcome to the Wget wiki!

### Interesting test cases
* Make sure that content disposition disables condget (or other way around)
* Check each subset of options: { timestamping, cond_get }
* What happens if If-Modified-Since is newer than Last-Modified on the server? (Not really wgets problem, but may be interesting.)