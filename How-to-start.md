The project is ready just for import into Android Studio, but you need to configure a few things.

First of all you need to create an account, if not own yet, and get the application Token/Secret for you application. For create an account follow links: 
- Test Server: https://vitacloud.medisanaspace.com/signup (Check the developer checkbox during registration)
- Production server: https://cloud.vitadock.com/signup

To get development rights in the production server please send a mail (using your email address you have used for registration) to cloud@vitadock.com with a short description and/or URL of your project.

Once cleared your account will have new options, in settings/application you can create a new application or manage your existing apps. Confirm and Token/Secret pair will show, currently it is only displayed once.

Note that you need to replace CALL_BACK_URL value in ConstantsStorage with your app`s Callback URI. Also you need to change that in the AndroidManifest. You can see this value in your account, setting/applications, manage own applications, show application(binocular icon).

Finally you need to setup new rights for you application. Please note that you have to create one Access Right for each module you want to access.

When all is set up you are ready to use the _Application Token and Application Secret in your application to request permission to access a VitaDock Online User's data.



 



