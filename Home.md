`nginx-sso` is intended to be used within the [`ngx_http_auth_request_module`](https://nginx.org/en/docs/http/ngx_http_auth_request_module.html) of Nginx to provide a single-sign-on for a domain using one central authentication directory.

Further documentation:

- [Nginx Implementation](Nginx-Implementation) describes how to configure Nginx to use nginx-sso
- [Main Configuration](Main-Configuration) explains the main parts of the configuration
- [Auth Provider Configuration](Auth-Provider-Configuration) contains a list of all available authentication (login) providers and instructions how to configure them
- [MFA Provider Configuration](MFA-Provider-Configuration) contains a list of all available multi-factor-auth providers and instructions how to configure them

Implementation examples:

- [Nginx Reverse Proxy for homelab services using SSO](Nginx-Reverse-Proxy-for-homelab-services-using-SSO) (by [@mjbnz](https://github.com/mjbnz): [Gist](https://gist.github.com/mjbnz/b402edf819a69e517b0c59710f291da9))
- [Using nginx-sso with haproxy and SPOE](Using-nginx-sso-with-haproxy-and-SPOE)