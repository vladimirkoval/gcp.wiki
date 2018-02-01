# [HowTo] Three ways to configure redirect HTTP to HTTPS on load balancing network service google cloud platform

When I've started using GCP after AWS I was very surprised that there no such a simple thing like redirect all HTTP traffic to HTTPS on the load balancer. If you try to google solution you will find one of the most popular answers on [stackoverflow](https://serverfault.com/questions/862725/how-can-you-redirect-http-to-https-gcp-load-balancing) and [issue](https://issuetracker.google.com/issues/35904733) on google issue tracker where people praying to add this feature. Also, you can [vote for this feature](https://googlecloudplatform.uservoice.com/forums/302616-load-balancing/suggestions/31951531-allow-http-to-redirect-to-https-automatically). I will describe this solution and two others that I made up. And you can choose which one is a better fit for you.

***

## Most popular redirect on backend web server
### Frontend
To use Load Balancer with one IP address for HTTP and HTTPS you should reserve external IP address. And use it in LB creation process. This helps when you want to use one DNS record for HTTP and HTTPS traffic -- it looks obvious, but not in GCP.

### Backend
The easiest way is to add a redirect on backend server. Most popular solution for nginx. GCP LB add header to every request so just add small check in site configuration
`/etc/nginx/conf.d/default.conf`:
```
if ($http_x_forwarded_proto = "http") { 
  return 301 https://$host$request_uri; 
}
```

