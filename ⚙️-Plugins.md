## Available Plugins

| Plugin    | Description                       | Has Config | Config File             |
|-----------|-----------------------------------|------------|-------------------------|
| `filters` | Filters the data of ActivityWatch | ✅          | `aw-plugin-filtes.yaml` |


## How to integrate a plugin 

### 1. Explore Available Plugins
- Check the available plugins from the table above.
- The table lists plugins along with their:
  - **Name**: The identifier used in configuration.
  - **Usability**: A brief description of its purpose.
  - **Configuration Name**: If the plugin requires additional configuration, this specifies the expected file name.

### 2. Integrating a Plugin
To enable a plugin, add its name to the `plugins` setting in `aw-sync-agent`. You can do this via:

- **Flags** (CLI argument):  
  ```sh
  ./aw-sync-agent --plugins "PluginName1|PluginName2"
  ```

- **YAML Configuration** (`aw-sync-settings.yaml`):  
  ```yaml
  plugins:
    - PluginName1
    - PluginName2
  ```

- **Environment Variable**:  
  ```sh
  export PLUGINS="PluginName1|PluginName2"
  ```

### 3. Configuring Plugins
Some plugins require additional configurations. If a plugin has a **configuration name** listed:

- Copy the configuration name from the plugin repository.
- Create a corresponding configuration file inside the `./configs` directory.
- The filename must match exactly as listed in the **Configuration Name** column.

Example for a plugin with  name `filters`:
```sh
cd ./configs
touch ./configs/aw-plugin-filters.yaml
```

Then, edit `aw-plugin-filters.yaml` according to the plugin's requirements.

### 4. Testing Configuration
Before deploying the agent, verify that your configuration is correct:

```sh
./aw-sync-agent -testConfig
```

This will check for misconfigurations and ensure everything is set up correctly.
