What began a few years ago as a wrapper around App Fabric Caching allowing for communication with PHP has matured into a robust full-page caching solution for WordPress and Project Nami installations running on Microsoft Azure.

<a href="https://projectnami.blob.core.windows.net/cache/project-nami-blob-cache-3.1.0.zip">Download Blob Cache 3.1.0 now</a>
<h2>Blob Cache Plugin</h2>
A plugin for WordPress and Project Nami sites which writes page output to Blob Storage for later serving. Full headers are maintained in the cache, allowing transparent support for XML, JSON, etc. in addition to HTML. Posts are purged from the cache on save/update. Site admins may also purge individual pages via a button on the Admin Bar.

<a href="https://github.com/ProjectNami/projectnami-blob-cache">View the source code on GitHub</a>
<h2>Blob Cache Module</h2>
Using the IIS Integrated Pipeline, this module intelligently examines requests to your web site for possible cache hits. (Logged in users automatically bypass the cache, along with other special cases.) When found, the page content is quickly retrieved from Blob Storage and served to the client, complete with reconstruction of the original response headers.  PHP is never invoked for cache hits, greatly improving site performance and reliability.

For further performance enhancement, MaxAge is set for short-term client caching.  Support has also been added for returning 304 Not Modified to the browser if the copy in the server cache still matches the one in the client cache, reducing data transfer.

<a href="https://github.com/ProjectNami/ProjectNamiBlobCache">View the source code on GitHub</a>
<h2>Blob Cache Cleanup</h2>
This WebJob scans your storage container for Blob Cache files and removes expired content on a schedule you set.  Should be run at least daily to free up space and control costs, though we recommend hourly execution.

<a href="https://github.com/ProjectNami/ProjectNamiBlobCacheCleanup">View the source code on GitHub</a>
<h2>Blob Cache Loader</h2>
Another WebJob, this one is essentially a spider which crawls your site and adds pages to cache in advance of browser requests.  It is able to bypass the Blob Cache Module through the use of a pre-shared key which you define.  You are able to control the pages the spider starts with, the depth at which it will crawl the site, and how often it runs to reload the cache.  For best results, set the cache duration in the Blob Cache Plugin to slightly longer than the time between executions of this WebJob.

<a href="https://github.com/ProjectNami/ProjectNamiCacheLoader">View the source code on GitHub</a>
<h2>What does it cost to operate?</h2>
Unlike other external caching solutions designed to be shared by a pool of web servers, the cost is quite minimal.  Rather than paying for caching servers, you pay standard Blob Storage usage rates.  Sites with several million page views per month will see charges well under US $5 per month, while smaller sites may pay less than US $1 per month.
<h2>But what can it really do for site performance?</h2>
When properly configured with Blob Cache Loader, you can proactively put content into the cache and deliver an end-user experience better than most any other site based on WordPress. In addition to this site, here's some other examples so you can see for yourself...

<a href="https://easyhealthoptions.com">https://EasyHealthOptions.com</a>

<a href="https://projectnami.blob.core.windows.net/cache/project-nami-blob-cache-3.1.0.zip">Download Blob Cache 3.1.0 now</a>

<a href="https://github.com/ProjectNami/ProjectNamiBlobCache/issues">Support is handled within the GitHub repo</a>
