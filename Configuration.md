# Configuration

The SISO application is mainly configured by altering the configuration file or by adding environmental variables.

**Note: options set as environmental variables take precedent then options set in the configuration file.**

## config.yml

The configuration file is located at `config/config.yml`.

**Note: remember to restart the application after altering the configuration files in order for the changes to take effect.**

### Whitelist

The whitelist option specifies the ranges from which it is allowed to create new repositories. By default it is set to the entire IPv4 IP range. The option uses the [[CIDR|https://en.wikipedia.org/wiki/Classless_Inter-Domain_Routing]] notation for specifying the network ranges. Multiple ranges can be specified if they are comma separated.
 
```
IP_WHITE_LIST: 192.168.0.0/24, 144.212.233.45/32, 2001:DB8::0/120
IP_WHITE_LIST: 0.0.0.0/0,::1
``` 
### Language

The SISO application has support for the Dutch and English language. The default language is set to English but can be changed to Dutch by setting the `LOCALE` option. Possible options are:

```
LOCALE: nl
LOCALE: en
``` 

## TLS Configuration

The SISO application requires TLS support in order to function. So when the SISO application is used as a standalone application, it will generate an unsigned certificate if no other certificate is present. The certificate and keys are located at:

- Key:  `tls/siso.key`
- Cert: `tls/siso.pem`

It is possible to implement another certificate by replacing these two files. The certificate itself is stored using the PEM format. 

## Branding

It is possible to add some sort of branding to the SISO application. This can be done by specifying a specific logo  which then will be shown at the top of the SISO application. The logo should be placed within the SISO application at `app/assets/images/logo.png`

** Note: run `rake assets:precompile` and restart the SISO application in order for the changes to take effect.**