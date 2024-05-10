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
    
  - ### 4.2 Engines functions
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



### 5.14 menu/menu

```php
class menu {
    public array $menus;
    public array $activeMenu;
    private object $dataBase;
    private object $mysqli;

    public function __construct()
    {
        $this->dataBase = new databaseConfig;
        $this->dataBase->checkAuthority() == 1 or die("Fatal error database access for " . $this->dataBase->getCaller() . " was denied");
        $this->mysqli = $this->dataBase->getConfig();
        $stmt = $this->mysqli->prepare("SELECT * FROM `awt_menus` ORDER BY `id` ASC;");
        $stmt->execute();
        $this->menus = $stmt->get_result()->fetch_all(MYSQLI_ASSOC);
        $stmt->close();
    }
}
```

Usage:

1.  Changing active menus.
2.  CRUD operations for menus.



Methods:

- `public function setActiveMenu(string $name) : void`: Changes active menu.
- `public function getActiveMenus() : array`: Returns active menu.
- `public function retrieveMenuItems() : array`: Returns menu content.
- `public function createMenu(string $name, string $items) : void`: Creates new menu.
- `public function updateMenu(string $name, string $items) : void`: Updates menu content.
- `public function retrieveAllMenus() : array`: Fetches all menus.



### 5.15 notifications/attention

```php
class attention
{
	private string $caller;
    private string $reason;
    private int $solved;
    private object $mysqli;
    private databaseConfig $databaseConfig;
    public function __construct(string $caller, string $message)
    {
        $this->caller = $caller;
        $this->reason = $message;

        $this->solved = 0;

        $this->databaseConfig = new databaseConfig();
    }
}
```

Usage:

1. Inform user about issues that needs to be resolved.



Methods:

- `public function raiseOnMissingPlugin(string $pluginName): bool`: Raises attention on missing plugin.
- `public function raiseOnMissingDatabasePermission() : bool`: Raises attention on missing database access.
- `public function getUnresolved(): array`: Gets all problems that user didn't solve.
- `public function setAsSolved(int $id) : void`: Sets a problem as solved.



### 5.16 notifications/notifications

```php
class notifications {
    private object $mysqli;
    private object $database;
    public string $caller;
    public string $content;
    public string $importance; 
    public function __construct(string $caller = "", string $content = "", string $importance = "low") 
    {

        $this->caller = $caller;
        $this->content = $content;
        $this->importance = $importance;

        $this->database = new databaseConfig();

        $this->database->checkAuthority() == 1 or die("Fatal error database access for " . $this->database->getCaller() . " was denied");

        $this->mysqli = $this->database->getConfig();

    }
}
```

Usage:

1. Informs all users about actions taken by other users.
2. Informs all users about incidents like: (trying to access database without permission).



Methods:

- `public function lateConstruct(string $caller = "", string $content = "", string $importance = "low")`: Allows class to be inherited without `parent::_construct()`.
- `public function createNotification(string $caller, string $content, string $importance)`: Creates notification retroactively.
- `public function pushNotification()`: Pushes notification to database.
- `public function getNotifications(int $limit)`: Fetches notifications.
- `public function getNotificationsOfType(int $limit, string $type)`: Gets only certain notifications. Current types (priorities) are:
  1. incident
  2. notice (user actions)
  3. high
  4. medium
  5. low
- `public function getNotificationsByDate(string $date, string $type)` : Gets notifications by date and type.



### 5.18 paging/editor

```php
class editor extends paging
{
    public function __construct(array $pluginPages)
    {
        parent::__construct($pluginPages);

        $this->database = new databaseConfig;

        $this->database->checkAuthority() == 1 or die("Fatal error database access for " . $this->database->getCaller() . " was denied");

        $this->mysqli = $this->database->getConfig();
    }
    
}
```

Usage: 

1.  CRUD operations for pages.



Methods: 

- `public function updatePage(string $name, string $page, string $status = "live", int $override = 0)`: Updates page content.
- `public function uploadPage(string $name, string $page, string $status = "live", int $override = 0)`: Saves the page for the first time.
- `public function createEmptyPage(string $name) : bool`: Creates new page.
- `public function loadPageEdit(int $id)`: Loads the page for editor.
- `public function getEveryPage() : array`: Fetches the list of pages.
- `public function changeInfo(int $id, string $change, string $value) : bool` : Changes page information `change` (name of the change), `value` new `change`'s value.
- `public function deletePage(int $id) : bool`: Deletes the page.



### 5.19 paging/paging

