Every now an again there needs to be some breaking changes between NWebsec version. You'll find them documented here.

## NWebsec 4.x

### Removed support for the X-Content-Security-Policy and X-WebKit-Csp headers
Browser CSP implementations that honor these experimental headers tend to be buggy. The worst example being Safari 5, which often would completely break the site.

* You'll get a configuration error if you have these enabled in web.config
* You'll get a compilation error if you have these enabled through MVC attributes
