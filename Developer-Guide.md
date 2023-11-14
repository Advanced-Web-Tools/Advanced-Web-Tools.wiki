# Developer Guide
## 1. Getting Started

Learn the basics of setting up your development environment and contributing to the Advanced Web Tools CMS project.

### 1.1 Standard Installation

Ensure you have the following prerequisites installed:

- PHP (version 8.0 or later)
- MySQL
- Web server (e.g., Apache, Nginx)

Follow these steps to set up a local development environment:

1. Clone the repository to your local machine by running the following command in your terminal:
   ```bash 
   git clone https://github.com/ElStefanos/Advanced-Web-Tools.git
   ```
2. Create MySQL database

3. Go to `awt-src\classes\database\databaseConfig.class.php`

4. Replace following lines with your database info *Key can be randomly generated using [this](https://www.random.org/strings/?num=1&len=32&digits=on&upperalpha=on&loweralpha=on&unique=on&format=html&rnd=new) site or write whatever you want that is at least 15 character long.*
  ```php
    private static string $hostname = "";
    private static string $database = "";
    private static string $username = "";
    private static string $password = "";
    private static string $key = "";
  ```

5. To import tables you can download [latest release from our GitHub repository](https://github.com/ElStefanos/Advanced-Web-Tools/releases/tag/latest). Then use `database-awt.sql` file.

## 2. Understanding the Codebase

Explore the structure and components of the Advanced Web Tools CMS codebase.

- **2.1 Project Structure**
  - The codebase is organized into several key directories:
    - `awt-admin` Contains the dashboard-related files.
    - `awt-src`: Houses essential files, including classes, jobs, functions, and dependencies.
    - `awt-content`: Stores plugins and themes.
    - `awt-data`: Manages uploads, cached pages, and temporary data.

## 3. Contributing to the Project

Become a contributor and enhance Advanced Web Tools CMS.

- **3.1 Forking the Repository**

- **3.2 Creating Feature Branches**
  - It is advised to name feature branch using your name and feature/issue number ex. Peter#1234

- **3.3 Submitting Pull Requests**
  - Make a clear description of what was changed.

## 4. Extending Functionality with Plugins

Learn how to create and integrate plugins to extend the functionality of Advanced Web Tools CMS.

- **4.1 Plugin Development Basics**
  - Each plugin is made of 2 crucial files: `plugin.xml` and `plugin.main.php`.
    - `plugin.main.php`: Handles plugin behavior this file is loaded when plugins are loading. Example of `plugin.main.php`:

      ```php
      $name = "awtDashboardWidgets";
      $version = "0.0.1";

      $src = PLUGINS.$name.DIRECTORY_SEPARATOR.'src'.DIRECTORY_SEPARATOR;
      $dependenciesPath = $src.'awtWidgets.class.php';

      addDependencie('high', $name, $dependenciesPath, $version);
      ```

    - `plugin.xml`: Stores info about your plugin like: Icon, Name, Description, Database access and which files need database access. Example of `plugin.xml`:
      ```xml

      <?xml version="1.0"?>
      <plugin>
         <name>awtDashboardWidgets</name>
         <version>0.0.1</version>
         <description>This is a widget pack for awt dashboard</description>
         <icon>widgets.svg</icon>
         <requiresAuthorization>true</requiresAuthorization>
         <authorizationFile>src.SPRT.awtWidgets.class.php</authorizationFile>
       </plugin>
      ```

  - Plugins can be separated into few categories:
    - `Engine`: Performs certain task at the beginning of page loading or at the end of it. Can also be used to modify certain behaviors ex. prompt a visitor to login before he sees a page.
    - `Dependency`: A plugin that is crucial for the functionality of other plugins. Organized in 3 categories `high`, `medium`, `low`. The more important it is, it's category is higher. Higher plugins have highest load priority.
    - `Block`: Plugin whose sole purpose is to create elements for page editor.
    - `Widgets`: Used to display dynamic content on page.
    - `Dashboard Widgets`: Used to display content on dashboard's home page.
    - **All of these categories can be combined into a single `plugin.main.php` file.**

- **4.2 Plugin Hooks and Events**

  - Plugins communicate via POST requests to api.php. If plugin wants to be accessible to other plugins it's class can extend into API class. Then override API method. Example of `plugin.class.php`:

  ```php
  class Plugin extends api {
      public function __construct() {   
         parent::__construct();
         //Do something
      }

      public function Api() {
          parent::Api();
          //Do something
      }
  }
  ```

  - To register your plugin with API, in `plugin.main.php`:

  ```php
  addToApiExecution("plugin", $class = new Plugin);
  ```
- **4.3 Plugin development**
  - If you want to develop plugins you can refer to [this documentation](../Plugin-Development).

## 5. Theming

Customize the look and feel of Advanced Web Tools CMS by creating or modifying themes.

- **5.1 Theme Development Basics**
  - Each theme is made of 4 **crucial** files: `theme.php`, `theme.xml`, `settings.xml`, `settings.php`.
  - `theme.php`: This file is responsible for theme behavior. It glues together all other files.
  - `theme.xml`: Provides information about your theme.
  - `settings.xml`: This file can be empty but it's important for theme customization. It doesn't have a standard how it should be written since everything is handled by `settings.php` which is provided by theme. So everything is up to you.

## 6. Testing

Ensure the stability and reliability of Advanced Web Tools CMS with extensive testing of your instance.


