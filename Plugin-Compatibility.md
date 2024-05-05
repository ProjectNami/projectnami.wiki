We make no attempts to maintain an exhaustive list of WordPress plugins which do or do not work with Project Nami.  There are simply too many plugins available.  But we can offer some guidance on evaluating the plugins you want to use.

Plugins fall into four basic categories...
<ul>
 	<li><strong>Plugins which use the WordPress APIs.</strong>  These plugins should always work.  If something is broken, then it is most likely a bug in Project Nami that has not been seen before and needs to be corrected.</li>
</ul>
<ul>
 	<li><strong>Plugins which query the database directly.</strong>  These plugins <strong><em>may</em></strong> work.  Many times the SQL statement will execute successfully.  If it produces an error, we attempt to translate the query and resubmit it to the database.  Translation efforts are not guaranteed to work, and they may introduce slight performance reductions as the query will have to be resubmitted with every failed execution attempt.  We welcome pull requests which help to improve and expand the translation support.  The translation functions are found in <a href="https://github.com/ProjectNami/projectnami/blob/master/wp-includes/translations.php">/wp-includes/translations.php</a></li>
</ul>
<ul>
 	<li><strong>Plugins which create their own database tables.</strong>  These plugins are very likely to fail.  While translation functions exist for table creation, there are so many different ways to structure those statements in MySQL that we simply cannot support all of them.  It may be possible to work around some of them through the addition of plugin-specific translation updates as above, and we welcome such submissions.</li>
</ul>
<ul>
 	<li><strong>Plugins which call the MySQL objects directly.</strong>  These plugins are guaranteed to fail.  Obviously the point of Project Nami is to use SQL Server, so the MySQL objects are not configured and in some installations may not even exist.  An example of this type of plugin is WooCommerce.</li>
</ul>
The fastest way to determine if a plugin is attempting direct database access?  Search within the plugin files for <strong><em>$wpdb</em> </strong>as it should only be referenced with DB queries.