```php
class paging extends cache
{
    protected array $adminPages;
    protected array $pluginPages;
    public array $pages;
    private object $database;
    private object $mysqli;
    public function __construct(array $pluginPages)
    {
        $this->pages = array();

        $this->adminPages = array(
            'Dashboard' => ADMIN . 'pages' . DIRECTORY_SEPARATOR . 'dashboard.php',
            'Themes' => ADMIN . 'pages' . DIRECTORY_SEPARATOR . 'themes.php',
            'Plugins' => ADMIN . 'pages' . DIRECTORY_SEPARATOR . 'plugins.php',
            'Store' => ADMIN . 'pages' . DIRECTORY_SEPARATOR . 'store.php',
            'Settings' => ADMIN . 'pages' . DIRECTORY_SEPARATOR . 'settings.php',
            'Accounts' => ADMIN . 'pages' . DIRECTORY_SEPARATOR . 'accounts.php',
            'Customize' => ADMIN . 'pages' . DIRECTORY_SEPARATOR . 'customize.php',
            'Pages' => ADMIN . 'pages' . DIRECTORY_SEPARATOR . 'pages.php',
            'Media' => ADMIN . 'pages' . DIRECTORY_SEPARATOR . 'media.php',
            'Page Editor' => ADMIN . 'pages' . DIRECTORY_SEPARATOR . 'pageEditor.php',
            'Menus' => ADMIN . 'pages' . DIRECTORY_SEPARATOR . 'menus.php',
            'Mail' => ADMIN . 'pages' . DIRECTORY_SEPARATOR . 'mail.php',
            'Theme Editor' => ADMIN . 'pages' . DIRECTORY_SEPARATOR . 'themeEditor.php',
        );

        $this->pluginPages = $pluginPages;

        $this->database = new databaseConfig;

        $this->database->checkAuthority() == 1 or die("Fatal error database access for " . $this->database->getCaller() . " was denied");

        $this->mysqli = $this->database->getConfig();
    }
}   
```

Usage:

1. Fetches live and saved pages.
2. Handles built-in pages for themes.
3. Handles built-in admin pages.



Methods:

- `public function addBuiltInPage(string $name, string $path, string $description = '')`: Adds new built-in page (plugins or themes).
- `public function getPage(bool $loadAdmin = false, bool $selfCalled = false, string $varName = '') : string`: Returns page body via it's name. If `selfCalled` is true, the name of the object defined in `varName` will be accessible globally. If `loadAdmin` is true, it will look for admin pages.
- `public function getAllPages() : array`: Returns the list of pages.
- `public function loadPreview(string $token, string $name)`: Loads saved pages via token and name, and returns it's body.



### 5.20 paging/renderer

```php
class renderer
{
    private databaseConfig $database;
    private object $mysqli;
    public array $head;
    public array $body;
    public array $docStructure;
    public string $page;

    public function __construct()
    {

        $this->docStructure['doctype'] = "<!DOCTYPE html>";
        $this->docStructure['structure']['htmlTop'] = "<html>";
        $this->docStructure['structure']['head'] = "";
        $this->docStructure['structure']['body'] = "";
        $this->docStructure['structure']['htmlEnd'] = "</html>";

        $this->head = array();
        $this->body = array();
        $this->page = "";
    }
}
```

Usage:

1. Helps with organizing page body.
2. Sanitizes artifacts from page editor.



Method:

- `public function renderPage() : string`: Returns structured page body.
- `public function addToHead(string $html) : void`: Adds content to the page `<head>` before it's rendered.
- `protected function addHead() : void`: Creates `<head>` element.
- `public function addToBody(string $html) : void`: Adds content to `<body>` before it's rendered.
- `protected function addBody() : void`: Creates `<body>` element.
- `public static function sanitizePage(string $page) : string`: Sanitizes the page content before its rendered.



### 5.21 plugins/plugins

```php
class plugins
{
    private object $database;
    private object $mysqli;
    private object $xml;
    private object $writeXml;
    protected array $info;

    public function __construct()
    {
        $this->database = new databaseConfig;

        $this->database->checkAuthority() == 1 or die("Fatal error database access for " . $this->database->getCaller() . " was denied");
        $this->mysqli = $this->database->getConfig();

        $stmt = $this->mysqli->prepare("SELECT * FROM `awt_plugins` ORDER BY `id` ASC;");
        $stmt->execute();
        $this->info = $stmt->get_result()->fetch_all(MYSQLI_ASSOC);
        $stmt->close();

        foreach ($this->info as $key => $plugin) {

            if (file_exists(PLUGINS . $plugin['name'] . DIRECTORY_SEPARATOR . 'plugin.main.php')) {

                if (file_exists(PLUGINS . $plugin['name'] . DIRECTORY_SEPARATOR . 'plugin.xml')) {

                    $this->xml = new XMLReader;
                    $this->xml->open(PLUGINS . $plugin['name'] . DIRECTORY_SEPARATOR . 'plugin.xml');

                    while ($this->xml->read()) {
                        if ($this->xml->name != 'plugin' && $this->xml->name != '#text') {
                            if ($this->xml->nodeType == XMLReader::END_ELEMENT) {
                                continue;
                            }
                            if ($this->xml->name == 'authorizationFile') {

                                $file = explode(' ', $this->xml->readString());

                                $this->info[$key]['xml'][$this->xml->name] = '';

                                foreach ($file as $file) {
                                    $this->info[$key]['xml'][$this->xml->name] .= '|' . PLUGINS . $plugin['name'] . DIRECTORY_SEPARATOR . str_replace('.SPRT.', DIRECTORY_SEPARATOR, $file);
                                }
                            } else {
                                $this->info[$key]['xml'][$this->xml->name] = $this->xml->readString();
                            }
                        }
                    }
                }
            } else {
                unset($this->info[$key]);
                array_values($this->info);
            }

            $this->writeXml = new writeXml;

        }
    }
}
```

