Architecture:
  - building our BE based on this approach (https://github.com/JarJarMP/nodejs-clean-architecture-app)
  - buildin our FE based on Angular's recommendation with NRGX (https://ngrx.io/guide/store/why, https://levelup.gitconnected.com/angular-ngrx-a-clean-and-clear-introduction-4ed61c89c1fc#:~:text=Single%20source%20of%20truth,tree%20within%20a%20single%20store,
https://blog.angular-university.io/angular-ngrx-store-and-effects-crash-course/)
  - use semaphore logic on the BE server for managing concurrency situations with multiuser and multidevice (https://www.npmjs.com/package/async-mutex)

Methodology:
  - ~~using Docker, ubuntu linux as base~~
  - ~~images: FE, BE, DB~~
  - Angular as base framework
  - testing: Angular's default Karma and Jasmine + Protractor

Envs:
  - dev(also the local),
  - test(hosted somewhere @Amazon),
  - prod(hosted by everyone itself)

Branches:
  - dev(local development, mocking),
  - test(BE+FE together work),
  - master(prod),
  - feature branches,
  - long feature branches (can have sub feature branches),
  - hotfix branches,

Flow:
  - dev -> test -> master
  - hotfix can be started from master or test, those branches has to be merged back to lower levels.
  - feature branch has to go into dev as squash-and-merge

Coding style/guidelines
  - https://angular.io/guide/styleguide
  - https://google.github.io/styleguide/jsguide.html
  - https://semver.org/