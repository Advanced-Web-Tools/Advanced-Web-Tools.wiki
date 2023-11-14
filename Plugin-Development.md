## 1. Getting started
***
-  As we learned in [Developer Guide](./Developer-Guide) plugins are made of **two** files:
  - `plugin.main.php`: This is the file that is being loaded. We can use built-in functions and classes to change plugins behavior.
  - `plugin.xml`: This file contains all the info for the plugin. It is used for the installation process and `Database Access Control`.

- Plugins also have **two** important directories `data`, and its sub-directory **icons**.

## 2. Creating first plugin.

***

- Firstly you need to setup environment. Refer to [Developer Guide](./Developer-Guide) for that.

- After setting up environment, create a folder wherever you want on your PC. We will use `Documents`.
  ```bash
  cd ~/Documents
  ```

- Create a directory for your plugin, and go to that direcotry.

  ```bash
  mkdir Plugin
  cd Plugin/
  ```

- Now we need to create `plugin.xml`, `plugin.main.php` and `data/icons` directory.

  ```bash
  touch plugin.xml
  touch plugin.main.php
  mkdir data
  mkdir data/icons
  ```

- In order to tell `Installer` more about your plugin, you need to write some info into the `plugin.xml`.
- Use whatever IDE you'd like for that. Content of the `plugin.xml` should look like this:

  ```xml
  <?xml version="1.0"?>
  <plugin>
    <name>Plugin</name>
    <version>0.0.1</version>
    <description>Plugin Tutorial </description>
    <icon></icon>
  </plugin>
  ```
- Modify the values such as `name` , `version`, `description` and `icon` to your liking.

> **IMPORTANT**<br>
> Installer will **ALWAYS** create a folder for your plugin based on plugins name!
> This means that once someone installs your plugin and you decide to change the name, that instance will **NOT** be able to update your old version of the plugin, instead it will install it as a new one.

- In order to set the icon for the plugin you need to have icon placed in `data/icons`. Then replace `<icon>` in `plugin.xml` with the name of your icon. Ex. `icon.svg`.

- Now we need to add PHP code to `plugin.main.php`. In this example we want to create a plugin that will add new page to the dashboard.

- Firstly we need to determine if dashboard is active. For that you can use `DASHBOARD` constant.
  ```php
  if(defined('DASHBOARD')) { //Do something }
  ```
- This way we can be sure our plugin is executing the code, only when `Dashboard` is active.
- Now we want to create a navigation item for dashboard. AWT's `admin\navbar` class will be used for that.

  ```php
  use admin\navbar;

  if(defined('DASHBOARD')) { 

    $name = "Plugin";  ///This is plugins name that can be used to quickly create links and paths to your resources, its not mandatory

    $nav = new navbar;

  }
  ```
- To create new navigation item you can call `addItemMethod` and `HOSTNAME` (to obtain the domain name) constant. Pass the array to the method to create link information:
  ```php
  $nav->addItem(array('name' => 'Plugin', 'link' => HOSTNAME . 'awt-admin/?page=Tutorial', 'permission' => 2));
  ```
  - `name`: Used as a text for the navigation item.
  - `link`: URL to the page.
  - `permission`: This will determine for what account type the item will be shown.
  - `icon`: Link icon not shown here but can be created like this: <br><br>
    ```php
    $location = HOSTNAME . 'awt-content/plugins/'. $name .'/data/icons/';
    $nav->addItem(array('icon' => $location . '<your-icon>', 'name' => 'Plugin', 'link' => HOSTNAME . 'awt-admin/?page=Tutorial', 'permission' => 2));
    ```
    <br>
  - `attr`: HTML attributes that are written when creating navigation item. Example: `'attr' => 'target="_blank"'`.
  <br>
