# ArabyBot WhatsApp for Odoo

Sends your invoices, payment reminders, quotations, confirmed orders and deliveries on WhatsApp, from your company's own official number, in Arabic, French or English. It needs only **Odoo Community**, where there is no WhatsApp app, versions **17, 18, 19 and 20**: each version has its own branch.

[العربية](#بالعربية) · [Français](#en-français)

| When | What the customer gets |
| --- | --- |
| You confirm an invoice | The invoice's number, total and due date, with its PDF |
| Days before the due date | A reminder with what is left to pay, only if it is not paid |
| Days after the due date | A second reminder, on the days you choose |
| The invoice is paid | A line saying the payment arrived |
| A quotation is marked as sent | Its number, total and last day, with its PDF |
| A quotation becomes a sales order | The order is confirmed, with its PDF |
| The warehouse validates a delivery | The order has left |

Every message is off until you turn it on. There is also a **WhatsApp** button on invoices, quotations, orders and deliveries, which shows the message before it leaves.

![The WhatsApp button on an invoice shows the message before it leaves](docs/send-en.png)

![Which messages your customers get, and the template of each](docs/messages-en.png)

## The three modules

| Module | What it adds | Needs |
| --- | --- | --- |
| `arabybot_whatsapp` | Invoices, reminders and receipts, the settings and the log | Invoicing (`account`) |
| `arabybot_whatsapp_sale` | Quotations and orders. Installs itself when Sales is there | `sale` |
| `arabybot_whatsapp_stock` | Deliveries. Installs itself when Inventory is there | `stock` |

## What you need

- Odoo 17, 18, 19 or 20 on your own server, Odoo.sh or with a hosting company that lets you add modules. **Odoo Online does not take modules**: there, use [the way through n8n](https://arabybot.com/integrations/odoo?lang=en#faq).
- An [ArabyBot](https://arabybot.com/?lang=en) account with an official WhatsApp number, on a plan with Developer tools. [Plans and prices](https://arabybot.com/pricing?lang=en).
- Templates approved by Meta. The texts are ready inside the module in the three languages: copy, paste, submit.
- For the PDF: an Odoo that opens over https from the internet, because WhatsApp fetches the file itself.

Meta charges for template messages by the customer's country. The modules are free.

## Install

1. Download the branch of your version: [20.0](https://github.com/arabybot/odoo-whatsapp/archive/refs/heads/20.0.zip), [19.0](https://github.com/arabybot/odoo-whatsapp/archive/refs/heads/19.0.zip), [18.0](https://github.com/arabybot/odoo-whatsapp/archive/refs/heads/18.0.zip) or [17.0](https://github.com/arabybot/odoo-whatsapp/archive/refs/heads/17.0.zip). Or `git clone -b 18.0 https://github.com/arabybot/odoo-whatsapp`.
2. Put the three `arabybot_whatsapp…` folders in one of the folders of your `addons_path`, and restart Odoo.
3. Turn on developer mode, open **Apps**, choose **Update Apps List**, look for `arabybot` and install **WhatsApp Invoices**.
4. In ArabyBot, open **Developer tools** and make a send key. In Odoo, open **WhatsApp → Settings**, paste it and save. The page answers with your number.
5. Open **WhatsApp → What Customers Are Told**. Under each message there is a ready text: make that template in ArabyBot with the name written there, and press **Refresh the templates** when Meta has approved it. A template with the suggested name is chosen by itself.
6. Press **WhatsApp** on an invoice of a customer who has your own number. When it looks right, turn on the messages you want.

The same steps with answers to common questions: [arabybot.com/integrations/odoo](https://arabybot.com/integrations/odoo?lang=en).

## How it behaves

- **It never holds up Odoo.** Confirming an invoice only puts a message in a queue. It leaves from a scheduled action, after your work has been saved.
- **Never twice.** Each document gets each message once, and every message has one reference here and at ArabyBot. If the answer to a message was lost, it is marked "May have arrived" and is not sent again by itself.
- **It checks again before sending.** An invoice that was paid, cancelled or set back to draft while its message waited gets no reminder. Credit notes and vendor bills never do.
- **Old documents stay quiet.** Invoices and orders dated more than three days ago, as when you bring data in from another program, send nothing.
- **Only at decent hours.** New invoices, quotations and reminders wait for 9 to 21 in your time zone, or the hours you set.
- **Your customer's language**, from the contact's language: Arabic, French or English.
- **The right phone.** The contact's own number first, then the company's. Local numbers get the code of the contact's country.
- **Only those who agreed**, if you want: one tick in the settings, and nobody without a tick of consent on their contact is written to. Numbers in Odoo's phone blacklist never are.
- **Several companies.** Each company has its own key, number, hours and messages.
- **A record.** Each message is in **WhatsApp → Messages**, and in the chatter of the document.

## Your own values

Each place of a template is filled with a value you choose: customer, number, total, what is left, due date, salesperson, link and more. For anything else choose **Another field** and write its path, for example `partner_id.city` or `invoice_payment_term_id.name`.

## What leaves your server

The customer's number, the values you put in the template, and the link of the PDF: the same customer portal link Odoo puts in its own emails, which anyone who has the message can open. The send key is kept in Odoo's database, and only administrators can read it. No other data is read or sent, and there is no tracking.

## Limits

- It sends; it does not receive. Customers' answers reach your ArabyBot inbox, where your team or an AI agent answers them.
- Templates with a picture, a video or a changing button are not listed.
- Tested on the Community edition. The modules use only Invoicing, Sales and Inventory, which Enterprise has too, but we have not run them on Enterprise, nor beside its own WhatsApp app.

## Tests

The [workflow](.github/workflows/tests.yml) installs the modules in the official Odoo image of the branch with PostgreSQL and runs their tests: real invoices, payments, quotations, orders and deliveries, with a stand-in for the service.

## بالعربية

ثلاث وحدات لنظام أودو، تكفيها النسخة المجانية Community، للإصدارات 17 و18 و19 و20. ترسل الفاتورة على واتساب ومعها ملف PDF لحظة اعتمادها، وتذكّر العميل قبل موعد السداد وبعده، وتخبره حين تصل دفعته. وترسل كذلك عروض الأسعار وتأكيد الطلبات وخروج البضاعة من المخزن، من رقم شركتك الرسمي، بالعربية أو الفرنسية أو الإنجليزية حسب لغة العميل.

نصوص القوالب جاهزة داخل أودو باللغات الثلاث. كل رسالة متوقفة حتى تشغّلها أنت، والتذكير يتوقف وحده عند السداد، ولا تصل الرسالة مرتين. وفي الفاتورة والعرض والطلب وإذن التسليم زر «واتساب» يعرض الرسالة قبل خروجها.

![زر واتساب في فاتورة أودو يعرض الرسالة قبل إرسالها](docs/send-ar.png)

**التثبيت:** حمّل فرع إصدارك ([20.0](https://github.com/arabybot/odoo-whatsapp/archive/refs/heads/20.0.zip)، [19.0](https://github.com/arabybot/odoo-whatsapp/archive/refs/heads/19.0.zip)، [18.0](https://github.com/arabybot/odoo-whatsapp/archive/refs/heads/18.0.zip)، [17.0](https://github.com/arabybot/odoo-whatsapp/archive/refs/heads/17.0.zip))، وضع المجلدات الثلاثة في مسار الوحدات عندك، وأعد تشغيل أودو، ثم حدّث قائمة التطبيقات وثبّت WhatsApp Invoices. بعدها الصق مفتاح الإرسال في «واتساب ← الإعدادات». وأودو أونلاين لا يقبل وحدات خارجية.

الشرح خطوة بخطوة: [arabybot.com/integrations/odoo](https://arabybot.com/integrations/odoo).

## En français

Trois modules pour Odoo, versions 17, 18, 19 et 20 : l'édition Community suffit. Ils envoient la facture sur WhatsApp, avec son PDF, dès sa confirmation, relancent le client avant et après l'échéance, et le préviennent quand son paiement est arrivé. Ils envoient aussi les devis, les commandes confirmées et les départs de l'entrepôt, depuis le numéro officiel de votre société, en français, en arabe ou en anglais selon la langue du client.

Les textes des modèles sont prêts dans Odoo, dans les trois langues. Chaque message est désactivé tant que vous ne l'activez pas, les relances s'arrêtent d'elles-mêmes au paiement, et aucun message ne part deux fois. Un bouton WhatsApp sur la facture, le devis, la commande et le bon de livraison montre le message avant son départ.

![Le bouton WhatsApp sur une facture montre le message avant son envoi](docs/send-fr.png)

**Installation :** téléchargez la branche de votre version, placez les trois dossiers dans votre `addons_path`, redémarrez Odoo, mettez à jour la liste des applications et installez « WhatsApp Invoices ». Collez ensuite votre clé d'envoi dans WhatsApp → Paramètres. Odoo Online n'accepte pas les modules externes.

Le guide pas à pas : [arabybot.com/integrations/odoo](https://arabybot.com/integrations/odoo?lang=fr).

## License

LGPL-3, like Odoo Community. Made by [ArabyBot](https://arabybot.com/?lang=en). Questions: support@arabybot.com or an issue here. Odoo is a trademark of Odoo S.A.; ArabyBot is not affiliated with it.
