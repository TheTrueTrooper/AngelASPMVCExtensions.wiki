<h3>Getting started with the Redirect Extensions</h3>
<p>The purpose of the Redirect Extensions is for you to redirect to a post back page from a get. This is useful for emails to lead to a post function.<br>To get started follow these steps:</p>
<ol>
  <li>To get started you will need to add this using statement in your controller if you have not already done so.</li>
</ol>
<br>
<code>using UAngelASPExtentions.ASPMVCControllerExtentions</code></li>
<br>
<h3>Using the Redirect To Post Action</h3>
Usage Is simple.
<br>
Simply call <code>return this.RedirectToPostAction("YourActionsName", "YourContollersName", "YourModel")</code> and redirect the user
<br>
The overloads
<pre><code>
        ///     This Redirects to a an action in any controller
        /// Throws
        ///     an exception if the data is not flat. Use only simple serializable data types in data as a property
        ///     this is to ensure a consitency
        /// returns a PostRedirectResult that redirects to a post
        public static ActionResult RedirectToPostAction(this Controller This, string Action, string Contoller, object Data)
        

        ///     This Redirects to a an action in current controller
        /// Throws
        ///     an exception if the data is not flat. Use only simple serializable data types in data as a property
        ///     this is to ensure a consitency
        /// returnsa PostRedirectResult that redirects to a post
        public static ActionResult RedirectToPostAction(this Controller This, string Action, object Data)
</code></pre>