- Your code should look like this now:<br>
  ```php
  use admin\navbar;

  if(defined('DASHBOARD')) { 

    $name = "Plugin";  ///This is plugins name that can be used to quickly create links and paths to your resources, its not mandatory

    $nav = new navbar;

    $location = HOSTNAME . 'awt-content/plugins/'. $name .'/data/icons/';
    
    $nav->addItem(array('icon' => $location . '<your-icon>', 'name' => 'Plugin', 'link' => HOSTNAME . 'awt-admin/?page=Tutorial', 'permission' => 2));
  }
  ```

- Now we need to register new navigation item. AWT has globally reserved variables that are used for registration. We are using `$navbar` array for this.
  ```php
  array_push($navbar, $nav);
  ```

- For the end we need to register new page for the plugin.
  - Create new file:
    ```bash
     touch plugin.page.php
    ```
  - Write content to it:
    ```php
       <?php
       echo "Hello from my first plugin!";
    ```
  - Now in `plugin.main.php` we need to register the page. Using global array `$pluginPages` and `PLUGINS` constant.
    ```php
    $pluginPages['Tutorial'] = PLUGINS.$name.DIRECTORY_SEPARATOR.'plugin.page.php';
    ```
  > **IMPORTANT**
  > $pluginPages array must have a key that corresponds to `location` page name in the `$nav->addItem()`, at the end of the `location` you must create a $_GET parameter `page=<page name>`.

- This is how your basic plugin should look like:
  - `plugin.xml`:
    ```xml
    <?xml version="1.0"?>
      <plugin>
      <name>Plugin</name>
      <version>0.0.1</version>
      <description>Plugin Tutorial </description>
      <icon>espaol-svgrepo-com.svg</icon>
    </plugin>
    ```
  - `plugin.main.php`:
    ```php
     <?php
    use admin\navbar;
    if(defined('DASHBOARD')) { 

      $name = "Plugin";  ///This is plugins name that can be used to quickly create links and paths to your resources, its not mandatory

      $nav = new navbar;

      $location = HOSTNAME . 'awt-content/plugins/'. $name .'/data/icons/';
    
      $nav->addItem(array('icon' => $location . 'espaol-svgrepo-com.svg', 'name' => 'Plugin', 'link' => HOSTNAME . 'awt-admin/?page=Tutorial', 'permission' => 2));
    
      array_push($navbar, $nav);

      $pluginPages['Tutorial'] = PLUGINS.$name.DIRECTORY_SEPARATOR.'plugin.page.php';
    }
    ```
  - Directory structure: <br>
    `data/icons/espaol-svgrepo-com.svg`

