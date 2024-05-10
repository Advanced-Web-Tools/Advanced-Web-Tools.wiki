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
    
  - ### 4.3 Blocks
    - `createBlockCollection` used to register block collection.
      
      ```php
      function createBlockCollection(string $collection, BlockCollection $blockCollection);
      ```
      - Usage of this function:
        ```php
        $urlToIcons = HOSTNAME . "/awt-content/plugins/" . $collection . "/data/icons/";
        
        $blocks = [
            new block('Title', $defaultPath . "titleBlock.html", $urlToIcons . "title.png", "Adds a large H1 text to your page."),
            new block('Paragraph', $defaultPath . "paragraphBlock.html", $urlToIcons . "paragraph-solid.svg", "Creates paragraph text element."),
            new block('Ordered List', $defaultPath . "listBlock.html", $urlToIcons . "list-text.png", "Creates a numbered list. You can add/remove items in options panel."),
            new block('Unordered List', $defaultPath . "unorderedList.html", $urlToIcons . "list-text.png", "Creates a bullet list. You can add/remove items in options panel."),
            new block('Space', $defaultPath . "spacerBlock.html", $urlToIcons . "line-spacing.png", "Add space between elements. You can set height or width to space elements even more."),
            new block('Empty Block', $defaultPath . "emptyBlock.html", $urlToIcons . "cubes.png", "An empty block that can be used to group or stack other blocks together."),
            new block('Columns', $defaultPath . "gridBlock.html", $urlToIcons . "column.png", "Adds horizontal columns to your page. Column direction can be changed in options panel."),
            new block('Image', $defaultPath . "mediaBlock.html", $urlToIcons . "image.png", "Import an image from your media library. Image can be changed from options panel.")
        ];
        
        
        
        //Blocks is an array that groups blocks together
        
        
        $collection = new BlockCollection("Default Blocks", $blocks, $urlToIcons . "blocks.png");
        
        //Collection is an object that stores all the info about blocks
        
        
        createBlockCollection("Default Blocks", $collection);
        
        //Used to tell AWT that there is a new collection of blocks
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
All classes are loaded automatically (except plugin ones).

  ### 5.1 admin/admin

  ```php
  class admin extends sessionHandler
  {
      private databaseConfig $database;
      private object $mysqli;
      private profiler $profiler;
  }
  ```



Usage:

  1. CRUD operations for accounts
  2. Changing passwords
  3. Verifying password strength



Methods:

- `public function getAccountByEmailOrUsername(string $search): array`: locates account in the database

- `public function getAccountById(int $id): array`: locates account in the database by id

- `public function changePassword(string $newPassword, int $id): bool`: changes the password of account

- `public function createAccount(string $email, string $username, string $firstname, string $lastname, string $password, int $permission_level): string`: creates account

- `public function getAccountList() : array`: gets all the accounts from the database

- `public function deleteAccount(int $id) : string`: deletes account and returns status in form of strings

- `public function updateInfo(int $id, string $fname, string $lname, string $email, null|string $password) : string`: updates information of the account and returns status in form of string

### 5.2  admin/authenitcation

```   php
class authentication extends sessionHandler
{
    protected string $loginInfo;
    protected string $password;
    private array $retrieved;
    protected object $database;
    private object $mysqli;
    private object $stmt;

    public function __construct()
    {
        $this->database = new databaseConfig;
        $this->database->checkAuthority();
        $this->mysqli = $this->database->getConfig();
    }
}
```

Usage:

1. Authenticates the user.
2. Verifies if user is signed-in.



Methods:

- `public function authenticateUser($login, $password) : bool`:  User authentication. Returns true if succeeded otherwise false.
- `public function checkAuthentication() : bool`: Checks if user is signed in and if his account still exists.



### 5.3 admin/navbar

```php
class navbar 
{
    protected array $items;
    protected object $profiler;

