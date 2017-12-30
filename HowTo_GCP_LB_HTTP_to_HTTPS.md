# [HowTo] 3 ways to configure redirect http to https on load balancing network service google cloud platform

When I've started using GCP after AWS I was very surprised that there no such a simple thing like redirect all http traffic to https on load balancer. If you try to google solution you will find one of the most popular answer on stackoverflow: https://serverfault.com/questions/862725/how-can-you-redirect-http-to-https-gcp-load-balancing and issue on google issue tracker where people praying to add this feature: https://issuetracker.google.com/issues/35904733. Also you can vote for this feature here: https://googlecloudplatform.uservoice.com/forums/302616-load-balancing/suggestions/31951531-allow-http-to-redirect-to-https-automatically. I will describe this solution and two other that I made up. And you can choose which one is a better fit for you.

## Most popular redirect on backend web server
### Frontend
### Backend
The easiest way is add redirect on backend server. Most popular solution for nginx. GCP LB add header to every request so just add small check in site configuration
`/etc/nginx/conf.d/default.conf`:
```
if ($http_x_forwarded_proto = "http") { 
  return 301 https://$host$request_uri; 
}
```

Also recommend add [HSTS](https://en.wikipedia.org/wiki/HTTP_Strict_Transport_Security) header:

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

**+**: it is easy, you do not need to do a lot of configurations

**-**: on every client request nginx will check this condition and most of them will be already over https

## Cloud storage with static web site redirect http traffic to https

## Cloudflare free plan with automatic https rewrites