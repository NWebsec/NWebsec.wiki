Every now an again there needs to be some breaking changes between NWebsec version. You'll find them documented here.

## NWebsec 4.x

### Removed support for the X-Content-Security-Policy and X-WebKit-Csp headers
* You'll get a configuration error if you have these enabled in web.config
* You'll get a compilation error if you have these enabled through MVC attributes