    public function __construct()
    {
        $this->profiler = new profiler;
    }
}
```

Usage:

1. Creates navigation items on the dashboard



Methods:

- `public function addItem(array $item) : void`:  Adds navigation item to the group.
- `public function writeItems() : void`: Prints navigation items on the page.



### 5.4 admin/profiler

```php
class profiler extends sessionHandler
{   
    public int $id;
    public string $name;
    public string $email;
    public string $firstname;
    public string $lastname;
    public int $permissionLevel;
    public string $accountType;

    public function __construct()
    {   
        $this->sessionHandler();

        $this->name = 'none';
        $this->email = 'none';
        $this->firstname = 'none';
        $this->lastname = 'none';
        $this->permissionLevel = 4;

        if(isset($_SESSION['userInfo'])) {
            $this->id = $_SESSION['userInfo']['id'];
            $this->name = $_SESSION['userInfo']['username'];
            $this->email = $_SESSION['userInfo']['email'];
            $this->firstname = $_SESSION['userInfo']['firstname'];
            $this->lastname = $_SESSION['userInfo']['lastname'];
            $this->permissionLevel = $_SESSION['userInfo']['permission'];
            if($this->permissionLevel == 0) $this->accountType = 'Admin';
            if($this->permissionLevel == 1) $this->accountType = 'Moderator';
            if($this->permissionLevel == 2) $this->accountType = 'Author';
        }

    }
}
```

Usage:

1. Returns and stores account information.
2. Validates account permission.



Methods:

- `public function getProfile() : array`: Returns account information.
- `public function checkPermissions(int $requiredPerm) : bool`: Checks if account has sufficient permission to view or do certain stuff.



### 5.5 admin/reset

```
class reset extends admin
{

    private string $email;

    private string $fname;

    private int $user_id;

    private int $code;

    private mail $mail;


    public function __construct(string $email = "")
    {
        $this->email = $email;

    }
}
```

Usage:

1. Creates and sends password reset link via email.
2. Verifies password reset request.



Methods:

- `public function generateResetLink(): bool`:  Creates password reset link, returns true on success otherwise false.
- `public function checkPasswordResetCode(int $code): bool`:  Verifies password reset code, returns true on success, otherwise false.
- `public function forgotPasswordRestart(int $code, string $password): bool`: Resets the password.



### 5.6 api/api

```php
abstract class api
{

    private settings $settings;

    private notifications $notifications;

    private string $whitelist;

    private string $origin;

    private string $apiEnabled;

    /*
    This will be overriden in child class
    Use this to fix it
    public function __construct()
    {
        parent::__construct();

        Code...

    }

    */

    public function __construct()
    {
        $this->settings = new settings();
        $this->apiEnabled = $this->settings->getSettingsValue("Enable API");
        $this->whitelist = $this->settings->getSettingsValue("API request whitelist");

        if (array_key_exists('HTTP_ORIGIN', $_SERVER)) {
            $this->origin = $_SERVER['HTTP_ORIGIN'];
        }
        else if (array_key_exists('HTTP_REFERER', $_SERVER)) {
            $this->origin = $_SERVER['HTTP_REFERER'];
        } else {
            $this->origin = $_SERVER['REMOTE_ADDR'];
        }

        $this->whitelist .= " http://localhost https://localhost ::1 127.0.0.1";

        $this->notifications = new notifications;
    }
}
```

Usage:

1. Add plugin to the API.
2. Verifies API requests.



Methods:

- `public function Api()`: Must be overridden using `parent::Api();`. Your custom code goes into this method.
- `public function checkForData() : bool`:  Checks if there is data sent in `$_POST['data']`
- `public function checkIfRequestInWhitelist(): bool`: Validates if API request came from allowed source.



### 5.7 blocks/block

```php
class block {
    public string $name;
    public string $iconURL;
    public string $description;
    public string $descriptionImageURL;
    public string $path;
    private string $body;
    public function __construct(string $name, string $path, string|null $iconURL = NULL, string|null $description = NULL) {
        $this->name = $name;
        $this->path = $path;
        $this->iconURL = $iconURL ?? "/";
        $this->description = $description ?? "This is a $name block.";
        $this->loadBlock();
    }
}
```

Usage:

1. Creates a block.
2. Returns information about the block.

Methods:

- `public function getBlockInfo() : array`:  Returns block info.
- `public function getBlock() : string`:  Returns body of the block as a string.



### 5.8 blocks/BlockCollection

```PHP
class BlockCollection {
    public string $name;
    public string $description;
    public string $iconURL;
    public array $blocks;

