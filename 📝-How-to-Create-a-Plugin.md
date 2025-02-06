<p>This guide will walk you through creating a plugin for the system. Plugins extend functionality by implementing a standard interface and integrating seamlessly into the core system.</p>
<h2>📌 Core Plugin Structure</h2>
<p>To develop a plugin, follow these steps:</p>
<ol>
<li><strong>Create a new folder</strong> inside the <code inline="">plugins</code> directory.</li>
<li><strong>Implement the Plugin interface</strong> within this folder.</li>
<li><strong>Add the plugin to the manager.</strong></li>
<li><strong>Define the plugin’s configuration</strong> for integration and execution.</li>
</ol>
<h2>🛠️ Plugin Interface</h2>
<p>Each plugin must implement the following methods:</p>

Method | Signature | Description
-- | -- | --
Initialize | Initialize() | Runs before processing the ActivityWatch (AW) data. Used for setup tasks.
Execute | Execute(watcher string, events Events, userID string, includeHostName bool) | Processes the AW data and executes the core logic.
ReplicateConfig | ReplicateConfig(path string) | Replicates the plugin’s configuration (for service purposes).
RawName | RawName() string | Returns the module’s raw name.
Name | Name() string | Returns the formatted configuration name, following the format aw-plugin-{RawName}.yaml.


<h2>🔧 Example Plugin Implementation</h2>
<p>Here’s a basic example of a plugin implementing the interface:</p>
<pre><code class="language-go">package exampleplugin

import (
	"fmt"
)

type ExamplePlugin struct {}

func (p *ExamplePlugin) Initialize() {
	fmt.Println("Initializing Example Plugin...")
}

func (p *ExamplePlugin) Execute(watcher string, events Events, userID string, includeHostName bool) {
	fmt.Printf("Executing plugin for watcher: %s with user ID: %s\n", watcher, userID)
}

func (p *ExamplePlugin) ReplicateConfig(path string) {
	fmt.Printf("Replicating config to: %s\n", path)
}

func (p *ExamplePlugin) RawName() string {
	return "example"
}

func (p *ExamplePlugin) Name() string {
	return "aw-plugin-example.yaml"
}
</code></pre>
<h2>📁 Plugin Folder Structure</h2>
<p>Ensure your plugin follows this folder structure:</p>
<pre><code>plugins/
├── exampleplugin/
│   ├── plugin.go (basic inheritance of a plugin)
│   ├── operations.go (operations of the plugin)
|   ├── config.go (if there is a configuration of the plugin)
</code></pre>
<h2>🔗 Integrating the Plugin</h2>
<p>Once your plugin is ready:</p>
<ol>
<li>Place it in the <code inline="">plugins</code> directory.</li>
<li>Ensure it implements all required methods.</li>
<li>Register it within the system for execution.</li>
</ol>
<h3>✅ Next Steps</h3>
<ul>
<li>Test your plugin with sample AW data.</li>
<li>Extend functionality based on specific use cases.</li>
<li>Contribute to the system by submitting a PR with your plugin!</li>
</ul></body></html>