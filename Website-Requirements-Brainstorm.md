The goal of the following page is to detail the requirements of the pending overhaul to the LameStation homepage. These are organized in order of importance from most important to least.

## Tasks

#### Create a custom Bootstrap theme for the entire LameStation site

  * My current theme has hacky customizations; it needs to be evaluated whether its a lost cause or
    can be turned into a standard theme. I've used it for so long I've forgotten what changes I've made
    to it.
  * I am pretty married to Bootstrap as a large number of tools I've created already use it.

#### Create *basic* site content

  * I need help creating a truly **appealing** home page that actually tells you more about the product
    and directs you from the first page on where to find what you need.

#### Create a NodeBB-powered forum styled with Bootstrap

  * Freaking great: https://nodebb.org/
  * Example forums: http://world.kano.me/forum, https://forum.qt.io/
  * NodeBB-hosted? AWS? Where? How difficult is maintenance and can the NodeBB-hosted version be customized?
  * Possible starting point: https://github.com/NodeBB/nodebb-theme-vanilla

#### Trigger release of documentation with every software release

  * Documentation includes:
    * Tutorials
    * Reference API, which is built from LameStation SDK source
      * Those pages look like this when finished:
        http://lamestation.net/downloads/misc/docview_demo.html
  * Document procedure/create separate git repo for creating webhooks so I can deploy to new projects
    like: http://developer.parallax.com/

#### Create a LameStation dev blog

  * Automatically publish new release changelog from GitHub to blog
  * Propagate "Omg, new release!" messages to Twitter, Facebook (https://hootsuite.com/ ?)

#### Migrate Confluence to flat file documentation

  * I may migrate the LameStation manual myself for expedience
  * That leaves the three Propeller manuals, which are ludicrously complicated
  * These require search to be practical
  * Mkdocs produces a nice HTML site with search, but needs to be styled and doesn't natively support PDF: 
  * GitBook natively supports HTML/PDF output
  * Both support Bootstrap via plugin
    * https://github.com/mkdocs/mkdocs-bootstrap
    * https://github.com/mrpotes/gitbook-plugin-bootstrapjs
  * I have a sample of Mkdocs up and running here:
    http://developer.parallax.com/docs/propelleride/html/
  * I created this ostensibly unfinished tool for conversion:
    https://github.com/lamestation/kyber

#### Create a styled PDF version of documentation

  * I pity the poor soul who has to suffer through this. I've tried over and over again to build something
    satisfactory but documentation on how to properly write a PDF stylesheet is very hard to come by.
  * I recommend starting with a CSS-based generator as a base instead of LaTeX though. Doing this with LaTeX 
    is even more painful.
  * The Mkdocs plugin uses LaTeX while the GitBook one is CSS-based, so GitBook may be the better
    starting point after all.

#### Create a game showcase

  * Ability to upload/download games to share with other people
  * What I have currently is hard-coded: http://www.lamestation.com/games/
  * Functions like this: http://obex.parallax.com/
  * Looks like this: http://madewith.unity.com/games
  * No ideas for how to implement this but my current theme 

#### Deprecate Square Store in favor of *another* option

  * Shopify seems like a good option
  * Possible starting point: https://github.com/luciddesign/bootstrapify
  * This may not be needed at all if sold through Parallax. At that point, instead of *Store*, 
    there will just be a *Buy* link to somewhere like this: https://www.parallax.com/product/32912.

## Preferences

#### Sites I like

* Tiled Map Editor - http://www.mapeditor.org/
* Kano World - http://world.kano.me/home
* Heroku - https://www.heroku.com/
* Docker - https://www.docker.com/
* AppVeyor - https://www.appveyor.com/

#### Documentation I like

##### Online

* Travis CI User Documentation - https://docs.travis-ci.com/
* MATLAB & Simulink - http://www.mathworks.com/help/matlab/index.html
* Twitter Bootstrap - http://getbootstrap.com/css/

##### In Print

* https://www.parallax.com/sites/default/files/downloads/P8X32A-Propeller-Datasheet-v1.4.0_0.pdf