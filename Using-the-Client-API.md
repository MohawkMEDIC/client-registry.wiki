<div class="wikidoc">
<h1>&nbsp;</h1>
<h1>Using the Client API</h1>
<p>With the release of 1.2 of the MEDIC CR, a series of client APIs are published with the CR (see client tools download). This small package contains a series of helper methods combined from a series of other MEDIC projects which our development team has found
 useful. These client tools allow a developer to connect to the MEDIC CR easily with the following technologies:</p>
<ul>
<li>C# .NET and/or Visual Basic .NET (3.5 or higher) </li><li>Visual Basic for Applications (VBA) platforms such as:
<ul>
<li>Microsoft Access </li><li>Microsoft Excel </li><li>Microsoft Visual Basic 6 </li><li>Microsoft JScript </li></ul>
</li></ul>
<h2>&nbsp;</h2>
<h2>Connecting to the MEDIC CR from VBA</h2>
<p>To connect to the MEDIC CR with VBA you will need Microsoft Office 2010 or newer and the Microsoft .NET Framework 3.5 or higher installed. For this tutorial, we&rsquo;re going to connect the &ldquo;Northwind traders&rdquo; (standard Access sample database)
 to an instance of the MEDIC CR, we&rsquo;ll modify the employee window to register and search for patients on the MPI.</p>
<p>First, we&rsquo;ll open the employees window and add a field for Gender, DOB, Health Insurance # and MPI Identifier.</p>
<p><a href="http://download-codeplex.sec.s-msft.com/Download?ProjectName=mediccr&DownloadId=1644229"><img title="image" src="http://download-codeplex.sec.s-msft.com/Download?ProjectName=mediccr&DownloadId=1644230" alt="image" width="741" height="400" border="0" style="padding-top:0px; padding-left:0px; display:inline; padding-right:0px; border-width:0px"></a></p>
<p>&nbsp;</p>
<p>Next, we&rsquo;ll add those fields to the employee details window and will add a button to send the user to the EMPI</p>
<p>&nbsp;</p>
<p><a href="http://download-codeplex.sec.s-msft.com/Download?ProjectName=mediccr&DownloadId=1644231"><img title="image" src="http://download-codeplex.sec.s-msft.com/Download?ProjectName=mediccr&DownloadId=1644232" alt="image" width="914" height="523" border="0" style="padding-top:0px; padding-left:0px; display:inline; padding-right:0px; border-width:0px"></a></p>
<p>&nbsp;</p>
<p>Next, we will wire up the click event on the register in MPI button. Our procedure is empty, but before we can access the MPI client API a reference to the MEDICEmpiClient control needs to be added. To do that click Tools &gt; References and select MEDICEmpiClient</p>
<p><a href="http://download-codeplex.sec.s-msft.com/Download?ProjectName=mediccr&DownloadId=1644233"><img title="image" src="http://download-codeplex.sec.s-msft.com/Download?ProjectName=mediccr&DownloadId=1644234" alt="image" width="716" height="571" border="0" style="padding-top:0px; padding-left:0px; display:inline; padding-right:0px; border-width:0px"></a></p>
<p>&nbsp;</p>
<p>All helpers are in the MEDICEmpiClient namespace. The first thing that every application needs is a connection to the MPI, this is done with an EMPIClient object:</p>
<p>&nbsp;</p>
<pre>' First we need to create a client that will connect to the MPI<br>Dim mpiClient As New MEDICEmpiClient.EmpiClient</pre>
<p>&nbsp;</p>
<p>Next, since we&rsquo;re registering a patient in the EMPI, we need to create a patient object and populate some of its properties. The EMPIClient will assist you in this with auto-complete</p>
<p><a href="http://download-codeplex.sec.s-msft.com/Download?ProjectName=mediccr&DownloadId=1644235"><img title="image" src="http://download-codeplex.sec.s-msft.com/Download?ProjectName=mediccr&DownloadId=1644236" alt="image" width="598" height="363" border="0" style="padding-top:0px; padding-left:0px; display:inline; padding-right:0px; border-width:0px"></a></p>
<p>&nbsp;</p>
<p>The collections : &ldquo;Addresses, Identifiers, and Names&rdquo; provide shortcut methods for adding/removing items easily. The next task is to map what is in our local database to what is in the MPI patient object:</p>
<pre>' Next we need to register the person as a patient so we need a patient object<br>&nbsp;&nbsp;&nbsp; Dim mpiPatient As New MEDICEmpiClient.Patient<br>&nbsp;&nbsp;&nbsp; <br>&nbsp;&nbsp;&nbsp; ' Set the properties of the patient<br>&nbsp;&nbsp;&nbsp; mpiPatient.Names.AddBasic Last_Name.Value, First_Name.Value<br>&nbsp;&nbsp;&nbsp; mpiPatient.Addresses.AddBasic Country_Region.Value, State_Province.Value, &quot;&quot;, City.Value, Address.Value, &quot;&quot;, ZIP_Postal_Code.Value<br>&nbsp;&nbsp;&nbsp; mpiPatient.Telephone = Home_Phone.Value<br>&nbsp;&nbsp;&nbsp; mpiPatient.DateOfBirth = DateOfBirth.Value<br>&nbsp;&nbsp;&nbsp; <br>&nbsp;&nbsp;&nbsp; <br>&nbsp;&nbsp;&nbsp; ' Gender is codified so I have to map it from my string<br>&nbsp;&nbsp;&nbsp; If (Gender.Value = &quot;M&quot;) Then<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; mpiPatient.Gender = GenderType_Male<br>&nbsp;&nbsp;&nbsp; ElseIf (Gender.Value = &quot;F&quot;) Then<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; mpiPatient.Gender = GenderType_Female<br>&nbsp;&nbsp;&nbsp; Else<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; mpiPatient.Gender = GenderType_None<br>&nbsp;&nbsp;&nbsp; End If<br>&nbsp;&nbsp;&nbsp; <br>&nbsp;&nbsp;&nbsp; ' We also need to tell the MPI what the person's local ID is<br>&nbsp;&nbsp;&nbsp; mpiPatient.Identifiers.Add_2 &quot;NORTHWIND&quot;, ID.Value<br>&nbsp;&nbsp;&nbsp; <br>&nbsp;&nbsp;&nbsp; ' We'll pass up the health insurance # too so the MPI Can match<br>&nbsp;&nbsp;&nbsp; mpiPatient.Identifiers.Add_2 &quot;GOVT_ELB_HIN&quot;, HealthInsuranceNo.Value<br>&nbsp;&nbsp;&nbsp; </pre>
<p>The next thing we need to do is to tell the MPI what our details are, and we need to connect the MPI client to the actual MPI. To do this we set some properties on the MPI object itself. There is also a chance an error will be thrown, so we need to account
 for that as well.. If all goes well, we will pull down the MPI identifier and store it locally</p>
