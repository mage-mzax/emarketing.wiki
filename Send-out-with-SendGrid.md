# Send out with SendGrid (v0.3.1)

You need an [SendGrid](https://sendgrid.com/) account first.

In your configuration *(Magento Admin Panel -> System -> Configuration | eMarketing)* under the section *Email* you can choose SendGrid as a transporter. You will be asked for your username and password. The extension will try to connect to your system via SMTP.

You can also define [Categories](https://sendgrid.com/docs/User_Guide/Statistics/categories.html) for your setup and/or add your campaign tags as categories.

*Add unique arguments* will also add recipient based information, such as campaign id, recipient id, variation id.

![SendGrid configuration](https://github.com/mage-mzax/emarketing/blob/fa49f9a821e06a468e3b0957736d084a76f76083/wiki/images/sendgrid.png)

If everything works you should get a success message after you have saved your changes.