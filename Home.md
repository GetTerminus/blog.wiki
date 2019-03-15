# Introduction
Welcome to the [Terminus blog](https://forge.terminus.com/)! There is a lot of good information out there with [Hugo](https://gohugo.io/) and [gh-pages](https://pages.github.com/). The purpose of this wiki is to show you how the mechanisms were built at Terminus and to get a basic understandings of how this blog was constructed. 

## Getting Started
Please familiarize yourself with the [Quick Start](https://gohugo.io/getting-started/quick-start/) and [Host on Github](https://gohugo.io/hosting-and-deployment/hosting-on-github/). We chosen a clean and plain vanilla theme [kiss](https://github.com/ribice/kiss) which we will build our branding on top of it. For this **blog**, we went with the [gh-pages](https://gohugo.io/hosting-and-deployment/hosting-on-github/#preparations-for-gh-pages-branch) option. 

## Building the Mechanism
Building this is pretty straight forward (_after many fumbles..._). 
1. Make sure to always create a branch from master.
2. Do **NOT** delete the **gh-pages** branch. The **gh-pages** branch is needed to **publish** the site. 
3. Add the (_your_) repo to your CI platform. In our case, we are using [Drone](https://drone.io/).
4. In [Terraform](https://www.terraform.io/) create a file and add a [CNAME](https://www.terraform.io/docs/providers/aws/r/route53_record.html) record. FYI, a [CNAME file](https://gohugo.io/hosting-and-deployment/hosting-on-github/#use-a-custom-domain) is needed at the root in the **gh-pages** branch. Note that the **publish_to_ghpages.sh** CNAME will need to be changed for your respected blog.

## Conclusion
To sum up, I hope this short wiki is helpful on how we built our blog at [Terminus](https://terminus.com/). This blog is built to showcase all the cool things we are doing at Terminus. Or, just to vent. Nonetheless, it is a place where we share our ideas and help the community. 