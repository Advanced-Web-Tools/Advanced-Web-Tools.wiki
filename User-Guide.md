# User Guide

Firstly you need to access your dashboard by going to `yourdomain/awt-admin`.


## 1. Creating a New Page

Learn how to create new pages for your website with Advanced Web Tools CMS.

- **1.1 Creating Basic Pages**
  - Go to `Pages` tab on your navigation panel.
  - You should see something like this:    
    ![image](https://github.com/ElStefanos/Advanced-Web-Tools/assets/46761434/fb099ae0-f9ea-4ec7-87c6-35dac2b76b1f)
  - At the top type-in page name: <br>
    ![image](https://github.com/ElStefanos/Advanced-Web-Tools/assets/46761434/88115225-110f-45dc-a09f-d86e96df08fe)
  - Click create.
    ![image](https://github.com/ElStefanos/Advanced-Web-Tools/assets/46761434/bfcfb9fe-6740-48cb-840b-b783087a2bb9)
  - A new page should appear.
  - On the left you have action buttons: 
    - `Edit` enters page editor
    - `Visit` visits the page if page status is live. If page status is preview press preview to view the page.
- **1.2 Page Editor**
  - Press `Edit` action button of desired page to enter edit mode.
  - You should see something like this:
    ![image](https://github.com/ElStefanos/Advanced-Web-Tools/assets/46761434/15422438-f719-4c30-aa6b-b97d973b9358)
    - At the top are saving options:
      - `Publish` to save page as live page.
      - `Preview` to save it as preview page. This way it can only be seen with specific URL. Or from dashboard.
  - To add new content you need to expand some block groups. In our example we have one block group. <br>
    ![image](https://github.com/ElStefanos/Advanced-Web-Tools/assets/46761434/9605013b-2216-4735-a372-254523324fea)
  - To add a new block simply click on options that appeared.
    ![image](https://github.com/ElStefanos/Advanced-Web-Tools/assets/46761434/434d24ab-d948-416f-8c6a-de3a99a4b9a5)
  - By clicking on a block that has been created, in our example title. Block options will appear bellow block groups.
  - You can customize your blocks using these options.
  
- **1.3 Dynamic Content Pages**
  - All pages can be dynamic by using dynamic blocks, or widgets.

## 2. Installing Themes

Discover how to change the look and feel of your website by installing different themes. For now we don't provide a built-in marketplace to search for them.
- **2.1 Download your theme**

- **2.2 Theme Installation**
  - Go to dashboard and click on `Themes` navigation item. You will see this page:
  ![image](https://github.com/ElStefanos/Advanced-Web-Tools/assets/46761434/84ab8e80-a274-4196-a420-2e28421af4de)
  - To add new theme click `Add New Theme` button. A pop up will appear.
  ![image](https://github.com/ElStefanos/Advanced-Web-Tools/assets/46761434/ae0aebad-e09d-452f-baff-d2dad3753fad)
  - Click the green button. File explorer will appear, locate your theme zip file.
  - Select the zip file.
  - After selecting the zip file a new window will appear.
  ![image](https://github.com/ElStefanos/Advanced-Web-Tools/assets/46761434/7e9b0a19-ffb5-4c96-8675-01d6cd28a131)
  - If you want to install click install, otherwise click cancel.
  - **Installer will inform you and it will not allow you to install new theme if the theme is broken.**
  
## 3. Changing Themes

- Go to the `Themes` page on your dashboard.

- **3.1 Switching Themes**
  - If you have more than 1 theme you can change it, by simply checking the selected box. <br>
    ![image](https://github.com/ElStefanos/Advanced-Web-Tools/assets/46761434/0550b55a-eae0-4caa-b2f0-78be1af6a7dd)


## 4. Installing Plugins and Enabling Them

Enhance the functionality of your website by installing and enabling plugins. For now we don't provide a built-in marketplace to search for them.

- **4.1 Plugin Installation**
  - Download your desired plugin.
  - Go to dashboard and click on `Plugins` navigation item. You will see this page:
    ![image](https://github.com/ElStefanos/Advanced-Web-Tools/assets/46761434/31598e97-b33a-4442-90cb-a77a11ca3382)
  - Click on add new plugin.
  - A pop up will appear.
  ![image](https://github.com/ElStefanos/Advanced-Web-Tools/assets/46761434/c62f0c36-c124-4113-859f-2f252d627b5c)
  - Click on the green button to open file explorer.
  - Locate the zip file you downloaded and select it.
  - A new window will appear.
  ![image](https://github.com/ElStefanos/Advanced-Web-Tools/assets/46761434/a12d5a8e-6f8c-4507-9e01-02b74d4068c1)
  - To install click install, otherwise click cancel.


- **4.2 Enabling and Configuring Plugins**
  - Go to the `Plugins` page on your dashboard.
  - Each plugin has 2 or 3 options.
    ![image](https://github.com/ElStefanos/Advanced-Web-Tools/assets/46761434/7577fe5f-e496-44cc-b85e-e773271a535b)
  - Options:
    - `Enable`: enables the plugin.
    - `Disable`: disables the plugin.
    - `Allow Database Access`: if the plugin needs to access the database this option will appear. *You can't enable the plugin if database access is required*.
    - `Disallow Database Access`: if the plugin already has database access, this option will revoke it.
    - `Uninstall`: removes the plugin.

## 5. Creating New Accounts

Manage user accounts for your website.

- Go to dashboard and click on `Accounts` navigation item. You will see this page:
![image](https://github.com/ElStefanos/Advanced-Web-Tools/assets/46761434/7c418336-57a0-4f73-bbbe-ef77a290ba46)

- **5.1 User Registration**
  - To create a new user fill out the form `Create new account`.
  - All fields are required and it will give you a feedback on what parameters are missing.
  - Each account can have it's access level:
    - `Admin`: has full access to AWT features and functions, this is the only account type that can delete pages or other accounts. (Permission level: 0)
    - `Moderator`: has access to page editing, media content, and account creation for accounts with lower or equal authorization. (Permission level: 1)
    - `Author`: has access to page editing and media control. (Permission level: 2)

-**5.2 User Removal**
  - Only `Admin` can delete other accounts. To delete a account simply click on `Delete` button. In `Account List` section.

## 6. Settings

Customize and configure various settings for your Advanced Web Tools CMS.

- Go to dashboard and click on `Plugins` navigation item. You will see this page:
![image](https://github.com/ElStefanos/Advanced-Web-Tools/assets/46761434/50ac98f9-581d-48c5-b33b-05644832a73d)

- Change the setting value by changing the value or clicking the toggle button. After that click `Change`, only one setting can be changed at the time.

> ***⚠️ IMPORTANT!!***<br>
> **If for some reason you can't access your website because you made a mistake. You need to manually change setting in the database by going to `yourdomain.com/phpmyadmin`, login and go to `awt_settings` table. You can determine what is broken by referring to this guide.**

- **6.1 General Settings**
  - `Enable page caching`: if your website doesn't have a need to display dynamic content enable this setting.
  - `Page caching time`: determines the maximum age of cached pages in seconds.
  - `Cache in session time`: this determines if settings should be saved as a user session. This only works if `Enable page caching` is true, to entirely disable it set the time to 0.
  - `Enable plugins`: global kill switch to prevent all plugins from being loaded.
  - `Hostname path`: if you don't have virtual hosts set-up and your AWT is in sub-folder of web server directory, replace `/` with your folder name. 

- **6.2 Security Settings**
  - `Whitelist`: when disabled content of your website is visible to everyone. When enabled content of your website is visible only to computers on IP addresses that are written in `Whitelist list`. **Be careful when enabling this. It may restrict you from accessing your website if your IP is not in the `Whitelist list`**.

  - `Whitelist list`: contains the list of IP addresses that are allowed to see the content of website when whitelist is enabled. By default only localhost is allowed to see the website `127.0.0.1 ::1 localhost`. If your website is not self-hosted, and you want to enable `Whitelist` you need to add your own IP address. Each IP is separated by a space "` `". ***Be careful some IP addresses can change! Which will lead to blocking someone that was originally on the list!.***

  - `Enable API`: disables API interactions between plugins on your instance or outside requests. *Disabling this may break some plugins or dynamic blocks*.
  - `API request whitelist`: just like a whitelist this is a list of sources that can access your API. It is recommended to replace a wildcard "`*`" with your domain name. You can also add IP address or foreign domains to the list. Each address is separated by space "` `".

  - `PHP error reporting`: This is meant for developers only. Make sure that it is always set to `0` when in production environment.

- **6.3 Other Settings**
  - Some plugins may create new settings that are applicable to them, or the whole website.

- **6.4 Site Health**
  - This is a simple tool that determines if everything is okay with your website.
  - `Incidents`: these are some really important notifications that will inform you about:
    - **Unauthorized API request** if someone tries to contact your API, and he is not on the `API request whitelist`, this is considered a violation.
    - **Database Access Control**. A plugin that is enabled and tries to access the database without permission. This plugin may break your website or is trying to steal your data.

  - `Notices` these are non critical information about your website, this includes:
    - Changed settings
    - Installed plugins/themes
    - Enabled/Disabled plugins/themes
    - Page editing/creation events
    - Database authorization for plugins

  - You can cycle through Notices and Incidents by clicking the corresponding blue button. 


