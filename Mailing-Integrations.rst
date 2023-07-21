Mautic
------

Mautic is an open-source alternative to Mailchimp.

The aim of this package is to render a given Mautic Form on a Wagtail
page, and send the submitted data to Mautic. Other Mautic
functionalities might be added later as need arises.

For package developer guide visit `Wagtail Mautic Developer
Guide <https://github.com/wmo-raf/wagtailmautic>`__

Settings
~~~~~~~~

``NOTE``: This instructions assume you have knowledge of setting up
Wagtail and configuring Mautic, as we don’t cover the specifics.

Mautic Settings will be added to the Wagtail Admin Menu as below

.. figure:: images/mautic/locate_mautic_settings.png
   :alt: Navigation in Wagtail admin

   Navigation in Wagtail admin

Add in the URL for your Mautic instance (including the https://) to the
Mautic Url field.

.. figure:: images/mautic/base_url.png
   :alt: Set Mautic Base Url

   Set Mautic Base Url

You can use two methods for authentication:

-  OAuth2 that requires client id and client secret from Mautic
-  Basic Authentication that needs username and password. To use Basic
   Auth, you must enable this on Mautic Configuration

OAth2
^^^^^

.. figure:: images/mautic/oauth.png
   :alt: OAuth2

   OAuth2

Basic
^^^^^

.. figure:: images/mautic/basic.png
   :alt: Basic

   Basic

Usage
~~~~~

To create a subscription page based on mautic integration, navigate to
``Pages`` on the left side panel, select Pages and click on add a child
page to the home page by hovering over the homepage.

.. figure:: images/mautic/mautic_navigate.png
   :alt: Add child Page

   Add child Page

.. figure:: images/mautic/add_child_page.png
   :alt: Add child Page

   Add child Page

Select ``Mautic mailing list subsrciption page`` from the list. Note
that, if this page was already created then this option will not appear
as only one instance of this page is allowed.

.. figure:: images/mautic/add_mautic_page.png
   :alt: Add mautic Page

   Add mautic Page

Fill in the form with necessary input. Example below. The Mautic form ID
is retrieved from the subscription form created on Mautic’s software.
Refer to `Mautic User Guide <https://docs.mautic.org/en>`__

.. figure:: images/mautic/mautic_page.png
   :alt: Mautic Page

   Mautic Page

Once the page is published, this page will render all fields created in
Mautic.

Mailchimp
---------

In progress …
