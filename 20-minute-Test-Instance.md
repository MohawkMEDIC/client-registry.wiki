<div class="wikidoc">
<p>Setting up a development instance of the Client Registry in 20 minutes </p>
<p>This tutorial will guide you through the installation of the client registry on a test server.
</p>
<p>Warning: This tutorial should not be used if you are deploying the Client Registry to a publicly accessible location as it uses the PostgreSQL superuser account.
</p>
<h5>Install the Client Registry w/Postgres Bundled Version</h5>
<p>Time to Complete: ~10 minutes </p>
<p>The CR reference implementation is distributed as two different installers. In this tutorial we will be using the package which has PostgreSQL 9.2.4 bundled. This will save us an extra step of building a PostgreSQL server.
</p>
<p>After downloading the bundle run the setup application. The first step of installation is setup of the PostgreSQL server. To perform this step, check the box labeled Install PostgreSQL 9.2.4 and enter an administrative user account and password (for the
 postgresql instance). </p>
<p><img alt="screenshot" src="http://te.marc-hi.ca/projects/cr/20min-1.png"> </p>
<p>After this step, there are some pretty standard configuration options presented, depending on your requirements you can customize the installation, however this tutorial will assume default options are used.
</p>
<p>After installation has completed, you will be asked to configure the Client Registry, pressing finish will launch the Client Registry Configuration Tool.
</p>
<p><img alt="screenshot" src="http://te.marc-hi.ca/projects/cr/20min-2.png"> </p>
<h5>Configure The Instance</h5>
<p>Time to Complete: ~5minutes </p>
<p>The configuration tool provided with the Client Registry software allows system administrators to quickly configure the application and deploy the necessary databases without hand-editing the configuration files. When first launched, the configuration tool
 will ask you for database credentials and a configuration option. </p>
<p>The &quot;Easy Configuration&quot; option will be used for this tutorial as it quickly sets up the necessary interfaces. Enter your database credentials in the fields, and press the New... button beside the Database Name option.
</p>
<p><img alt="screenshot" src="http://te.marc-hi.ca/projects/cr/20min-3.png"> </p>
<p>In the Create Database window, enter a superuser account (in our case &quot;postgres&quot; that was created during the install) and the password. Enter a database name for the client registry databases as well as an owner (in our case &quot;postgres&quot; will also be the owner).
</p>
<p><img alt="screenshot" src="http://te.marc-hi.ca/projects/cr/20min-4.png"> </p>
<p>After the database is created, you can select it from the <em>Database Name</em> drop down and press
<em>Continue. </em>The configuration tool will deploy the necessary features to your machine. If your machine reports &quot;Not Responding&quot; don't panic, sometimes ADO.NET database access on the configuration tool can lock up the UI thread.
</p>
<p><img src="http://te.marc-hi.ca/projects/cr/20min-5.png"> </p>
<p>After configuration is complete, you will be presented with the configuration tool an a list of all configured features.
</p>
<p><img src="http://te.marc-hi.ca/projects/cr/20min-6.png"> </p>
<p>After clicking Start the service will start on your computer. You should now be able to navigate to the administrative SOAP interface at
<a href="http://127.0.0.1:9999/admin">http://127.0.0.1:9999/admin</a> . </p>
<h5>Final Configuration</h5>
<p>Time to Complete: ~5 minutes </p>
<p>The core configuration for the client registry is now complete. To enable additional interfaces configure them using the tool. In this tutorial we'll enable the PIXv3 interface (the minimum interfaces for testing a PIX consumer).
</p>
<p>To enable PIXv3, select the Everest option under Messaging (The client registry uses Everest for all HL7v3 messaging). Enable the configuration panel (click on the Enable Configuration for Everest) and check the option &quot;Enable configuration for IHE PIX Version
 3&quot;. Change the URL scheme from https:// to http:// (as https requires certificates). Also enable debugging on the endpoint.
</p>
<p><img src="http://te.marc-hi.ca/projects/cr/20min-7.png"> </p>
<p>Click Configure Options and check the &quot;MARC-HI Everest Framework Listeners&quot; option. Clicking Ok will apply the configuration and restart the service.
</p>
<p><img src="http://te.marc-hi.ca/projects/cr/20min-8.png"> </p>
<p>You should now be able to navigate to <a href="http://127.0.0.1:8080/PIXManager">
http://127.0.0.1:8080/PIXManager</a> and load the default WCF assistance page. </p>
</div><div class="ClearBoth"></div>