<p><em>Below are the tools associated with data retrieval in GRIME AI:</em></p>
<ul>
<li><a href="#2.1">Site tabs</a></li>
<li><a href="#2.2">USGS Sites</a></li>
<li><a href="#2.3">PhenoCam Sites</a></li>
<li><a href="#2.4">NEON Sites</a></li>
<li><a href="#2.5">Searching for sites</a></li>
<li><a href="#2.6">Camera &amp; Station Map</a></li>
<li><a href="#2.7">Local Files</a></li>
</ul>

<a id='2.1'></a><h2>Site tabs</h2>
<p>GRIME AI retrieves images and data from three camera networks. Each has its own tab, in this order: <strong>USGS Sites</strong>, <strong>PhenoCam Sites</strong> and <strong>NEON Sites</strong>. All three tabs share the same layout:</p>
<ul>
<li><strong>Site list</strong> (left): a search field at the top, the list of sites, and a line showing how many sites are listed and how many are checked. Click the arrow next to a site to see its details and links to the provider's site. Links open in your web browser.</li>
<li><strong>Site Preview</strong> (top right): a midday image from the highlighted site (each tab's section below says how it is chosen). If no midday image is found, the most recent image is shown and the title reads <em>Site Preview (last available image)</em>. If there is no image, the panel reads <em>No image available.</em>, or <em>No internet available.</em> when the internet can't be reached. Use the <strong>+</strong>, <strong>&minus;</strong>, <strong>100%</strong> and <strong>Fit</strong> buttons or the mouse wheel to zoom, and drag to pan.</li>
<li><strong>Download table</strong> (bottom right): one row for each checked site (one row for each checked data product on the NEON tab). The first row, <strong>All checked sites</strong>, sets the start date, end date and time window for every row below it. Any row can then be changed on its own. When a site's images do not cover the range, the range is moved to fit the site's record.</li>
<li><strong>Folder row</strong> (bottom): the download folder, <strong>Browse...</strong> to choose it, and the download button.</li>
</ul>
<p>Drag the borders between the site list, the preview and the table to resize them. GRIME AI remembers the sizes.</p>
<p>When more than one site is checked, each site downloads into its own subfolder, named for the site, inside the download folder.</p>

<a id='2.2'></a><h2>USGS Sites</h2>
<p>The <strong>USGS Sites</strong> tab lists the cameras on the USGS HIVIS network.</p>
<img src="graphics/Data%20Retrieval%20-%20USGS%20Overview.jpg" width="85%">
<ul>
<li>Expanding a camera shows its camera record and the NWIS time series available at its streamgage.</li>
<li><strong>Site Preview</strong>: the newest image taken within 2 hours of the camera's local noon, searching back up to 7 days.</li>
<li>Check a camera to add it to the download table. The table shows the <strong>Image Count</strong> for the chosen range and the camera's first and newest image dates (<strong>min Date</strong>, <strong>max Date</strong>). The first row shows the total image count for all checked cameras.</li>
<li>Dates and times are in the camera's local time zone.</li>
<li>Cameras that USGS has hidden are not listed. Click <strong>Show hidden cameras</strong> below the list to include them; they appear in gray italics.</li>
<li><strong>Download</strong> saves each camera's images in an <em>Images</em> folder and its gage height and discharge in a <em>data</em> folder: <em>&lt;download folder&gt;/&lt;camera ID&gt;/Images</em> and <em>&lt;download folder&gt;/&lt;camera ID&gt;/data</em>. A camera without an NWIS site number has no sensor data.</li>
<li><strong>Correlate Sensor Data</strong> matches downloaded images with the NWIS sensor readings and writes a report of matches, misalignments and gaps. Select a camera folder (with <em>Images</em> and <em>data</em>), a folder of camera folders, or a folder of images. GRIME AI then asks for the match tolerance in seconds; 0 uses half the sensor's sampling interval.</li>
</ul>

<a id='2.3'></a><h2>PhenoCam Sites</h2>
<p>The <strong>PhenoCam Sites</strong> tab lists the cameras on the PhenoCam network.</p>
<img src="graphics/Data%20Retrieval%20-%20PhenoCam%20Overview.jpg" width="85%">
<ul>
<li>Expanding a site shows its location, camera, vegetation and climate details, and, for each region of interest (ROI), links to its PhenoCam page and summary files.</li>
<li><strong>Site Preview</strong>: the image closest to noon, within 1 hour of noon, on the newest day that has one. The search goes back up to 30 days from the site's last image date, so inactive sites also show a preview. Clicking an ROI name shows an image from that ROI's camera view.</li>
<li>Check a site to add it to the download table. The table shows the site's <strong>First Date</strong> and <strong>Last Date</strong> and the <strong>Image Count</strong> for the chosen range and time window. The first row shows the total for all checked sites.</li>
<li>Times are in the site's local time.</li>
<li>Inactive sites are hidden. Click <strong>Show inactive sites</strong> below the list to include them; they appear grayed out, and their archived images can still be downloaded.</li>
<li><strong>Download Images</strong> starts the download. While it runs, the button reads <strong>Cancel Download</strong>. GRIME AI remembers the checked sites and their ranges.</li>
</ul>

<a id='2.4'></a><h2>NEON Sites</h2>
<p>The <strong>NEON Sites</strong> tab lists the NEON field sites.</p>
<img src="graphics/Data%20Retrieval%20-%20NEON%20Overview.jpg" width="85%">
<ul>
<li>Each site has two branches: <strong>Site details</strong> and <strong>Data products</strong>, which lists every data product available at the site.</li>
<li><strong>Site Preview</strong>: NEON site cameras are PhenoCam cameras, so the preview is chosen the same way as on the PhenoCam tab.</li>
<li>Check data products to add them to the download table. Products can be checked at more than one site. The <strong>Available</strong> column shows the months each product covers. The time window applies to image products only; other products show <em>n/a</em>.</li>
<li><strong>Download</strong> saves images in an <em>Images</em> folder and other data products in a <em>data</em> folder.</li>
</ul>

<a id='2.5'></a><h2>Searching for sites</h2>
<p>Type in the search field above a site list to narrow it. The list updates as you type. Rest the mouse on the search field for a few seconds to see the search syntax and the fields for that tab.</p>
<table>
<tr><th>Search</th><th>What it does</th></tr>
<tr><td><code>platte</code></td><td>A bare word matches any field.</td></tr>
<tr><td><code>state:NE</code></td><td>Matches one field.</td></tr>
<tr><td><code>camera:NE_Platte*</code></td><td><code>*</code> matches any characters, <code>?</code> one character. A wildcard pattern must match the whole value.</td></tr>
<tr><td><code>name:"Platte River"</code></td><td>Quotes for values with spaces.</td></tr>
<tr><td><code>lat&gt;=40</code> &nbsp; <code>newest&gt;2026-10-01</code></td><td>Comparisons on numbers and dates.</td></tr>
<tr><td><code>-hidden:true</code></td><td>A leading <code>-</code> excludes.</td></tr>
</table>
<p>All terms must match. Case is ignored. If a field name is not recognized, a message appears under the search field.</p>
<p>Fields on each tab:</p>
<ul>
<li><strong>USGS Sites</strong>: camera, name, desc, nwis, state, tz, pcode, hidden, lat, lon, newest, created</li>
<li><strong>PhenoCam Sites</strong>: site, location, group, type, veg, species, camera, orient, contact, roi, ecoregion, koppen, igbp, flux, active, lat, lon, elev, mat, map, first, last</li>
<li><strong>NEON Sites</strong>: site, name, state, domain, phenocam, product, lat, lon. A <code>product:</code> term also narrows the products listed under each site.</li>
</ul>
<p>Examples:</p>
<ul>
<li><code>state:NE nwis:06* newest&gt;2026-10-01 -hidden:true</code> (USGS)</li>
<li><code>group:NEON veg:GR elev&gt;500 -active:false</code> (PhenoCam)</li>
<li><code>domain:D01 product:DP1.20002 -state:ME</code> (NEON)</li>
</ul>

<a id='2.6'></a><h2>Camera &amp; Station Map</h2>
<p>The <strong>Camera &amp; Station Map</strong> tab shows camera sites and weather stations on a map.</p>
<ul>
<li>The checkboxes in the top-right corner turn each layer on or off:
<ul>
<li><strong>MESONET</strong>: weather stations from several state mesonets</li>
<li><strong>PhenoCam</strong>: PhenoCam camera sites</li>
<li><strong>USGS</strong>: USGS HIVIS camera sites</li>
<li><strong>NEON</strong>: NEON field sites</li>
<li><strong>Watersheds</strong>: watershed boundaries from the USGS Watershed Boundary Dataset (WBD)</li>
</ul></li>
<li>A pin with a number stands for that many sites close together. Zoom in to see them separately.</li>
<li>Use the <strong>+</strong> and <strong>&minus;</strong> buttons in the top-left corner or the mouse wheel to zoom, and drag to pan.</li>
<li>Click a USGS or PhenoCam pin to see the site's details and links.</li>
</ul>
<img src="graphics/Data%20Retrieval%20-%20Camera%20and%20Station%20Map.jpg" width="85%">

<a id='2.7'></a><h2>Local Files</h2>
<p>Certain features of GRIME AI allow the user to use their own images for data analysis, such as the Data Exploration tool, which is explained in the next page of the document. <a href="https://github.com/GRIME-Lab/GRIME-AI/wiki/03-Data-Preparation">Click here</a> to go there.</p><br>
<img src="graphics/GRIME-AI-Data-Exploration-Tab.png" width="90%">

<br><p><a href="#start-of-content">Back to Top</a></p>
