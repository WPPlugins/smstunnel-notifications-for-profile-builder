=== SMSTunnel Notifications for Profile Builder ===
Contributors: narcisbodea, nicunarcisbodea
Tags: sms, profile builder, user registration, registration form, notifications
Requires at least: 6.2
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 1.0.0
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Text Profile Builder users when they register or their account is active, and yourself when someone registers. App on Google Play.

== Description ==

**[Get the SMSTunnel app on Google Play](https://play.google.com/store/apps/details?id=io.smstunnel.app)**

SMSTunnel Notifications for Profile Builder is an add-on for the Profile Builder plugin. It texts your members when they register, when their account is active and when their password is changed, and texts you when someone registers, using your own Android phone and your own SIM card, through the SMSTunnel service.

The texts are sent from your own Android phone and number. You link the phone to your site by QR code in the main SMSTunnel plugin, and you can remove that connection anytime from the SMSTunnel app.

**End-to-end encryption.** Turn it on in the SMSTunnel plugin and these texts are encrypted for your phone before they leave WordPress, so only your phone can read the words. After your phone sends it, a text travels over the mobile network like any other SMS.

This is a third-party integration built by SMSTunnel.io. It is not affiliated with, endorsed by, or sponsored by Profile Builder or its trademark owner.

**Texts to the member** (each one off until you turn it on, each with its own message):

* Registered: someone registered on a Profile Builder form and the account exists at once
* Confirm the e-mail address: someone registered while "Email Confirmation" is on, and has to open the link in Profile Builder's e-mail
* Account active: the e-mail address was confirmed, by the member or by you
* Password changed: the password was changed on Profile Builder's recover-password or edit-profile form

**A text to you**, on each of your own numbers that you list: a new member registered.

Every text goes to one member about their own account, or to your own numbers. There is no way to send one message to many members.

You choose the Profile Builder field that holds the member's mobile number. Members without a number that can be texted are skipped, and the settings screen lists the last texts with the reason when one was not sent.

**Placeholders:** {first_name}, {display_name}, {site_name}, {login_url} in texts to members; {display_name}, {username}, {email}, {site_name}, {edit_url} in texts to you.

**Requirements:**

* WordPress 6.2 or higher
* PHP 7.4 or higher
* Profile Builder 4.0 or higher (the free version is enough)
* SMSTunnel plugin (for sending SMS)

== Installation ==

1. Install and activate the SMSTunnel plugin, install the SMSTunnel app on your Android phone from Google Play (https://play.google.com/store/apps/details?id=io.smstunnel.app), and pair the phone.
2. Install and activate Profile Builder. In Profile Builder, add a field of type "Input" for the mobile number to your registration form, if it has none yet, and to the edit-profile form if members should be able to change it.
3. Upload the plugin files to the `/wp-content/plugins/smstunnel-notifications-for-profile-builder` directory, or install the plugin through the WordPress plugins screen directly, and activate it.
4. Go to SMSTunnel > SMS for Profile Builder, choose the phone field and turn on the texts you want.

== Frequently Asked Questions ==

= Do I need the SMSTunnel plugin? =

Yes. This add-on sends messages through the main SMSTunnel plugin, which handles the connection to your paired phone. Nothing is sent until the SMSTunnel plugin is linked to your phone.

= Do I need a paid version of Profile Builder? =

No. The texts use the registration, e-mail confirmation, edit-profile and recover-password forms of the free version, and a plain "Input" field for the number.

= Which phone numbers get a text? =

Numbers written with their country code, starting with + or 00, such as +40712345678. Profile Builder saves a text field as the member types it, and a number written without the country code does not say which country it belongs to, so it is skipped rather than guessed. Ask for that format in the field's title or description. Premium-rate numbers are always skipped.

= Which registrations count? =

Registrations made on a Profile Builder registration form. Users you add in wp-admin, and users who register on WordPress's own form or on another plugin's form, do not trigger the texts. You get no "New member" text for members you add on the form, or confirm, while logged in as an administrator.

= Can the text replace the confirmation e-mail? =

No. The confirmation link proves that the e-mail address is the member's own, so it is sent only by e-mail. The text reminds the member to open it, and never contains the link.

= Does it work with Admin Approval? =

Admin Approval belongs to the paid versions of Profile Builder. The "Registered" and "Account active" texts are not sent to a member who still waits for approval, and there is no text for the approval itself. Your own "New member" text is sent as usual.

= Is there a text when the password is changed somewhere else? =

Only changes made on Profile Builder's own recover-password and edit-profile forms give a text, not the ones made on WordPress's own screens. The text never contains the password.

= Can a member get the same text twice? =

A registration is texted once. Each password change is a new change and gets its own text, at most 3 in 24 hours. Each text also carries a key that the SMSTunnel service uses to send it only once, even if WordPress repeats the request. A text that cannot be sent is not tried again.

= What happens when I confirm many sign-ups at once? =

When more than 10 sign-ups are confirmed in one go on Users > Email Confirmation, none of those members gets a text, and the list of last texts says so. This keeps one click, or an import, from sending many texts by accident. Confirm a few at a time for them to get their texts, or change the number (see "Can I change these safeguards?").

= Can someone use the forms to text strangers? =

Texts caused by visitors and members have safeguards: a number gets texts for only one member in 24 hours, and at most 20 members an hour are texted after registrations, and 20 after password changes. Names are cleaned before they go into a text: a link or a phone number typed as a name is not passed on. You can also add a reCAPTCHA or Turnstile field to the registration form in Profile Builder.

= Can I change these safeguards? =

Yes. They only keep texts from going out by accident or through a visitor's doing, and each is a number you can change with a filter; 0 turns it off.

* `smstunnel_pbn_members_at_once` (10): how many sign-ups can be confirmed in one go and still get their texts
* `smstunnel_pbn_members_per_number` (1): members one phone number gets texts for in 24 hours
* `smstunnel_pbn_password_texts_per_day` (3): password texts a member gets in 24 hours for changes the member makes
* `smstunnel_pbn_visitor_members_per_hour` (20): members texted per hour after registrations, and as many after password changes

For example, in a small plugin of your own: `add_filter( 'smstunnel_pbn_members_at_once', function () { return 50; } );`

There is no limit on how many of your own numbers get the "New member" text. The list of last texts keeps 30 entries, and the filter `smstunnel_pbn_log_size` changes that.

= Does it work with the SMSTunnel E-mail texts? =

Yes, they are separate. If you made an E-mail texts rule that covers the e-mail Profile Builder sends the administrator about a new member, and you also turn on the text to you here, a registration gives you both texts; turn one of them off if you want only one.

= What does the add-on keep? =

Your settings, a list of the last texts, 30 unless you change that (when, which member, the number shortened, and the outcome; never the words), and, on each member's account, how many texts of each kind were handed to SMSTunnel. For texts caused by visitors and members, the numbers and e-mail addresses of the last 24 hours are kept as keyed hashes, to apply the safeguards above. Uninstalling the add-on removes all of it.

== External Services ==

This plugin relies on the SMSTunnel service to deliver SMS notifications. When a text is due, the main SMSTunnel plugin sends the request to the SMSTunnel API with your SMSTunnel API key, and the service forwards the text to your own paired Android device for delivery.

This service is provided by SMSTunnel.io (NARBOWEB SRL):

* **Service**: SMSTunnel.io (NARBOWEB SRL)
* **Service URL**: https://smstunnel.io
* **When data is sent**: Only when someone registers on a Profile Builder form, a sign-up is confirmed, or a password is changed on a Profile Builder form, and you have turned on the text for that moment.
* **Data sent**: The recipient phone number, the SMS message content (with the member details you include in the message), and a request key made of a hash of your site address and either the member's user ID and a counter or a hash that stands for the sign-up, so the service sends each text only once.
* **Privacy Policy**: https://smstunnel.io/privacy
* **Terms of Service**: https://smstunnel.io/terms

This plugin is a third-party integration and is not affiliated with, endorsed by, or sponsored by Profile Builder or its trademark owner. "Profile Builder" is a name of its owner.

== Changelog ==

= 1.0.0 =
* Initial release
