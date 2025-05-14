# 12-factor app

## Configuration

Environment variables are used for configuration.

Unlike backend or SSR front-end, SPA front-end code :
- is served by static content server, then downloaded in many browsers, on which you can't modify environment variables;
- is compiled from framework instructions to native Js code.

You have 2 choices if you want the "same" artifact (built content) if all environments :
- alter the artifact before deploying on environement (static server);
- make an API call to back-end server to get the configuration (which is not **strictly speaking** environment variables).

[Source](https://softwareengineering.stackexchange.com/questions/376995/using-spa-single-page-application-in-production-with-separate-configuration-f)