    public function __construct(string $name = "Unnamed Collection", array $blocks = array(), string|null $iconURL = NULL, string|null $description = NULL) {
        $this->name = $name;
        $this->blocks = $blocks;
        $this->description = $description ?? "This is a $name collection.";
        $this->iconURL = $iconURL ?? "/";
    }
}
```

Usage:

1. Creates block collection.
2. Returns information about the collection.



Methods:

- `public function getInfo() : array`  Returns collection info.
- `public function addBlockToCollection(string $name, block $block) : void`:  Adds block to the collection retroactively.
- `public function getAllBlocks() : array`: Returns an array of block objects.
- `public function getBlockFromCollection(string $name) : string`: Returns body of the block from collection by it's name.



### 5.9 blocks/BlockOptions

```php
class BlockOptions {
    public string $path;
    private string $body;
    public function __construct(string $path) {
        $this->path = $path;
        $this->loadOption();
    }
}
```

Usage:

1. Pushes block options to the page editor.



Methods:

- `public function getOptions() : string`  Returns body of options.



### 5.10 cache/cache

```php
class cache extends SessionHandler
{
    public bool $cacheEnabled;
    private int $fileDuration;
    private int $sessionDuration;
    private string $location;
    private array $files;
    private object $settings;
    public function initializeCache()
    {   
        $this->settings = new settings;
        $cacheEnabled = $this->settings->getSettingsValue('enable_caching');

        if($cacheEnabled === "true") $this->cacheEnabled = true;
        if($cacheEnabled === "false") $this->cacheEnabled = false;
        $this->sessionDuration = $this->settings->getSettingsValue('page_caching_time');
        $this->fileDuration = $this->settings->getSettingsValue('cache_in_session_time');
        $this->location = CACHE;
        $this->sessionHandler();
    }
}
```

Usage:

1. Manages cached pages.



Methods:

- `public function scanCacheDirectory()`: Scans directory for cache.
- `public function validateCache()`: Deletes cache that is too old.
- `public function checkForCache($name) : bool`: Checks if page is cached.
- `public function readCache($name)`: Returns either bool if cache is not enabled or if page is not cached. Otherwise returns page body.
- `public function writePageCache($name, $content)`: Caches the page.
- `public function clearCache()`: Clears all cached pages.



### 5.11 content (namespace)

Not relevant for plugin development sole purpose of this is for AWT to install and manage packages.



### 5.12 database/databaseConfig

```php
final class databaseConfig
{
    private static string $hostname = "";
    private static string $database = "";
    private static string $username = "";
    private static string $password = "";
    private static string $key = "";
    private static int $keyLength;
    private array $authorized;
    private string $fileHash;
    private string|array $caller;
    private int $allow;
    private static array $allowedCallers = array(
        JOBS . 'loaders' . DIRECTORY_SEPARATOR . 'awt-autoLoader.php',
        ROOT . DIRECTORY_SEPARATOR . 'index.php',
        JOBS . 'loaders' . DIRECTORY_SEPARATOR . 'awt-themesLoader.php',
        CLASSES . 'admin' . DIRECTORY_SEPARATOR . 'admin.class.php',
        CLASSES . 'admin' . DIRECTORY_SEPARATOR . 'reset.class.php',
        CLASSES . 'admin' . DIRECTORY_SEPARATOR . 'authentication.class.php',
        CLASSES . 'admin' . DIRECTORY_SEPARATOR . 'profiler.class.php',
        CLASSES . 'plugins' . DIRECTORY_SEPARATOR . 'plugins.class.php',
        CLASSES . 'themes' . DIRECTORY_SEPARATOR . 'themes.class.php',
        CLASSES . 'themes' . DIRECTORY_SEPARATOR . 'settings.class.php',
        CLASSES . 'menu' . DIRECTORY_SEPARATOR . 'menu.class.php',
        CLASSES . 'content' . DIRECTORY_SEPARATOR . 'pluginInstaller.class.php',
        CLASSES . 'content' . DIRECTORY_SEPARATOR . 'themeInstaller.class.php',
        CLASSES . 'paging' . DIRECTORY_SEPARATOR . 'paging.class.php',
        CLASSES . 'paging' . DIRECTORY_SEPARATOR . 'editor.class.php',
        CLASSES . 'paging' . DIRECTORY_SEPARATOR . 'renderer.class.php',
        CLASSES . 'settings' . DIRECTORY_SEPARATOR . 'settings.class.php',
        CLASSES . 'media' . DIRECTORY_SEPARATOR . 'albums.class.php',
        CLASSES . 'media' . DIRECTORY_SEPARATOR . 'media.class.php',
        CLASSES . 'notifications' . DIRECTORY_SEPARATOR . 'notifications.class.php',
        CLASSES . 'notifications' . DIRECTORY_SEPARATOR . 'attention.class.php',
        CLASSES . 'store' . DIRECTORY_SEPARATOR . 'store.class.php',
        CLASSES . 'store' . DIRECTORY_SEPARATOR . 'updater.class.php',
        CLASSES . 'mail' . DIRECTORY_SEPARATOR . 'mail.class.php',
    );

