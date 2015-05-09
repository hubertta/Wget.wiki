Welcome to the Wget wiki!

This project is about adding two performance enhancements to wget: conditional
GET requests and TCP Fast Open.

Public version of GSoC proposal: http://pliki.h.trsk.org/gsoc/wget_public.pdf

### Useful links
* http date format: http://www.w3.org/Protocols/rfc2616/rfc2616-sec14.html
* if-modified-since and other conditionals field: https://tools.ietf.org/html/rfc7232#page-16
* tcp fast open: https://tools.ietf.org/html/rfc7413

### Interesting test cases
* Make sure that content disposition disables condget (or other way around)
* Check each subset of options: { timestamping, cond_get }
* What happens if If-Modified-Since is newer than Last-Modified on the server? (Not really wgets problem, but may be interesting.)