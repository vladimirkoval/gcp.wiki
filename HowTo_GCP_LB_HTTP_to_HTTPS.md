# [HowTo] 3 ways to configure redirect http to https on load balancing network service google cloud platform

When I've started using GCP after AWS I was very surprised that there no such a simple thing like redirect all http traffic to https on load balancer. If you try to google solution you will find one of the most popular answer on stackoverflow: https://serverfault.com/questions/862725/how-can-you-redirect-http-to-https-gcp-load-balancing and issue on google issue tracker where people praying to add this feature: https://issuetracker.google.com/issues/35904733. Also you can vote for this feature here: https://googlecloudplatform.uservoice.com/forums/302616-load-balancing/suggestions/31951531-allow-http-to-redirect-to-https-automatically. I will describe this solution and two other that I made up. And you can choose which one is a better fit for you.

## Most popular redirect on backend web server

## Cloud storage with static web site redirect http traffic to https

## Cloudflare free plan with automatic https rewrites