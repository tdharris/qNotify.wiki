qNotify is designed to work in parallel with a configured & running instance of qmon. qNotify is a web-application that is built on nodejs. [NodeJS](http://nodejs.org/) is a platform built on Chrome's JavaScript runtime for easily building fast, scalable network applications. I used nodejs and a module called express instead of dealing with apache and tomcat. Suffice it to say, nodejs is taking over enterprise web-development and for good reason.

### qNotify dependencies
I have qNotify installed on a SLES 11 SP3 server with the following dependencies:
* A running instance of qmon, configured for the team.
* Git-core package (I believe this can be installed with zypper)
* NodeJS
* npm (package manager for nodejs)<br>
_Note: If there are some library/package problems, consider installing the SLES Development Tools/Kit._
<br>

**Install Dependencies**:<br>

1. Install & configure **qmon**<br>
qNotify depends on a running instance of qmon. It essentially passes in terminal commands to update the notification list of qmon and relies on qmon to do the actual notifying: http://proetus.provo.novell.com/qmon/

1. Install **git-core**
<pre>zypper install git-core
OR
zypper addrepo http://download.opensuse.org/repositories/devel:/tools:/scm/SLE_11_SP2/devel:tools:scm.repo
zypper install git-core</pre>

1. Install **NodeJS**<br>
I believe node.js can be installed on SUSE with the following (otherwise, here are the binaries: http://nodejs.org/download/):
<pre>sudo zypper ar http://download.opensuse.org/repositories/devel:/languages:/nodejs/openSUSE_13.1/ Node.js
sudo zypper in nodejs nodejs-devel</pre>

1. Install **npm**<br>
To install npm (a package manager for node.js):
<pre>curl -L https://npmjs.org/install.sh | sh</pre>

### Install qNotify:
1. Clone the qNotify repository using the git clone command:
<pre>cd /srv/www/
git clone https://github.com/tdharris/qNotify.git</pre>
1. While in the qNotify directory, install nodejs dependencies with npm:
<pre>cd qNotify
npm install</pre>
1. Install the rcnotify script:
<pre>cd rc
./make-rc-sles.sh</pre>

### Configure qNotify:
* In the qNotify directory, there is a config.json file:
<pre>{
        "listenHttp": true,
        "httpPort": 80,
        "httpsPort": 443,
        "privateKey": "./ssl/privatekey.pem",
        "certificate": "./ssl/certificate.pem",
        "logDirectory": "./logs"
}</pre>
_Note: Set listenHttp to false if wallboard is being run on the server (Apache listening on http:80). Otherwise, stick with the defaults._

### Run qNotify
* From a terminal window: 
<pre>rcnotify {start|stop|status|log|users}</pre>
* OR From the qNotify directory:
<pre>npm start</pre>