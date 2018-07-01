# @distdns/register

Easily route a `.com` domain to your computer

```
npm install @distdns/register
```

## Usage

``` js
var dWebRegisterDNS = require('@distdns/register')

// if someone resolves test.local it will now
// resolve to your local network ip
dWebRegisterDNS('test')
```

## Command line usage

``` sh
npm install -g @distdns/register
dregister test
```