Also I will recommend to add [HSTS](https://en.wikipedia.org/wiki/HTTP_Strict_Transport_Security) header:

```add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;```

A browser will remember use HTTPS for all request on your domain. 

And add custom log format to track request HTTP/HTTPS:
```
log_format gcp-lb-ext '$remote_addr - $remote_user [$time_local] '
                    '"$request" $status $body_bytes_sent '
                    '"$http_referer" "$http_user_agent" '
                        '"$http_x_forwarded_proto"';
access_log /var/log/nginx/access.log gcp-lb-ext;
```

If you want to enable caching on Load Balancer with Cloud CDN add [header](http://nginx.org/en/docs/http/ngx_http_headers_module.html):
```
add_header Cache-Control public;
expires 1h;
```

### Pluses & Minuses
**+**: it is easy, you do not need to do a lot of configurations

**-**: on every client request nginx will check this condition and most of them will be already over HTTPS

***

## Cloud storage with static website redirect HTTP traffic to HTTPS

### Frontend 
As in the previous configuration you should reserve static IP. In the previous configuration you have created one LB for both HTTP and HTTPS. In this solution you should create one LB for HTTP traffic(routed to storage backend) and another for HTTPS(routed to compute instances group). 

### Backend
For HTTP traffic create bucket in Google Cloud Storage. Create and upload `index.html`:
```
<!DOCTYPE HTML>
<meta charset="UTF-8">
<meta https-equiv="refresh" content="1; url=https://example.com">
<script>
  window.location.href = "https://example.com"
</script>
<title>Page Redirection</title>
<!-- Note: don't tell people to `click` the link, just tell them that it is a link. -->
If you are not redirected automatically, follow the <a href='https://example.com'>link to example</a>
```
This index.html redirect all browsers to `https://example.com` -- replace it with your own URL.

Then we define behavior for requests. 
```
gsutil web set -m index.html -e index.html gs://example.com
```
`-m` -- Specifies the object name to serve when a bucket listing is requested

`-e` -- Specifies the error page to serve when a request is made for a non-existent object

Please read detailed info here: https://cloud.google.com/storage/docs/gsutil/commands/web

Allow clients to read `index.html`:
```
gsutil acl ch -u AllUsers:R gs://example.com/index.html
```

The greatest thing that `index.html` is perfectly cached on CDN servers (enable CDN in Load Balancer configuration). Just add headers for cache:
```
gsutil -m setmeta -h "Cache-Control:public, max-age=3600"  gs://example.com/index.html
```

For HTTPS traffic you should mostly the same things as in the previous scenario. **But without redirect on backend**. Add HSTS header, add custom log format.

### Pluses & Minuses
**+**: HTTP to HTTPS redirect will be incredibly fast as it closer to the users than backends server

**-**: the redirect is static. in this redirect you will miss any URI in the link

***

## Cloudflare free plan with automatic HTTPS rewrites
Configuration is absolutely similar as in the first solution. But rewrite HTTP to HTTPS traffic and HSTS enables on Cloudflare side. And you need only configure load balancer accepts HTTP or HTTPS traffic from Cloudflare. And there is the issue: clients real IP. Google Cloud Load Balancer does not provide any headers to backend with client real ip header `x-forwarded-for` or `CF-Connecting-IP`

You need to decide use or not google load balancer in this setup.

### Cloudflare Setup
Sign up and migrate DNS zone to Cloudflare DNS servers. It takes 5-10 minutes. And zone transferring depends on DNS provider. I've tried on Namecheap and it took few minutes.

In "Crypto" section enable "Always use HTTPS" and "Automatic HTTPS Rewrites". And that's all.

There is a lot of other useful options like HSTS, Caching, Page Rules, Firewall, etc.

Change SSL encryption to Full (traffic will be encrypted between Cloudflare and Client, and between Cloudflare and GCP). 

### Backend Setup

You can set up only HTTPS frontend with free SSL certificate from Cloudflare.

To log client real ip address on backend add config
```
### Cloudflare IP
set_real_ip_from 103.21.244.0/22;
set_real_ip_from 103.22.200.0/22;
set_real_ip_from 103.31.4.0/22;
set_real_ip_from 104.16.0.0/12;
set_real_ip_from 108.162.192.0/18;
set_real_ip_from 131.0.72.0/22;
set_real_ip_from 141.101.64.0/18;
set_real_ip_from 162.158.0.0/15;
set_real_ip_from 172.64.0.0/13;
set_real_ip_from 173.245.48.0/20;
set_real_ip_from 188.114.96.0/20;
set_real_ip_from 190.93.240.0/20;
set_real_ip_from 197.234.240.0/22;
set_real_ip_from 198.41.128.0/17;
set_real_ip_from 2400:cb00::/32;
set_real_ip_from 2606:4700::/32;
set_real_ip_from 2803:f800::/32;
set_real_ip_from 2405:b500::/32;
set_real_ip_from 2405:8100::/32;
set_real_ip_from 2c0f:f248::/32;
set_real_ip_from 2a06:98c0::/29;

### Google Load Balancer IP
set_real_ip_from 130.211.0.0/22;
set_real_ip_from 35.191.0.0/16;

# use any of the following two
real_ip_header CF-Connecting-IP;
#real_ip_header X-Forwarded-For;
```

### Pluses & Minuses

**+**:
  * Log client real IP on backend
  * IPv6 between Cloudflare and GCP for better security (DDoS over ipv6 is very rare and difficult, find origin ipv6 address is harder than ipv4)
  * Cloudflare features
  * Good [integration](https://www.cloudflare.com/integrations/google-cloud/) between Cloudflare and GCP

**-**: 
  * Google Load Balancer will log Cloudflare IP addresses not a client real ip
  * Cloudflare Free Plan does not provide a lot of tasty features
  * Cloudflare free SSL works only with Cloudflare servers
  * Maintain two services -- could be log or cache issues



***


## Add your site to HSTS preloaded list

When you have implemented any of this solution there is another one improvement that you can do -- add your site to the list of sites that are hardcoded into Chrome as being HTTPS only: https://hstspreload.org/

## Best practices for implementing HTTPS
* https://support.google.com/webmasters/answer/6073543?hl=en
* https://www.ssllabs.com/projects/documentation/
* https://wiki.mozilla.org/Security/Server_Side_TLS