<pre>' Setup the MPI Connection<br>mpiClient.Endpoint = &quot;llp://192.168.0.100:8080&quot;<br>mpiClient.SendingApplication = &quot;NORTHWIND_DB&quot;<br>mpiClient.SendingFacility = &quot;NORTHWIND_INC&quot;<br>
<br>' Open the connection<br>mpiClient.Open<br>
<br>' Register the patient<br>mpiClient.RegisterPatient mpiPatient<br>
<br>' Was that successful?<br>If (Err &lt;&gt; 0) Then<br>&nbsp;&nbsp;&nbsp; MsgBox &quot;Something went wrong:&quot; &#43; Error<br>Else<br>&nbsp;&nbsp;&nbsp; ' Pull down the MPI identifier and store it locally<br>&nbsp;&nbsp;&nbsp; MPIId.Value = mpiClient.CrossReferenceQuery(mpiPatient.Identifiers.Item(0), &quot;ENT_ID&quot;)<br>End If<br>
<br>' Close the connection<br>mpiClient.Close</pre>
<p>&nbsp;</p>
<p>If successful, when we press &ldquo;Register in MPI&rdquo; the MPI identifier will be populated.</p>
<p><a href="http://download-codeplex.sec.s-msft.com/Download?ProjectName=mediccr&DownloadId=1644237"><img title="image" src="http://download-codeplex.sec.s-msft.com/Download?ProjectName=mediccr&DownloadId=1644238" alt="image" width="1206" height="1014" border="0" style="padding-top:0px; padding-left:0px; display:inline; padding-right:0px; border:0px"></a></p>
<p>&nbsp;</p>
<p>This patient will also appear in the client registry administration portal.</p>
<p>&nbsp;</p>
<p><a href="http://download-codeplex.sec.s-msft.com/Download?ProjectName=mediccr&DownloadId=1644239"><img title="image" src="http://download-codeplex.sec.s-msft.com/Download?ProjectName=mediccr&DownloadId=1644240" alt="image" width="999" height="1419" border="0" style="padding-top:0px; padding-left:0px; display:inline; padding-right:0px; border:0px"></a></p>
</div><div class="ClearBoth"></div>