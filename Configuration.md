# Configuration

The SISO application is mainly configured by altering the `config/config.yml` file. Only configure the part of the configuration file that is specified to be altered. 

**Note: remember to restart the application after altering the configuration files in order for the changes to take effect.**

## Whitelist

The whitelist option specifies the ranges from which it is allowed to create new repositories. By default it is set to the entire IPv4 IP range. The option uses the [[CIDR|https://en.wikipedia.org/wiki/Classless_Inter-Domain_Routing]] notation for specifying the network ranges. Multiple ranges can be specified if they are comma separated.

### Example
 
```
IP_WHITE_LIST: 192.168.0.0/24, 144.212.233.45/32
IP_WHITE_LIST: 0.0.0.0/0
``` 
## Language

The SISO application has currently support for the Dutch and English language. The default language is set to English but can be changed to Dutch by setting the `LOCALE` option. Possible options are:

- nl
- en

### Example
```
LOCALE: nl
LOCALE: en
``` 