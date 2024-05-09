## Prerequisites

1. A web server (Apache or NGINX)
2. A database (MySQL, MariaDB etc..)
3. Internet connection (I feel stupid for mentioning this....) 

If you don't have anything from above (besides Internet). Refer to one of the guides below on how to quickly setup your LAMP stack:

**Linux**:  [https://www.digitalocean.com/community/tutorials/how-to-install-lamp-stack-on-ubuntu](https://www.digitalocean.com/community/tutorials/how-to-install-lamp-stack-on-ubuntu)

**Windows**: [https://www.ionos.com/digitalguide/server/tools/xampp-tutorial-create-your-own-local-test-server/](https://www.ionos.com/digitalguide/server/tools/xampp-tutorial-create-your-own-local-test-server/)

<br>

> **⚠️ Warning!** <br>These instructional materials are designed to provide fundamental guidance. For individuals seeking to establish a website with robust security measures, we strongly advocate procuring professional hosting services. These services typically offer comprehensive support and infrastructure tailored to safeguarding online assets effectively.

<br>

## Instructions

1. **Download**:  Obtain the latest release from our [GitHub repository](https://github.com/ElStefanos/Advanced-Web-Tools/releases/latest).

2. **Database**:  Make sure there is at least one empty database present (if you are unsure how to create one, contact your hosting provider or refer to this documentation if you are self hosting).

3. **Extract**: Unzip the downloaded file to your desired location on your server.

4. **Drag and Drop**: Simply move the CMS files into your web server's root directory.

5. **Setup**: Navigate to your website's URL, and the installation wizard will guide you through the setup process.


## Linux permissions

If installation is failing make sure that your directory has `644` permissions.

`sudo chmod -R 644 <directory_name>/`

If there are still problems with permissions make sure owner and group of directory is www-data (Apache and NGINX) or equivalent.

`sudo chown -R www-data:www-data <directory_name>`
 

That's it! You're now ready to experience the power and flexibility of Advanced Web Tools CMS.




