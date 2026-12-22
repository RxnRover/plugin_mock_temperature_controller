# Mock Temperature Plugin

This plugin simulates basic control over a liquid pump, including flow rate 
control, start and stop commands, and pressure monitoring. The plugin keeps 
a log of all data collected in a CSV format for easy analysis using a 
spreadsheet program.

## Installation

1. Download the latest `.vip` installer from the [Releases page](https://github.com/RxnRover/plugin_mock_pump_controller/releases).  
2. Double-click the downloaded `.vip` file to install it with VIPM.

### Manual Installation (optional)

Download this plugin by clicking the "Code" button in the top right of its 
GitHub repository and selecting "Download ZIP". Extract the ZIP file into your 
`<documents>/Plugins/ReactorComponents` directory to finish installation. 
Create the `ReactorComponents` subdirectory if it does not already exist.

### Standalone Installation (Rxn Rover exectuable `rxnrover.exe`)

1. In LabVIEW, build this plugin as a packed project libray (`.lvlibp`)
2. Create a folder for the plugin containing:
    - the build `lvlipb` file
    - `plugin.conf`
    - any other files the plugin needs
3. Move the folder into the `plugins` folder inside Rxn Rover's top-level folder:
        <Rxn Rover folder>/
            -- rxnrover.exe
            -- plugins/
                    <plugin folder>
                        <plugin name>.lvlibp
                        plugin.conf
