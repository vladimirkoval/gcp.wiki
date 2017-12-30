# [HowTo] 3 ways to configure redirect http to https on load balancing network service google cloud platform

When I've started using GCP after AWS I was very surprised that there no such a simple thing like redirect all http traffic to https on load balancer. If you try to google solution you will find one of the most popular answer on stackoverflow: https://serverfault.com/questions/862725/how-can-you-redirect-http-to-https-gcp-load-balancing and issue on google issue tracker where people praying to add this feature: https://issuetracker.google.com/issues/35904733. Also you can vote for this feature here: https://googlecloudplatform.uservoice.com/forums/302616-load-balancing/suggestions/31951531-allow-http-to-redirect-to-https-automatically. I will describe this solution and two other that I made up. And you can choose which one is a better fit for you.

***

## Most popular redirect on backend web server
### Frontend
To use Load Balancer with one IP address for http and https you should reserve external IP address. And use it in LB creation process. This helpful when you want to use one DNS record for http and https traffic -- it looks obvious, but not in GCP.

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

Browser will remember use https for all request on you domain. 

And add custom log format to track request http/https:
```
log_format gcp-lb-ext '$remote_addr - $remote_user [$time_local] '
                    '"$request" $status $body_bytes_sent '
                    '"$http_referer" "$http_user_agent" '
                        '"$http_x_forwarded_proto"';
access_log /var/log/nginx/access.log gcp-lb-ext;
```
### Pluses & Minuses
**+**: it is easy, you do not need to do a lot of configurations

**-**: on every client request nginx will check this condition and most of them will be already over https

***

## Cloud storage with static web site redirect http traffic to https

### Frontend 
As in previous configuration you should reserve static IP. In previous configuration you have create one LB for both http and https. In this solution you should create one LB for http traffic(routed to storage backend) and another for https(routed to compute instances group). 

### Backend
For http traffic create bucket in Google Cloud Storage. Create and upload `index.html`:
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

Than we define behavior for requests. 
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

The greatest thing that `index.html` is perfectly caches on CDN servers (enable CDN in Load Balancer configuration). Just add headers for cache:
```
gsutil -m setmeta -h "Cache-Control:public, max-age=3600"  gs://example.com/index.html
```

For https traffic you should mostly the same things as in previous scenario. **But without redirect on backend**. Add HSTS header, add custom log format.

### Pluses & Minuses
**+**: http to https redirect will be incredible fast as it closer to the users than backends server

**-**: the redirect is static. in this redirect you will miss any URI in the link

***

## Cloudflare free plan with automatic https rewrites
Configuration is absolutely similar as in the first solution. But rewrite http to https traffic and HSTS enables on cloudflare side. And you need only configure load balancer accepts http or https traffic from cloudflare. And there is the issue: clients real ip. Google Cloud Load Balancer do not provide any headers to backend with client real ip like `x-forwarded-for` 

### Pluses & Minuses

I haven't yet test this solution =) But I'll try it soon.

https://www.cloudflare.com/integrations/google-cloud/


***


## Add your site to HSTS preloaded list

When you have implemented any of this solution there is another one improvement that you can do -- add your site to the list of sites that are hardcoded into Chrome as being HTTPS only: https://hstspreload.org/

## Best practices for implementing HTTPS
* https://support.google.com/webmasters/answer/6073543?hl=en
* https://www.ssllabs.com/projects/documentation/
* https://wiki.mozilla.org/Security/Server_Side_TLS
