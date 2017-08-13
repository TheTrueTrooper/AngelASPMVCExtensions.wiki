<h3>Getting started</h3>
<p>
<h5>Most features<h5>
To get stared for most features just include the DLL
<a href="/TheTrueTrooper/AngelASPExtentions/releases/download/1.0/AngelASPExtentions.dll" rel="nofollow">AngelASPExtentions.dll</a> in your files references and then make the necessary using statements in files. Using includes include statements will be elaborated on in following sections.<br><br>
Here is a quick overview of using statements from the root AngelASPExtentions namespace:  
<ol>
  <li><code>AngelASPExtentions.ASPMVCControllerExtentions: this space holds all Controller specific extensions</code></li> 
  <li><code>AngelASPExtentions.ASPMVCRazorHTMLHelperExtentions: this space holds all HtmlHelper specific extensions for use in razor views</code></li>
  <li><code>AngelASPExtentions.ExtraExtentions.Strings: this space holds all Extra String specific extensions</code></li>
  <li><code>AngelASPExtentions.ExtraExtentions.Types: this space holds all Extra Type specific extensions</code></li>
  <li><code>AngelASPExtentions.ExtraClasses.Strings: this space holds all the String Extension related classes. There is a single dictionary class here you can use with a string extension.</code></li>
  <li><code>AngelASPExtentions.ASPMVCCustomResults: this space holds all the Result classes. You shouldn't need this except if you wanted to extend them.</code></li>  
</ol>

There may be additional set up depending on the particular name space such as ASPMVCRazorHTMLHelperExtentions. We will elaborate in the sections on these specifics.