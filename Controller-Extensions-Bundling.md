<h3>Getting started with the Bundling Extensions</h3>
<p>The purpose of the Bundling Controller extensions is to allow for an individual to add per page script bundle and style bundle references from the controller to the head of the view.<br>To get started follow these steps:</p>
<ol>
  <li>To get started you will need to add this using statement in your controller. <br>
<code>using UAngelASPExtentions.ExtraExtentions.Strings</code></li>
  <li>You will also need to add required code to the view.<br> This will require a few steps if you have not already done so while working with another extension category. If you have followed these steps already in another section please ignore them.<br>
<ol>
<li>
Use intelsence with the HtmlHelper extensions in the razor view code follow the following steps.:
<ol>
  <li>Find the "~\Views\webconfig" file</li> 
  <li>In the file find the <code>&lt;namespaces&gt;</code>; under <code>&lt;pages pageBaseType="System.Web.Mvc.WebViewPage"&gt;</code>; under <code>&lt;system.web.webPages.razor&gt;</code>; under the root.</code></li> 
  <li>Add the line <code>&lt;add namespace="AngelASPExtentions.ASPMVCRazorHTMLHelperExtentions" /&gt;</code></li>  
</ol> 
</li>
<li>Add the following Code to the html head of the view <code>@Html.RenderBundles()</code>. Note: This may be located in a layout view.</li>
</ol>
</li>
</ol>
!Note!: ViewBag.ScriptBundles should be kept empty as the method makes use of this name space.
