<h2>Available Plugins</h2>

Plugin | Description | Has Config | Config File
-- | -- | -- | --
`filters` | Filters the data of ActivityWatch | ✅ | `aw-plugin-filters.yaml`


<hr>
<h2>How to Integrate a Plugin</h2>
<h3>1. Explore Available Plugins</h3>
<p>Before integrating a plugin, check the <strong>Available Plugins</strong> table above. Each plugin entry includes:</p>
<ul>
<li><strong>Name</strong>: The identifier used in configuration.</li>
<li><strong>Description</strong>: A brief summary of its function.</li>
<li><strong>Configuration Requirement</strong>: Indicates whether the plugin requires a separate configuration file.</li>
<li><strong>Config File Name</strong>: The expected filename for plugin-specific configurations.</li>
</ul>
<h3>2. Enabling a Plugin</h3>
<p>You can enable a plugin by specifying it in the <code inline="">plugins</code> setting of <code inline="">aw-sync-agent</code>. There are multiple ways to do this:</p>
<h4><strong>A. Using Command-Line Flags</strong></h4>
<pre><code class="language-sh">./aw-sync-agent --plugins "PluginName1|PluginName2"
</code></pre>
<h4><strong>B. Using YAML Configuration (<code inline="">aw-sync-settings.yaml</code>)</strong></h4>
<pre><code class="language-yaml">plugins:
  - PluginName1
  - PluginName2
</code></pre>
<h4><strong>C. Using an Environment Variable</strong></h4>
<pre><code class="language-sh">export PLUGINS="PluginName1|PluginName2"
</code></pre>
<h3>3. Configuring Plugins</h3>
<p>Some plugins require additional configurations. If a plugin has a configuration file specified (as seen in the <strong>Config File Name</strong> column), follow these steps:</p>
<h4><strong>A. Create the Configuration File</strong></h4>
<p>Navigate to the <code inline="">configs</code> directory and create the necessary file:</p>
<pre><code class="language-sh">cd ./configs
touch aw-plugin-{filterName}.yaml
</code></pre>
<h4><strong>B. Edit the Configuration File</strong></h4>
<p>Modify <code inline="">aw-plugin-{filterName}.yaml</code> as per the plugin’s requirements. Refer to the plugin’s documentation for specific configuration details.</p>
<h3>4. Testing Your Configuration</h3>
<p>Before running the agent, ensure your configuration is correctly set up by running:</p>
<pre><code class="language-sh">./aw-sync-agent -testConfig
</code></pre>
<p>This will validate the configuration and report any errors.</p>
<h2>Need Help?</h2>
<p>If you run into any issues:</p>
<ul>
<li>Check the logs for errors (<code inline="">./aw-sync-agent -testConfig</code>).</li>
<li>Ensure your configuration files are correctly named and formatted.</li>
<li>Open an issue in the repository for further assistance.</li>
</ul>
