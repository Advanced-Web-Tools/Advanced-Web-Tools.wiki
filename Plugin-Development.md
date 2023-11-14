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

- Now we need to create `plugin.xml`, `plugin.main.php` and `data\icons` directory.

  ```bash
  touch plugin.xml
  touch plugin.main.php
  mkdir data
  mkdir data/icons
  ```

- In order to tell Installer more about plugin, you need to write some info into the `plugin.xml`.
- Use whatever IDE you'd like for that. Content of the `plugin.xml` should look like this:

  ```xml
  <?xml version="1.0"?>
  <plugin>
    <name>Plugin</name>
    <version>0.0.1</version>
    <description>Plugin Tutorial </description>
    <icon>null</icon>
  </plugin>
  ```
- Modify the values such as `name` , `version`, `description` and `icon` to your liking.
- In order to set the icon for the plugin you need to have icon placed in `data\icons`. Then replace `<icon>` in `plugin.xml` with the name of your icon. Ex. `icon.svg`.

- Now we need to modify `plugin.main.php`.









