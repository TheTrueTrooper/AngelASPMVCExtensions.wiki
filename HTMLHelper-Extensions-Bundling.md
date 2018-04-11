<h3>Getting started with the Bundling Extensions</h3>
<p>The purpose of the Bundling Controller Extensions is to allow for an individual to add per page script bundle and style bundle references from the controller to the head of the view.<br>To get started follow these steps:</p>
<ol>
  <li>To get started you will need to add this using statement in your controller if you have not already done so. <br>
<code>using UAngelASPExtentions.ASPMVCControllerExtentions</code></li>
  <li>You will also need to add required code to the view.<br> This will require a few steps if you have not already done so while working with another extension category. If you have followed these steps already in another section please ignore them.<br>
<ol>
<li>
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
<br>
!Note!: ViewBag.ScriptBundles should be kept empty as the method makes use of this property name space in the view bag. If it is not empty It may throw an exception.
<br>
<h3>Using the Bundling Extensions</h3>
Usage Is simple after adding <code>@Html.RenderBundles()</code> to the views head.
<h5>Script Bundles</h5>
To add a script simply follow these steps:
<ol>
  <li>Make a script bundle. If you need help with this visit <a href="https://docs.microsoft.com/en-us/aspnet/mvc/overview/performance/bundling-and-minification">Bundling and Magnification Documents</a>  as the bundling system its self is a MS product.</li>
  <li>Then you will need to the following code to your controller where appropriate. <code>@Html.AddToRenderscriptBundles("~YourBundle")</code> and it will return a the HTMLHelper so that you can chain call.</li>
</ol>

Over Loads include
<pre><code>
         /// <summary> 
         ///     For Use on view side to create a list for Rendering in view using Html.VRenderBundlesSylesAndScripts extention 
         ///     this one in particular is used For style bundles 
         ///     Is useful for perpage bundles so it can be rendered in the head while not Requiring it for all 
         /// throws exeption on  
         ///   ViewBag.StyleBundles not being NULL and is not a Array as presset by earlier call, because it adds your list to ViewBag.StyleBundles 
         /// Returns  
         ///     the Conroller for easy Chaining that is line seperatatable for easy read 
         /// </summary> 
         /// <param name="This">The HtmlHelper to chain off(us this. in method)</param> 
         /// <param name="StyleBundles">A list of virtual paths on which to find StyleBundles</param> 
         /// <returns>HtmlHelper for chaining</returns> 
         public static HtmlHelper AddToRenderStyleBundles(this HtmlHelper This, string[] StyleBundles) 

 
         /// <summary> 
         ///     For Use on view side to create a list for Rendering in view using Html.VRenderBundlesSylesAndScripts extention 
         ///     this one in particular is used For style bundles 
         ///     Is useful for perpage bundles so it can be rendered in the head while not Requiring it for all 
         /// throws exeption on  
         ///   ViewBag.StyleBundles not being NULL and is not a Array as presset by earlier call, because it adds your list to ViewBag.StyleBundles 
         /// Returns  
         ///     the Conroller for easy Chaining that is line seperatatable for easy read 
         /// </summary> 
         /// <param name="This">The HtmlHelper to chain off(us this. in method)</param> 
         /// <param name="StyleBundles">A list of virtual paths on which to find StyleBundles</param> 
         /// <returns>HtmlHelper for chaining</returns> 
         public static HtmlHelper AddToRenderStyleBundles(this HtmlHelper This, List<string> StyleBundles) 

 
         /// <summary> 
         ///     For Use on view side to create a list for Rendering in view using Html.VRenderBundlesSylesAndScripts extention 
         ///     this one in particular is used For style bundles 
         ///     Is useful for perpage bundles so it can be rendered in the head while not Requiring it for all 
         /// throws exeption on  
         ///   ViewBag.StyleBundles not being NULL and is not a Array as presset by earlier call, because it adds your list to ViewBag.StyleBundles 
         /// Returns  
         ///     the Conroller for easy Chaining that is line seperatatable for easy read 
         /// Note 
         ///     Does nothing if input is null useful for place holding or templating  
         ///     This also means it ill not throw unless it has input 
         /// </summary> 
         /// <param name="This">The HtmlHelper to chain off(us this. in method)</param> 
         /// <param name="StyleBundles">A list of virtual paths on which to find StyleBundles</param> 
         /// <returns>HtmlHelper for chaining</returns> 
         public static HtmlHelper AddToRenderStyleBundles(this HtmlHelper This, string StyleBundles) 

 
         /// <summary> 
         ///     For Use on view side to create a list for Rendering in view using Html.VRenderBundlesSylesAndScripts extention 
         ///     this one in particular is used For script bundles 
         ///     Is useful for perpage bundles so it can be rendered in the head while not Requiring it for all 
         /// throws exeption on  
         ///   ViewBag.ScriptBundles not being NULL and is not a Array as presset by earlier call, because it adds your list to ViewBag.StyleBundles 
         /// Returns  
         ///     the Conroller for easy Chaining that is line seperatatable for easy read 
         /// </summary> 
         /// <param name="This">The HtmlHelper to chain off(us this. in method)</param> 
         /// <param name="StyleBundles">A list of virtual paths on which to find ScriptBundles</param> 
         /// <returns>HtmlHelper for chaining</returns> 
         public static HtmlHelper AddToRenderScriptBundles(this HtmlHelper This, string[] ScriptBundles) 

 
         /// <summary> 
         ///     For Use on view side to create a list for Rendering in view using Html.VRenderBundlesSylesAndScripts extention 
         ///     this one in particular is used For script bundles 
         ///     Is useful for perpage bundles so it can be rendered in the head while not Requiring it for all 
         /// throws exeption on  
         ///   ViewBag.ScriptBundles not being NULL and is not a Array as presset by earlier call, because it adds your list to ViewBag.StyleBundles 
         /// Returns  
         ///     the Conroller for easy Chaining that is line seperatatable for easy read 
         /// </summary> 
         /// <param name="This">The HtmlHelper to chain off(us this. in method)</param> 
         /// <param name="StyleBundles">A list of virtual paths on which to find ScriptBundles</param> 
         /// <returns>HtmlHelper for chaining</returns> 
         public static HtmlHelper AddToRenderScriptBundles(this HtmlHelper This, List<string> ScriptBundles) 

         /// <summary> 
         ///     For Use on views side to create a list for Rendering in view using Html.VRenderBundlesSylesAndScripts extention 
         ///     this one in particular is used For script bundles 
        ///     Is useful for perpage bundles so it can be rendered in the head while not Requiring it for all 
         /// throws exeption on  
         ///   ViewBag.ScriptBundles not being NULL and is not a Array as presset by earlier call, because it adds your list to ViewBag.StyleBundles 
         /// Returns  
         ///     the HtmlHelper for easy Chaining that is line seperatatable for easy read 
         /// </summary> 
         /// <param name="This">The HtmlHelper to chain off(us this. in method)</param> 
         /// <param name="StyleBundles">A list of virtual paths on which to find ScriptBundles</param> 
         /// <returns>HtmlHelper for chaining</returns> 
         public static HtmlHelper AddToRenderScriptBundles(this HtmlHelper This, string ScriptBundles = null) 