Usage:

1. Used by AWT to manage plugins.



Methods:

- `public function getPlugins() : array`:  Returns the list of plugins.
- `public function changeStatus(int $id, string $value) : bool`: Enables disables the plugin. `1` enabled, `0` disabled.



### 5.22 session/sessionHandler

```php
class sessionHandler
{
    private $time;
    private $keyConfig;
    private $key;
}
```

Usage:

1. Used to handle sessions.
2. Used to prevent session stealing (WIP).



Methods:

- `public function sessionHandler() : bool`:  Start the session.
- `public function sessionRemover($name)`: Removes the session.
- `protected function sessionClearing() : void`: Clears all sessions and cookies used to verify session ownership.
- `public function sessionDumper() : void`: Dumps all sessions.



### 5.23 settings/settings

```php
class settings
{
    private object $database;
    private object $mysqli;
    private object $profiler;
    private object $cache;
    public array $allSettings;

    public function __construct()
    {
        $this->database = new databaseConfig;

        $this->database->checkAuthority() == 1 or die("Fatal error database access for " . $this->database->getCaller() . " was denied");

        $this->mysqli = $this->database->getConfig();

        $this->profiler = new profiler;

        $this->cache = new cache;

        $this->fetchSettings();
        
    }
}
```

Usage:

1. Create new settings.
2. Change settings.
3. Delete settings.
4. Fetch settings.



Methods:

- `public function fetchSettings() : void`: Retrieves settings from database and stores them.
- `public function getSettingsValue(string $name)`: Returns setting value by it's name.
- `public function getSettingsPermission(string $name)`: Returns required permission level to change certain setting.
- `public function setSetting(string $name, string $value, int $required_permission = 0)`: Updates setting.
- `public function createSetting(string $name, string $value, string $category = "Miscellaneous")`: Creates new setting.
- `public function checkIfSettingExists(string $name) : bool`: Checks if setting exists.



### 5.24 settings/siteHealth

```php
class siteHealth extends notifications {
    public int $numberOfIncidents;
    public int $numberOfIncidentsToday;
    public int $numberOfNotices;
    public int $numberOfNoticesToday;
    public int $numberOfUnresolvedAttentions;
    public array $incidentsToday;
    public array $incidents;
    public array $noticesToday;
    public array $notices;
    public string $health;
    private int $maxHealth = 100;

    public function __construct()
    {   
        $this->lateConstruct();
        $this->incidentsToday = $this->getNotificationsByDate(date("Y-m-d"), "incident");
        $this->incidents = $this->getNotificationsOfType(100, "incident");

        $this->noticesToday = $this->getNotificationsByDate(date("Y-m-d"), "notice");
        $this->notices = $this->getNotificationsOfType(100, "notice");

        $this->numberOfIncidentsToday = count($this->incidentsToday);
        $this->numberOfIncidents = count($this->incidents);

        $this->numberOfNoticesToday = count($this->noticesToday);
        $this->numberOfNotices = count($this->notices);

        $attentions = new attention("Health", "check");

        $this->numberOfUnresolvedAttentions = count($attentions->getUnresolved());

    }
}
```

Usage:

1. Shows users current health status of the site.



Methods:

- `public function getHealth() : string`: Returns current health status.



### 5.25 store/store

```php
class store
{

    private object $settings;

    private object $database;

    private object $mysqli;

    private themeInstaller $themeInstaller;

    private pluginInstaller $pluginInstaller;

    private string $package;

    private string $type;

    public string $url;

    protected $response;

    private array $data;

    private string $api;

    public int $avaliablePluginUpdatesNumber;

    public int $avaliableThemeUpdatesNumber;

    public function __construct(string $apiCall = "", string $package = "", string $type = "")
    {

        $this->api = $apiCall;
        $this->package = $package;
        $this->type = $type;


        $this->url = "https://store.advancedwebtools.com/api.php";

        $this->data = ['api' => $this->api, 'package' => $this->package, 'type' => $this->type];

        $this->pluginInstaller = new pluginInstaller();

        $this->themeInstaller = new themeInstaller();
    }
}    
```

