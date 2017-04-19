<div class="wikidoc">
<h1>Installing the MEDIC CR on OpenSUSE 13.2</h1>
<p>There have been several requests to illustrate the installation of the MEDIC client registry on Linux, this tutorial will illustrate this process and guide you through the setup procedure.</p>
<h2>Warning</h2>
<p>Let's start off with a warning: The MEDIC CR is not officially supported on LINUX, most of the components will work and the software is quite stable under mono, however this environment does not undergo thorough testing</p>
<p>There are a few features which will not work under mono, namely:</p>
<ol>
<li>Any WCF interfaces including FHIR, HL7v3 or the Administrative interface. This is because there is a bug in the way that Mono loads WCF configuration data
</li><li>FHIR does not work as the HL7.FHIR.API.DLL file can't be loaded by Mono (we're checking into this)
</li><li>Notifications in HL7v3, that is noftifications originating from the CR bound to an HL7v3 endpoint
</li><li>The administrative interface </li></ol>
<h2>Acquire the Linux Distribution</h2>
<p>You can download the mediccr-1.1.2-msil.tar.bz2 package from CodePlex, download the tarball to a directory and extract it. This tutorial will place it in /opt/mediccr-1.1.2-msil</p>
<pre>$ su
# cd /opt
# tar xvf ~user/Downloads/mediccr-1.1.2-msil.tar.bz2
</pre>
<h2>Install pre-requisites</h2>
<p>The MEDIC CR requires PostgreSQL 9.0 or higher and Mono 3.8 or better. To install these:</p>
<pre># zypper install postgresql-server postgresql postgresql-contrib mono-complete
# insserv postgresql
</pre>
<h2>Configure PostgreSQL</h2>
<p>First, we want to configure access to the PostgreSQL server, this can be done by editing the pg_hba.conf file as follows:</p>
<pre># su - postgres
$ vi data/pg_hba.conf</pre>
<p>Ensure the following entries exist:</p>
<pre>host	all	all	127.0.0.1/32	md5
host	all	all	::1/128		md5
</pre>
<p>Next, we&rsquo;ll create the database:</p>
<pre>$ psql</pre>
<p>#=&gt; CREATE USER cr WITH PASSWORD &lsquo;changeit&rsquo;; <br>
#=&gt; CREATE DATABASE cr OWNER cr; <br>
#=&gt; \connect cr <br>
#=&gt; CREATE EXTENSION fuzzystrmatch; <br>
#=&gt; \q <br>
$ exit <br>
# rcpostgresql start</p>
<h2>Configure the CR</h2>
<pre>&nbsp;</pre>
<p>First, you&rsquo;ll have to ensure that the user running X-Windows has access to the installation directory, or you&rsquo;ll have to be running X-Windows as root. To configure the application, the easiest way is to run the GUI configuration tool :</p>
<pre>$ mono Configurator.exe</pre>
<p>This will launch the service configuration tool, on my test machine this window looks like this:</p>
<p><a href="http://download-codeplex.sec.s-msft.com/Download?ProjectName=mediccr&DownloadId=1483535"><img title="image" src="http://download-codeplex.sec.s-msft.com/Download?ProjectName=mediccr&DownloadId=1483536" alt="image" width="1057" height="795" border="0" style="padding-top:0px; padding-left:0px; display:inline; padding-right:0px; border-width:0px"></a></p>
<p>I&rsquo;m going to use the &ldquo;easy configuration&rdquo; which will perform a default setup of the client registry. You can perform a more advanced configuration (follow the advanced configuration tutorial) however to simply test the CR the easy way works:</p>
<p><a href="http://download-codeplex.sec.s-msft.com/Download?ProjectName=mediccr&DownloadId=1483537"><img title="image" src="http://download-codeplex.sec.s-msft.com/Download?ProjectName=mediccr&DownloadId=1483538" alt="image" width="660" height="562" border="0" style="padding-top:0px; padding-left:0px; display:inline; padding-right:0px; border-width:0px"></a></p>
<p>Pressing configure will configure the client registry components:</p>
<p><a href="http://download-codeplex.sec.s-msft.com/Download?ProjectName=mediccr&DownloadId=1483539"><img title="image" src="http://download-codeplex.sec.s-msft.com/Download?ProjectName=mediccr&DownloadId=1483540" alt="image" width="659" height="560" border="0" style="padding-top:0px; padding-left:0px; display:inline; padding-right:0px; border-width:0px"></a></p>
<p>You may also be prompted to install updates into the schemas created by the configuration tool:</p>
<p><a href="http://download-codeplex.sec.s-msft.com/Download?ProjectName=mediccr&DownloadId=1483541"><img title="image" src="http://download-codeplex.sec.s-msft.com/Download?ProjectName=mediccr&DownloadId=1483542" alt="image" width="605" height="249" border="0" style="padding-top:0px; padding-left:0px; display:inline; padding-right:0px; border-width:0px"></a></p>
<p>Finally, if all succeeds, the configuration tool will be displayed. There are a few more things to configure:</p>
<ol>
<li>You must &ldquo;un-configure&rdquo; the Administrative Interface </li><li>You cannot configure Everest (there is an issue with the Mono WCF configuration loading in Linux)
</li></ol>
<p>I recommend configuring HL7v2 to receive PIX/PDQ messages. You&rsquo;ll need to install a TLS certificate into the mono security store if you want to secure the transport, this tutorial will use an unsecured port.</p>
<p><a href="http://download-codeplex.sec.s-msft.com/Download?ProjectName=mediccr&DownloadId=1483543"><img title="image" src="http://download-codeplex.sec.s-msft.com/Download?ProjectName=mediccr&DownloadId=1483544" alt="image" width="714" height="563" border="0" style="padding-top:0px; padding-left:0px; display:inline; padding-right:0px; border-width:0px"></a></p>
<p>Finally, to test, run the client registry in console mode, I recommend following the log generated with tail to see output, otherwise you&rsquo;ll be prompted with:</p>
<pre>sudo mono ClientRegistry.exe --console
MARC-HI Service Host Console v1.1.2.0
Copyright (C) 2010-2015, Mohawk College of Applied Arts and Technology
Press any key to stop...
</pre>
<p>You can, of course, create an init script to keep this process running on boot.</p>
</div><div class="ClearBoth"></div>