</code></pre>
<h5>Style Bundles</h5>
To add a style simply follow these steps:
<ol>
  <li>Make a style bundle. If you need help with this visit <a href="https://docs.microsoft.com/en-us/aspnet/mvc/overview/performance/bundling-and-minification">Bundling and Magnification Documents</a>  as the bundling system its self is a MS product.</li>
  <li>Then you will need to the following code to your controller where appropriate. <code>@Html.AddToRenderStyleBundles("~YourBundle")</code> and it will return a the contoller so that you can chain call.</li>
</ol>

Over Loads include
<pre><code>
        ///     You should consider HtmlHelper.AddToRenderStyleBundles extention first as this is bad practice but might be useful
        ///     For Use on controllers side to create a list for Rendering in view using HtmlHelper.RenderBundlesSylesAndScripts extention
        ///     this one in particular is used For style bundles
        ///     Is useful for perpage bundles so it can be rendered in the head while not Requiring it for all
        /// throws exeption on 
        ///    ViewBag.StyleBundles not being NULL and is not a Array as presset by earlier call, because it adds your list to ViewBag.StyleBundles
        /// Returns 
        ///     the Controller for easy Chaining that is line seperatatable for easy read
        public static Controller AddToRenderStyleBundles(this Controller This, string[] StyleBundles)

        ///     You should consider HtmlHelper.AddToRenderStyleBundles extention first as this is bad practice but might be useful
        ///     For Use on controllers side to create a list for Rendering in view using Html.VRenderBundlesSylesAndScripts extention
        ///     this one in particular is used For style bundles
        ///     Is useful for perpage bundles so it can be rendered in the head while not Requiring it for all
        /// throws exeption on 
        ///   ViewBag.StyleBundles not being NULL and is not a Array as presset by earlier call, because it adds your list to ViewBag.StyleBundles
        /// Returns 
        ///     the Controller for easy Chaining that is line seperatatable for easy read
        public static Controller AddToRenderStyleBundles(this Controller This, List<string> StyleBundles)

        ///     You should consider HtmlHelper.AddToRenderStyleBundles extention first as this is bad practice but might be useful
        ///     For Use on controllers side to create a list for Rendering in view using Html.VRenderBundlesSylesAndScripts extention
        ///     this one in particular is used For style bundles
        ///     Is useful for perpage bundles so it can be rendered in the head while not Requiring it for all
        /// throws exeption on 
        ///   ViewBag.StyleBundles not being NULL and is not a Array as presset by earlier call, because it adds your list to ViewBag.StyleBundles
        /// Returns 
        ///     the Controller for easy Chaining that is line seperatatable for easy read
        /// Note
        ///     Does nothing if input is null useful for place holding or templating 
        ///     This also means it ill not throw unless it has input
        public static Controller AddToRenderStyleBundles(this Controller This, string StyleBundles)
</code></pre>