- Finally zip all your files and name the zip file whatever you like, and install it.
- If the installation is successful you will see your plugin on `Plugins` page and new navigation item you just created.
  ![image](https://github.com/ElStefanos/Advanced-Web-Tools/assets/46761434/d7471dac-8e65-4eae-95f9-fb9d86d3ffec)

- After clicking on the new navigation item our page will be shown.
  ![image](https://github.com/ElStefanos/Advanced-Web-Tools/assets/46761434/61f760ad-987b-4c43-bdeb-1d47385f6862)

## 3. Constants And Global Variables

***

Plugins work by sharing variables that are crucial for plugins proper work.
They also rely on paths that are defined as constants in AWT.

 - ### 3.1 Constants

   - `ROOT`: This constant provides path to to the base directory where AWT is located.
   - `SRC`: This constant provides path to `awt-src` directory.
   - `CLASSES`: This constant provides path to `classes` directory.
   - `ADMIN`: This constant provides path to `awt-admin` directory.
   - `FUNCTIONS`: This constant provides path to `functions` directory.
   - `JOBS`: This constant provides path to `jobs` directory.<br>

   - `DATA`: This constant provides path to `awt-data` directory.
   - `CACHE`: This constant provides path to `cache` directory.
   - `UPLOADS`: This constant provides path to `uploads` directory.
   - `TEMP`: This constant provides path to `temp` directory.<br>

   - `CONTENT`: This constant provides a path to the directory where `plugins` and `themes` are installed.
   - `PLUGINS`: This constant provides a path to the directory where `plugins` are installed.
   - `THEMES`: This constant provides a path to the directory where `themes` are installed.

   - `WHITELIST`: Defines if whitelist is enabled.
   - `WHITELIST_LIST`: Contains list of IP addresses that are allowed.
   - `USE_PLUGINS`: Defines if plugins are enabled.
   - `HOSTNAME_PATH`: Contains a subdirectory where AWT is installed.
   - `HOSTNAME`: Contains a domain name from where AWT is being accessed from.

   - `DASHBOARD`: Only available if dashboard is active.
   - `JOB`: Only available if dashboard job is active. Example `signInOut` job for dashboard.
   - `THEME_EDIT`: Only available if theme editor page is active.
   - `API`: Only available if current page is `api.php`.


 - ### 3.2 Global variables
   - `dependencies`: A array used to register dependency. Used keys are `high`, `medium`, `low`. Keys represent importance of dependencies.
   - `engines`: A array used to register an engine. Used keys are `start` and `end`. Keys represent when the engine is being loaded.
   - `plugins`: Contains list of installed plugins.
   - `navbar`: A array used to register navigation item with the dashboard.
   - `pluginPages`: A array used to register new plugin page. Key must be set. Key should be named after the page.
   - `dashboardWidgets`: A array used to register widgets that are shown on the dashboard.
   - `loadedPlugins`: Contains a list of loaded plugins.
   - `pluginBlocks`: A array used to register new block group for the page editor.
   - `loadedBlocks`: Contains a list of loaded blocks.
   - `widgets`: Not implemented yet, but will be used to create widgets on pages.
   - `api_executors`: This is only available when current page is `api.php`.

## 4. Important functions


  - ### 4.1 Dependency functions
    - `addDependency`: This function is used to register new dependency with plugin loader.
      ```php
      addDependency($priority, $name, $path, $version = '');
      ```
      - Usage of this function:
        ```php
        $dependenciePath = PLUGINS.'floatingNavigation'.DIRECTORY_SEPARATOR.'src'.DIRECTORY_SEPARATOR.'floatingEditor.fun.php';
        addDependency('high', 'floatingNavigation', $dependenciePath, '0.0.1');
        ```
  - ## 4.2 Engines functions
    - `addEngine`: This function is used to register new engine.
      ```php
      addEngine(string $name, string $path, string $version, string $runtime);
      ```
      - Usage of this function:
        ```php
        $name = 'awtMetrics';
        $version = "0.0.1";
        $src = PLUGINS.'awtMetrics'.DIRECTORY_SEPARATOR.'src'.DIRECTORY_SEPARATOR;
        $enginePath = $src.'awtMetrics.php';
        addEngine($name, $enginePath, $version, 'start');
        ```
    - `runtime` can be `start` or `end`.
  - ### 4.3 Blocks functions
    - `createBlockCollection` used to register block collection or group.
      ```php
      createBlockCollection(string $collection);
      ```
      - Usage of this function:
        ```php
        $collection = "Default Blocks";
        createBlockCollection($collection);
        ```
    - `checkForCollection` check if block collection exists. Returns boolean.
      ```php
      function checkForCollection(string $collection) : bool;
      ```
    - `addBlock` used to add block to collection.
      ```php
      addBlock(array $block, string $collection);
      ```
      - Usage of this function:
        ```php
        $collection = "Default Blocks";
        $title = array("name" => "Title", "path" => $defaultPath."titleBlock.html");
        addBlock($title, $collection);
        ```
  - ### 4.4 Dashboard Widgets
    - `pushToWidgets` used to register widget for dashboard.
      ```php
      function pushToWidgets(array $widget);
      ```
      - Usage of this function:
        ```php
        $name = "awtDashboardWidgets";
        $src = PLUGINS.$name.DIRECTORY_SEPARATOR.'src'.DIRECTORY_SEPARATOR;
        $page_widget = array("name" => "Pages list Widget", "src" => $src."pageListWidget.php");
        $pushToWidgets($page_widget);
        ```
## 5. Classes
***
All classes are loaded automatically.




