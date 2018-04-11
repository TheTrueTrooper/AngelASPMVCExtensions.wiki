<h3>Getting started with the Razor and Json Templating to String</h3>
<p>The purpose of the Razor and Json Templating to String Controller Extensions is to allow for an individual to Use the Razor engine to output to a usable string for Email(extra).<br>To get started follow these steps:</p>
<ol>
  <li>To get started you will need to add this using statement in your controller if you have not already done so.</li>
</ol>
<br>
<code>using UAngelASPExtentions.ASPMVCControllerExtentions</code></li><br><br>
!Note!: The system will save your last model so that there will be no data loss.
<br>
<h3>Using the Get RazorTemplate As String</h3>
Usage Is simple.
<br>
Simply call <code>this.GetRazorTemplateAsString("YourViewsName", "YourModel")</code> and it will return a string representation of the razor output for you.
<br>
If there is no model and templating is Viewbag based simply call <code>this.GetRazorTemplateAsString("YourViewName") and it will return a string representation of the Json output for you.</code> 
<pre><code>
        /// Gets a String rep. of a view Back after Templateing. This is usefull if you would like to Template an email or something?
        /// returnsThe HTML Templated rep. as a string
        public static string GetRazorTemplateAsString(this Controller This, string ViewName, object Model)
</code></pre>

<h3>Using the Get Json As String</h3>
Usage Is simple.
<br>
Simply call <code>this.GetJsonAsString("YourViewName", "YourModel")</code> 
</code> 
<pre><code>
        /// Gets a String rep. of a view Back after serializing for json.
        /// returnsThe Json rep. as a string
        public static string GetJsonAsString(this Controller This, object)
</code></pre>



