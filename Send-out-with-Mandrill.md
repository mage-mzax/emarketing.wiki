# Send out with Mandrill (v0.4.3)

You need an [Mandrill](http://mandrill.com/) account first.

In your configuration *(Magento Admin Panel -> System -> Configuration | eMarketing)* under the section *Email* you can choose Mandrill as a transporter. You will be asked for your username and an API-Key. The extension will try to connect to your system via SMTP.

You can step an optional [subaccount id](https://mandrill.zendesk.com/hc/en-us/articles/205582117-Using-SMTP-Headers-to-customize-your-messages#specify-the-subaccount-for-sending-the-message) as well if required.

You can also define [default tags](https://mandrill.zendesk.com/hc/en-us/articles/205582117-Using-SMTP-Headers-to-customize-your-messages#tag-your-messages) for your setup and/or add your campaign tags.

*Add [Metatags](https://mandrill.zendesk.com/hc/en-us/articles/205582117-Using-SMTP-Headers-to-customize-your-messages#use-custom-metadata)* will also add recipient based information, such as campaign id, recipient id, variation id.

![Mandrill configuration](https://github.com/mage-mzax/emarketing/blob/master/wiki/images/mandrill.png)

If everything works you should get a success message after you have saved your changes.