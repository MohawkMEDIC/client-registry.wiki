<div class="wikidoc">
<p>Setup of the Client Registry RI on a single server </p>
<p>This tutorial differs from the 20 minute Client Regsitry tutorial in that it provides enhanced security setup of the PostgreSQL database server.
</p>
<p>Note: If you already have PostgreSQL installed on your machine you may use the standalone version.
</p>
<h5>Install the Client Registry </h5>
<p>Time to Complete: ~10 minutes </p>
<p>The CR reference implementation is distributed as two different installers. In this tutorial we will be using the package which has PostgreSQL 9.2.4 bundled. This will save us an extra step of building a PostgreSQL server.
</p>
<p>After downloading the bundle run the setup application. The first step of installation is setup of the PostgreSQL server. To perform this step, check the box labeled Install PostgreSQL 9.2.4 and enter an administrative user account and password (for the
 postgresql instance). </p>
<p><img alt="screenshot" src="http://te.marc-hi.ca/projects/cr/20min-1.png"> </p>
<p>After setup has completed, uncheck the &quot;Configure the Client Registry&quot; option.
</p>
<h5>Setup the PostgreSQL User Accounts</h5>
<p>Time to Complete: ~5 minutes </p>
<p>After setup has completed, launch PgAdmin III on your machine. Connect to the local instance of PostgreSQL 9.2 and enter command prompt mode (pressing the SQL script button&quot;. This deployment will segregate data based on component in the client registry.
 Create four database accounts for each feature: client data, codes, messages, and queries.</p>
<pre> CREATE USER cr WITH PASSWORD 'changeit';<br>
           CREATE USER mdb WITH PASSWORD 'changeit';<br>
           CREATE USER qry WITH PASSWORD 'changeit';<br>
           CREATE USER codes WITH PASSWORD 'changeit';</pre>
<h5>Setup the Client Registry Service</h5>
<p>Time to Complete: ~25 minutes </p>
<p>After setting up the client registry database users you can use the configuration tool. Launch it by selecting Start -&gt; All Programs -&gt; Mohawk College -&gt; Client Registry -&gt; Client Registry Configuration. On the initial configuration page, select
 &quot;Advanced Configuration&quot; and enter the server credentials for your super user (no worries, nothing will be deployed).
</p>
<p><img alt="Startup screen" src="http://te.marc-hi.ca/projects/cr/single-1.png">
</p>
<p>Pressing Continue will launch an empty configuration tool. </p>
<p><img alt="Empty configuration" src="http://te.marc-hi.ca/projects/cr/single-2.png">
</p>
<p>We recommend setting up the OID registry first as all other components rely on this component. To do this, click on OID Registrar and configure the provided OIDs to match your configuration. This process is covered on the Setting up Your OIDs library page.
</p>
<p>Next, configure the Client Registry Persistence component. Enable the configuration option and enter the credentials for the &quot;cr&quot; account we created
</p>
<p><img alt="Persistence service" src="http://te.marc-hi.ca/projects/cr/single-3.png">
</p>
<p>Next, create an database called &quot;cr&quot; using the tool with owner of &quot;cr&quot;. In order to do this, you will need to enter the credentials of the superuser account created during setup
</p>
<p><img alt="Create a database" src="http://te.marc-hi.ca/projects/cr/single-4.png">
</p>
<p>Clicking <i>Ok</i> will create the database. It can then be selected from the database dropdown. Follow this configuration by setting up any additional options (such as auto-merging, matching algorithms, etc...)
</p>
<p><img alt="Additional configuration options" src="http://te.marc-hi.ca/projects/cr/single-5.png">
</p>
<p>These options are described in more detail on the Client Registry Persistence library topics.
</p>
<p>Continue this process for each option in the configuration tool using the following database configurations:</p>
<table cellspacing="0" cellpadding="2" width="483" border="0">
<tbody>
<tr>
<td valign="top" width="133"><strong>Database</strong></td>
<td valign="top" width="120"><strong>Owner</strong></td>
<td valign="top" width="228"><strong>Panel</strong></td>
</tr>
<tr>
<td valign="top" width="144">mdb</td>
<td valign="top" width="127">mdb</td>
<td valign="top" width="228">Message Persistence</td>
</tr>
<tr>
<td valign="top" width="147">codes</td>
<td valign="top" width="129">codes</td>
<td valign="top" width="228">Code Validation</td>
</tr>
<tr>
<td valign="top" width="147">query</td>
<td valign="top" width="129">qry</td>
<td valign="top" width="228">Query Persistence</td>
</tr>
<tr>
<td valign="top" width="147">cr</td>
<td valign="top" width="129">cr</td>
<td valign="top" width="228">Client Registry / Persistence</td>
</tr>
</tbody>
</table>
<p>Setup the Client Registry service host, on this setup the default &quot;Local System&quot; will do. More information about the configuration options on this page is available in the &quot;Service&quot; library topic.
</p>
<p><img src="http://te.marc-hi.ca/projects/cr/single-6.png"> </p>
<p>Next, setup code validation. The Client Registry RI uses the code validation tables to verify and translate codified concepts drawn from non-HL7 defined value sets
</p>
<p><img src="http://te.marc-hi.ca/projects/cr/single-7.png"> </p>
<p>Message persistence is used to track the messages that have been received by the client registry during its operation. Message persistence enables the execute-once functionality of the client registry. If you do not have a need for execute once or message
 persistence you may disable this option </p>
<p><img src="http://te.marc-hi.ca/projects/cr/single-8.png"> </p>
<p>The Administration Interface provides a SOAP based administration tool that can be used to view merge records, retrieve patient data, and resolve conflicts
</p>
<p><img src="http://te.marc-hi.ca/projects/cr/single-9.png"> </p>
<p>Configuring the integration interface will involve setting up either HL7v3 endpoints or HL7v2.x endpoints. This tutorial will focus on the Everest messaging handler (which supports HL7v3 interfaces). Simply enable the interfaces you wish to receive messages
 from and the endpoint properties. Note: changing the scheme from &quot;https://&quot; to &quot;http://&quot; will not require certificate selection. More information about the Everest Framework message handler can be found in the Everest Message Handler topic
</p>
<p><img src="http://te.marc-hi.ca/projects/cr/single-10.png"> </p>
<p>Configuration of query persistence allows the Client Registry to keep track of recordsets and deliver partial result sets to clients. Whenever a query is executed, the client registry executes the query and stores all results (identifiers and version) to
 provide a snapshot resultset. This snapshot can then be delivered in windows (via QUQI_IN000003UV02, QUQI_IN000003CA, or QBP with DSC pointer) to clients. This feature is optional, and may be disabled if you do not require query continuation.
</p>
<p><img src="http://te.marc-hi.ca/projects/cr/single-11.png"> </p>
<p>Next, setup the core service attributes. This includes identifying the custodianship (the logical organization which maintains records stored within the client registry), the jurisdiction (the group under which records have authority) and device identifiers
 for the service. Note; you may wish to configure your system's OID registrar prior to performing this step as it will save you some typing.
</p>
<p><img src="http://te.marc-hi.ca/projects/cr/single-12.png"> </p>
<p>Finally, setup auditing on your service. Auditing will allow the client registry to audit disclosures, imports, merges, errors and other events to an RFC-3881 (or ATNA) audit repository. Simply select the desired transport, the IP address and port for communications
 with the audit repository </p>
<p><img src="http://te.marc-hi.ca/projects/cr/single-13.png"> </p>
<p>You may also choose to configure Service Logging and Tracing as it will provide additional details as to the health of your client registry deployment. Simply inform the configuration tool where logs should be located
</p>
<p><img src="http://te.marc-hi.ca/projects/cr/single-14.png"> </p>
<p>After your client registry configuration is complete, click the &quot;Configuration Options&quot; button, and select the options you would like deployed:
</p>
<p><img src="http://te.marc-hi.ca/projects/cr/single-15.png"> </p>
<p>After clicking OK, the tool will deploy the schemas and make the necessary changes to your configuration file.
</p>
<p><img src="http://te.marc-hi.ca/projects/cr/single-16.png"> </p>
<p>You may now start the client registry service on your machine </p>
</div><div class="ClearBoth"></div>