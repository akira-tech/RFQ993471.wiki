# RFQ993471 - Agile BPA PoC for Pool 2

## Prototype URL

The prototype is available at [http://agilebpa.akira-tech.com](http://agilebpa.akira-tech.com)

## Inception

We started working on this project with forming the team

Category # | LCAT                     | Name
-----------|--------------------------|----------------------------
Category 2 | Technical Architect:     | A. Mikhalchuk
Category 6 | Front End Web Developer: | A. Velichko
Category 7 | Backend Web Developer:   | A. Mikhalchuk / H. Schmidt
Category 8 | DevOps Engineer:         | R. Lancia / A. Ertel
           | Project Coordinator      | B. Dorsey
           | Testing, reviews, misc   | E. Liang, R. Siebel, J. Coblentz, J. Phipps

Akira uses dynamic task force groups gathered for a specific project and each group member typically participates in multiple projects.
The project workforce than participated in a brainstorm (Webex with followup emails) to form the idea of what we're going to implement.
We wanted the idea to be relatively simple, dynamic, user-friendly and implementable with the cutting-edge technological stacks.
We decided to implement as app retrieving data from open.fda.gov to visualize the word frequency in warning labels grouped by Route and Product Type categories and sorted by frequency of occurrence.
This application would allow users at a glace understand the prevaling subjects of concerns amoung different types of drugs.

We envisioned the following use cases for this application:

* General User:
  - can access the word cloud to find prevalent issues or warnings listed in the warning section of the product labels
  - share one's findings with friends using downloadable .png or .svg file

* Researcher:
  - do exploratory research on a category or route.
  - download the term list (as a JSON file)
  - download the word cloud as an image (either .svg or .png) to include into a report for illustration purposes

* Developer: consume the data displayed in the wordcloud via REST API for inclusion in one's software product.

## Development

Most our development projects use Scrum with 2-week iterations as the development process.
However the duration of this project (before the amendments) was too short to effectively use Scrum.
For this reason we proceeded with Kanban - an ideal Agile methodology for both short PoC and long-term maintenance projects.

In our process we were continually
* collectding ideas via
  - daily meetings ([see the notes](https://github.com/akira-tech/RFQ993471/wiki/Meeting-Minutes))
  - usability tests
  - discussions with people outside the project work team
* converting the new ideas into Kanban stories in Jira ([see the project reports](https://github.com/akira-tech/RFQ993471/tree/master/doc/reports))
* discussing, prioritizing and moving stories from the backlog to the production swimlane
* reevaluating the results the next day

## Architecture

The resulting architecture is presented on the following diagram:

![Akira TEchnologies Agile BPA PoC Architecture](https://github.com/akira-tech/RFQ993471/blob/master/doc/architecture/architecture.png)

### Overall System

* All system components are hosted in the cloud
* DockerHub hosts publicly available image for the application
* Github hosts the code
* CloudCheckr aggregates continuous monitoring information
* AWS hosts the key system components:
  * ELB: balances load between two servers in different availability zones, reports downtime
  * CloudWatch, CloudTrail: continually monitor the systems
  * Control Server: runs [Jenkins CI](https://jenkins-ci.org/), [Docker](https://www.docker.com/), [Jasmine](http://jasmine.github.io/), [Ansible](http://www.ansible.com/home)
  * App servers run Docker, [Meteor](https://www.meteor.com/) including [MongoDB](https://www.mongodb.com/)

### Code

* Each developer pushes the code to Github.
* Upon every code push GitHub notifies [Jinkins Contiuous integration system](http://agilebpa-ci.akira-tech.com:8080) about the new code
* Jenkins pulls the new code, runs the [Jasmine](http://jasmine.github.io/) [unit testing](/tests).
  * If the tests are not successful Jenking notifies the commit author about the problems by email
  * If the tests are successful Jenkins
    * builds docker image
    * pushes it to [Docker Hub](https://registry.hub.docker.com/u/akiratech/rfq993471/)
    * runs [Ansible playbook](https://github.com/akira-tech/RFQ993471/blob/master/playbook.yml) to perform rolling deploy of the image from DockerHub to the two application server

### Data

* User's HTTP request goes to the ELB
* ELB balances the load between the two application servers using TCP protocol (we use websockets, so HTTP load balancing doesn't work in this case)
* Each app server checks local cache for data availability. We use cache to reduce the number of calls to http://open.fda.gov and improve the performance. In this PoC we use MongoDB for chaching, though in all other projects we stick with either Redis of Memcached.
* If the data is not in the cache a call is being made to https://api.fda.gov/drug/label.json?api_key=AKIRA_API_KEY&search=effective_time:[20130601+TO+20140731]+AND+_exists_:warnings&limit=100, data processed, returned to the client and cached
* Data is returned to the user via Meteor collections (operating on top of websockets) and presented using D3.js
* The application also exposes data via REST API: http://agilebpa.akira-tech.com/words-frequency.json](http://agilebpa.akira-tech.com/words-frequency.json

### Continuos monitoring

We use the following systems to provide continuous uptime, performance and security monitoring:
* __AWS CloudWatch__: systems parameters monitoring (CPU Load, disk space etc)
* __AWS ELB__: website(s) uptime monitoring (in combination with CloudWatch)
* __AWS SNS__:event notifications
* __AWS CloudTrail__: security and system changes monitoring
* __CloudCheckr__: monitoring information aggregator
[These screenshots provide a good idea of what kind of monitoring information we're getting from this powerful combination](/doc/continuous_monitoring).

## Application

The resulting prototype has the following characteristics:
* Uses vutting-edge technologies and approaches including, but not limited to 
  * HTML5
  * CSS3/Less
  * Responsive design with Bootstrap
  * jQuery
  * Websockets - main browser-server communication protocol
  * D3.js - for the wordcloud visualization
  * REST API for consuming and exposing data
  * Meteor - the main app platform
  * MongoDB - for data caching (though we typically use Memcached or Redis for this type of caching)
  * Cordova/Phonegap - for the mobile apps
* Runs in a web browser as well as an iOS or Android application
* Fully-responsive
* Fully 508-compliant (note there are no errors and contrast errors, we also included the text version of the word cloud for JAWS and similar systems)

You can learn more about our approach in [Github Wiki](https://github.com/akira-tech/RFQ993471/wiki), including the [instructions to install and run](https://github.com/akira-tech/RFQ993471/wiki/Installing-and-Running-the-Application) the application locally using various methods.