    private object $mysqli;

    public function __construct()
    {
        databaseConfig::$keyLength = strlen(databaseConfig::$key);

        $this->mysqli = new mysqli(databaseConfig::$hostname, databaseConfig::$username, databaseConfig::$password, databaseConfig::$database);

        if ($this->mysqli->connect_error) {
            die("Database Connection Error");
        }
    }
}
```

Usage:

1. Manages database.
2. Retrieves database connection.



Methods:

- `public function checkAuthority() : int`: Checks if plugin is allowed to use database. ***MUST BE CALLED BEFORE FETCHING CONFIG***.
- `public function getConfig() : object|bool`:  Gets the config returns false if plugin is not authorized to use database. Otherwise returns `mysqli` object.
- `public function getCaller() : string|array`:  Returns information about requester.
- `public function getSecretKey() : string|array`:  Creates new secret key for the plugin.
- `public function authorizeUsage($action, $file, $hash, $key = '') : bool`:  Authorizes the plugin to use database.
- `public function checkForTable(string $tableName) : bool`:  Checks if table exists.
- `public function checkIfFileAuthorized(string $fileHash, string $name) : bool`: Checks if file is authorized by it's hash.



### 5.13 mail/mail

```php
class mail {

    private databaseConfig $databaseConfig;
    private object $mysqli;
    private string $subject;
    private string $content;
    public string $recipient;
    public string $sender;
    private DateTime $date;
    private PHPMailer $mail;
    
    public function __construct(string $sender, string $reciever, string $subject, string $content = "") {

        $this->databaseConfig = new databaseConfig;

        $this->databaseConfig->checkAuthority() == 1 or die("Fatal error database acces not allowed for " . $this->databaseConfig->getCaller());

        $this->mysqli = $this->databaseConfig->getConfig();

        $this->sender = $sender;
        $this->recipient = $reciever;
        $this->content = $content;
        $this->mail = new PHPMailer(true);
        $this->subject = $subject;
        $this->date = new DateTime("now");
    }
}
```

Usage:

1. Sends email via local server.
2. Manages messaging inside AWT.



Methods:

- `public function sendTestMessage() : bool`: Tests if server is working.
- `public function sendMessage(string $name = "") : bool`: Sends email with custom senders name.
- `public function fetchMail(int $sent = 1, bool $strict = false) : array`: Returns all sent emails by status `sent`, or by currently signed-in user `strict`.
- `public function fetchMailInbox() : array`: Returns all email that user received (inside AWT).
- `public function getMessage(int $id, bool $strict = false) : array`: Returns the message by `id`. Can also be set to only fetch messages by currently signed-in user `strict`.

































