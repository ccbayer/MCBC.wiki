Welcome to the MCBC wiki!

# Branch Strategy

| Branch | Environment | Notes |
| ------ | ----------- | ----- |
| develop | http://dev.marinbike.org | cut from this branch. This branch should be used for ongoing maintenance and new features, and appears locally or on dev environments. Currently, no dev environment exists. |
| staging | http://clients.ico-ya.com/mcbc | Only merge to this branch when reviewing on staging / client-review environment. WP Pusher installed on staging will detect the change and automatically deploy the theme to staging |
| master | http://www.marinbike.org | reflects existing production.