Usage:

1. Handles installation of themes and plugins.



Methods:

- `protected function sendRequest()`:  Sends the request to the store.
- `public function searchPackage()`: Searches for the package in the store.
- `public function checkAWTVersion()`: Checks for the latest version of AWT.
- `public function installPlugin(string $downloadPath)`: Installs plugin from the store.
- `public function installTheme(string $downloadPath)`: Installs theme from the store.
- `public function searchStore()`: Searches the store for the package.



### 5.26 store/updater

```php
class updater extends store
{
    public function __construct(string $apiCall = "", string $package = "", string $type = "")
    {
        parent::__construct($apiCall, $package, $type);
    }
}
```

Usage: 

1. Updates AWT/Plugins/Themes.



Methods:

- `public function updatePlugin()`: Updates the plugin.
- `public function updateTheme()`: Updates the theme.
- `public function updateAWTVersion()`: Updates AWT.



### 5.27 themes/modules

```php
class modules
{
    public array $requiredModules;
}
```

Usage:

1. Used for themes to register dynamic content. (footers, headers, sidebars etc...)



Methods:

- `public function addModule($name, $path)`: Registers new module.
- `public function loadModule($name, $additional_data = '') : string`: Loads the module and returns it's content.



### 5.28 themes/settings

```php
class settings extends themes
{

    public array $settings;
    private XMLReader $XMLReader;
    private databaseConfig $dataBase;
    private object $mysqli;

    protected string $settingsPath;

    public function __construct()
    {
        parent::__construct();
        $this->getActiveTheme();
        $this->settings = array();

        $this->dataBase = new databaseConfig();

        $this->dataBase->checkAuthority() == 1 or die("Fatal error database access for " . $this->dataBase->getCaller() . " was denied");
        $this->mysqli = $this->dataBase->getConfig();

        $this->settingsPath = THEMES . $this->activeTheme['name'] . DIRECTORY_SEPARATOR . 'settings.xml';

    }
}
```

Usage:

1. Used by themes to customize site.



Methods:

- `public function checkForSettings() : bool`: Checks if settings.xml exists.
- `public function getSettings() : bool`: Loads all settings.
- `public function readSettingsFromXML() : bool`: Reads settings from settings.xml.
- `public function getSettingsFromDatabase()`: Fetches changed settings from the database.
- `public function checkForSettingInDatabase(string $name) : int`: Checks if there are changed settings stored in the database.
- `public function changeSetting(string $name, string $value)`: Changes settings.
- `public function revertToOriginal(int $id)`: Revert given setting to its state from settings.xml
- `public function getSetting(string $name) : array`: Returns given setting.



### 5.29 themes/themes

```php
class themes extends modules
{
    private object $dataBase;
    private $authorized;
    private object $mysqli;
    protected array $themes;
    public array $activeTheme;
    public string $themeName;
    public string $themeVersion;
    public string $themeAuthor;
    public string $linkToThemeDir;

    public array $settingsPage;

    public function __construct()
    {
        $this->dataBase = new databaseConfig;
        $this->authorized = $this->dataBase->checkAuthority();

        $this->authorized = $this->dataBase->checkAuthority() == 1 or die("Fatal error database access for " . $this->dataBase->getCaller() . " was denied");
        $this->mysqli = $this->dataBase->getConfig();

        $stmt = $this->mysqli->prepare("SELECT * FROM `awt_themes` ORDER BY `id` ASC;");
        $stmt->execute();
        $this->themes = $stmt->get_result()->fetch_all(MYSQLI_ASSOC);
        $stmt->close();
    }
}
```

Usage:

1. Used by AWT to manage themes.



Methods:

- `public function getThemes()`: Returns all themes.
- `public function getActiveTheme(): array`: Returns and sets currently active theme.
- `public function loadTheme() : string`: Loads active theme.
- `public function loadCSS(string $path): string`: Returns `<link>` with path to css file.
- `public function getAssetLink(string $path) : string `: Returns a link to the asset from the base of the theme.
- `public function loadThemePage(string $name): string`: Loads built-in theme page.
- `public function checkForCustomizedPage(string $name): bool`: Checks if built-in page has been modified.
- `public function getAllCustomizedPages(int $id)`: Returns the list of all modified theme pages.
- `public function revertChanges(int $id)`: Reverts modified pages to their original state.
- `public function uploadCustomPage(string $name, string $content)`: Saves modified theme page.
- `public function enableTheme(int $id, profiler $profiler)`: Enables theme.



































