<h3>Getting started</h3>
<p>
<h5>Most features<h5>
To get stared for most features just include the DLL
<a href="/TheTrueTrooper/AngelASPExtentions/releases/download/1.0/AngelASPExtentions.dll" rel="nofollow">AngelASPExtentions.dll</a> in your files references and then make the necessary using statements in files. Using includes include statements will be elaborated on in following sections.<br><br>
Here is a quick overview of using statements from the root AngelASPExtentions namespace:  
<ol>
  <li>AngelASPExtentions.ASPMVCControllerExtentions: this space holds all Controller specific extensions</li> 
  <li>AngelASPExtentions.ASPMVCRazorHTMLHelperExtentions: this space holds all HtmlHelper specific extensions for use in razor views</li>
  <li>AngelASPExtentions.ExtraExtentions.Strings: this space holds all Controller specific extensions</li>
  <li>AngelASPExtentions.ExtraExtentions.Types: this space holds all Controller specific extensions</li>
  <li>AngelASPExtentions.ASPMVCCustomResults: this space holds all Controller specific extensions</li>  
  <li>AngelASPExtentions.ExtraClasses.Strings: this space holds all Controller specific extensions</li>
</ol> 

Additionally to use intelsence with the HtmlHelper extensions in the razor view code follow the following steps:
<ol>
  <li>Find the "~\Views\webconfig" file</li> 
  <li>In the file find the 'namespaces'; under 'pages pageBaseType="System.Web.Mvc.WebViewPage"'; under 'system.web.webPages.razor'; under the root.</li> 
  <li>Add the line 'add namespace="AngelASPExtentions.ASPMVCRazorHTMLHelperExtentions" /'</li>    
</p>