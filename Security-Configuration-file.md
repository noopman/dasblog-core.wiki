The siteSecurity.config file resides in your {webroot}/config/  directory and has the following format

`<?xml version="1.0" encoding="utf-8"?>`

`<SiteSecurityConfig xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">`

  `<Users>`

    `<User>`

      `<Name>myaccount</Name>`

      `<Password>a/somewhat$better!password</Password>`

      `<Role>admin</Role>`

      `<Ask>true</Ask>`

    `</User>`

  `</Users>`

`</SiteSecurityConfig>`

Users are defined inside <User> tags where you can set the user's <Name/> and <Password/>. Note that that role should be set to "admin" for now, contributor role may be expanded in the future.

To update any user login as an admin and navigate to the /users page.