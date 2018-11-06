qNotify is a single-page sign-in webapp permitting Novell engineers to receive qmon texts and email notifications for their appropriate queues. It has been designed to work in parallel with a configured & running instance of qmon. 

qNotify is a web-application that is built on [Node.js](http://nodejs.org/), which is a platform built on Chrome's JavaScript runtime for building fast, scalable network applications. I used nodejs and a module called [Express.js](http://expressjs.com/) instead of dealing with apache, tomcat, etc. Suffice it to say, nodejs is taking over enterprise web-development for good reasons.

### qNotify dependencies
I have qNotify installed on a SLES 11 SP3 server with the following dependencies:
* qmon - configured for a team.
* Git-core
* NodeJS
* npm (package manager for nodejs)<br>
_Note: Although I don't anticipate any dependency issues, if there are any problems, consider installing the SLES Development Tools/Kit._
<br>

**Install Dependencies**:<br>

1. Install & configure **qmon**<br> 
qNotify depends on a running instance of qmon. It essentially passes in terminal commands to update the notification list of qmon and relies on qmon to do the actual notifying: <pre>http://proetus.provo.novell.com/qmon/</pre>
Edit /etc/qmon.conf:
<pre>EmailAddress="null"
EmailAlert=1
ReplyAddress="notify@mymobile.lab.novel.com"
BomgarEmailAlert=1
EmailContent="SGR,severity,respond,brief"</pre>

2. Install **git-core**
<pre>zypper in git-core</pre>
or if the repository is missing:
<pre>zypper ar http://download.opensuse.org/repositories/devel:/tools:/scm/SLE_11_SP3/devel:tools:scm.repo
zypper in git-core</pre>

3. Install **NodeJS**<br>
<pre>zypper in nodejs-devel</pre>
or if the repository is missing:
<pre>zypper ar http://download.opensuse.org/repositories/devel:/languages:/nodejs/SLE_11_SP3/devel:languages:nodejs.repo
zypper in nodejs nodejs-devel</pre>
_Note: If needed, here are the binaries: http://nodejs.org/download/_

4. Install **npm**<br>
<pre>curl -L https://npmjs.org/install.sh | sh</pre>

### Install qNotify:
1. Clone the qNotify repository using the git clone command:
<pre>cd /srv/www/
git clone https://github.com/tdharris/qNotify.git</pre>
2. While in the qNotify directory, install its' dependencies with npm:
<pre>cd qNotify
npm install --unsafe-perm</pre>
_Note: --unsafe-perm allows npm to run the ./rc/make-rc-sles.sh script to install for rc commands._<br><br>
3. Configure automatic startup:
<pre>chkconfig qnotify on</pre>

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
<pre>rcqnotify {start|stop|restart|status}</pre>
* OR From the qNotify directory:
<pre>npm {start|stop|restart|status}</pre>