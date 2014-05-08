**Nobody on the Internet could figure it out so why not show you how to do it..It's simple, really..This was done on windows, so if you're using Ubuntu or something with apache2 you need to figure out the equivalents.**

_vi httpd-ssl.conf_

**The first two lines are the most important.**
`LoadModule headers_module modules/mod_headers.so`
`Header set Access-Control-Allow-Origin: "*"`
`<VirtualHost *:443>`
`ServerName www.rizz2pro.com`
`SSLEngine on`
        `SSLProxyEngine On`
        `SSLCertificateFile "C:/Program Files (x86)/Apache Software Foundation/Apache2.2/conf/rizz2pro.crt"`
		`SSLCertificateKeyFile "C:/Program Files (x86)/Apache Software Foundation/Apache2.2/conf/rizz2pro.key"`
        


`ProxyPass / http://localhost:7000/`
`ProxyPassReverse / http://localhost:7000/`
`</VirtualHost>`

Restart apache/httpd and you should be all set. 


