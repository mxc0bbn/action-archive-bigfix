# Action Archive for BigFix Platform: Frequently Asked Questions

Answers to common questions about what Action Archive does, how it works with BigFix, and how to run it day to day. If you don't find your question here, you're welcome to open an issue on the project's GitHub repository.

## Contents

1. [Getting Started: Installation and Requirements](#1-getting-started-installation-and-requirements)
2. [What It Archives](#2-what-it-archives)
3. [Connecting to BigFix](#3-connecting-to-bigfix)
4. [Collections](#4-collections)
5. [Cleaning Up the BigFix Console](#5-cleaning-up-the-bigfix-console)
6. [The Audit Agent and Deleted Actions](#6-the-audit-agent-and-deleted-actions)
7. [Users, Roles, and Sign-In](#7-users-roles-and-sign-in)
8. [Certificates and the Web Port](#8-certificates-and-the-web-port)
9. [Email and Notifications](#9-email-and-notifications)
10. [Storage, Backup, and Migration](#10-storage-backup-and-migration)
11. [Upgrades](#11-upgrades)
12. [Privacy, Security, and Licensing](#12-privacy-security-and-licensing)
13. [Troubleshooting](#13-troubleshooting)

---

## 1. Getting Started: Installation and Requirements

### What do I need to install Action Archive?
- **A dedicated Ubuntu server:** 24.04 LTS or 26.04 LTS (amd64), physical or virtual, with root or sudo access.
- **Hardware:** at least 2 vCPU, 4 GB of memory, and 20 GB of free disk space. 4 vCPU and 8 GB are recommended.
- **A BigFix account:** a Master Operator account for collecting actions.
- **Network access:** from the server to the BigFix Root Server on port 52311, and from your users' browsers to the server on port 443 or another port you choose.

The Audit Agent, which runs on the BigFix Root Server, is optional. See [section 6](#6-the-audit-agent-and-deleted-actions).

### How do I install it?
Extract the tarball and run the installer on a clean Ubuntu server. It installs and configures the web server, the database, and the application service. The [Installation Guide](docs/ActionArchive-Installation-Guide.pdf) covers each step.

### Does the server need internet access?
Only during installation and upgrades, to download Ubuntu and Python packages. If your network blocks that, the installer can use a proxy or internal mirrors. Day-to-day operation needs no internet access.

### Can I install it on the BigFix Root Server?
No. Action Archive needs its own Ubuntu server. Keeping it separate also keeps its database work off your BigFix server.

### Can I install it on Red Hat, SUSE, or another Linux distribution?
Not at this time. The installer and the compiled application support Ubuntu 24.04 LTS and 26.04 LTS only. If you need another distribution, open an issue and say which one.

### Which BigFix versions are supported?
Support includes BigFix Platform version 11.0.6.137 and newer.

### Can one Action Archive server collect from several BigFix Root Servers?
No. Each Action Archive server works with one BigFix Root Server. If you have several, install one Action Archive server for each.

---

## 2. What It Archives

### Why archive BigFix actions at all?
Expired and stopped actions build up in BigFix over time and make the Console slower and harder to navigate. Once an action is deleted, the Console no longer shows who issued it, what it ran, or which computers failed. Action Archive keeps that record in its own database, so you can clean up the Console without losing the history.

### Which actions does it collect?
Expired and stopped actions, including Multi-Action Groups and baselines. Open actions are not collected until they expire or someone stops them.

### What is saved with each action?
The name, site, issuer, status, dates, Action Script, and relevance, the member actions of a group or baseline, and the result for every targeted computer. From version 1.7.2 it also saves who stopped the action and when, the date it ends, and the Fixlet, Task, or Baseline it was created from.

### Why do some actions show no stop time, end date, or source?
BigFix reports these details only while an action is still in the BigFix Console. An action that was removed from the Console before version 1.7.2 has none. For the others, the first collection after the upgrade fills them in. An action shows a source only when it was created from a Fixlet, Task, or Baseline that BigFix still has.

### How are Multi-Action Groups and baselines counted?
As one action each, the same as in the BigFix Console. The member actions of a group or baseline are stored with their own results, but from version 1.7.3 they are not counted in **Total Actions** or **Single Actions** on the Dashboard. Their number is shown under **Multi-Action Groups**.

### Where are the member actions of a group or baseline?
Open the group and look under **Member Actions**. To list them beside the other actions, set **Member Actions** to **Shown** in the filters of the Actions tab; they are labelled **Member**. A search by name or ID always finds them. Exports contain what the list shows.

### How do I see how each member action of a group went?
Open the group. The **Member Actions** table shows, for each member, how many computers were targeted and how many completed, failed, are pending a restart, or were not relevant. A failure count is highlighted in red. Click **View** to see each computer. From version 1.7.3 the table no longer shows a status for each member, because a member's status only repeats its group's.

### Why does an Expired action show that it was stopped?
An operator stopped it before its end date. Once the end date passes, BigFix reports the action as Expired but keeps the stop time and the operator, and Action Archive shows both. An action that ran out on its own shows no stop.

### Why does a member action show "Group Stopped"?
BigFix records a stop on the group or baseline, not on its member actions. From version 1.7.3 a member's window shows when its group was stopped and by whom.

### Do the results change after an action is archived?
No. The archive keeps the results as they were when the action was collected. If a computer reports to BigFix later, the archived result stays the same.

### What does "Pending Restart" mean?
The action ran on that computer, but the computer must restart to finish it. Action Archive shows this status when BigFix reports that the action is waiting for a restart, the same as the BigFix Console.

### Some results changed from Pending Restart to Completed after I upgraded to 1.7.1. Why?
Versions 1.4.0 through 1.7.0 kept showing Pending Restart after the computer had restarted, when the action had returned exit code 3010. Version 1.7.1 takes the status only from what BigFix reports and corrected your archive during the upgrade.

### Why was the first collection after upgrading to 1.7.1 so long?
It checked every archived action that is still in the BigFix Console against BigFix once more and updated whatever differed. This happens one time. Later collections take their usual time.

### Why does an action show "N/A" as its site?
The Fixlet the action came from was probably deleted before the action was collected, so BigFix could no longer name its site.

### Why does a computer appear as "Unknown" with a number?
BigFix returned a result for that computer without a name. Action Archive keeps the result and shows the BigFix computer ID instead.

### Can I export the data?
Yes. Action lists and the audit log export to CSV and PDF, and the computer results of one action export to CSV. Exports follow your current filters and include only the actions you are allowed to see. PDF reports hold up to 5,000 rows; CSV files have no limit.

---

## 3. Connecting to BigFix

### Why does it need a Master Operator account?
Only a Master Operator can read all actions and their results across every site. With any other operator, collections are incomplete or return nothing. Create a dedicated account for Action Archive, so its activity is easy to identify and its password can change without affecting a person.

### Can I use a BigFix API token instead of a password?
Yes, with BigFix 11.0.6 or later. Create the token in the BigFix Console under **Tools > Manage Tokens**, then select API Token as the authentication method in Action Archive. The operator who owns the token must still be a Master Operator.

### Does Action Archive change anything in BigFix?
Not by default. It only reads actions and their results. The one change it can make is to delete archived actions from the Console, and only when an administrator uses that feature. See [section 5](#5-cleaning-up-the-bigfix-console).

### Can it run an archived action again?
No. Action Archive never creates or deploys actions. You can read the saved Action Script and relevance, and create a new action from them in the BigFix Console.

### Will collections slow down my BigFix server?
Potentially, yes, while a collection is running. It sends requests to the BigFix REST API, which gives the server extra work. The first collection has the most effect, because later ones read only new actions. To reduce the effect, schedule collections for quiet hours and lower **Parallel Fetches**, the number of actions read at the same time (default 10).

---

## 4. Collections

### How often does it collect?
You choose the number of days between collections and the hours of the day, in the server's time zone. An administrator can also start one at any time with **Run Collection** on the dashboard.

### Why does the first collection take so long?
It reads every expired and stopped action in BigFix, with the result for each computer. The time depends on how many actions you have and how many computers they targeted. Later collections read only new actions and are much faster.

### Can I stop a collection that is running?
Yes. Click **Stop Collection** on the dashboard. The actions already saved are kept, and the next collection continues with the rest.

### What happens if the server restarts during a collection?
Nothing that was saved is lost. The run is marked Cancelled with the reason, and the next collection continues where it stopped.

### What does "Completed with errors" mean?
The collection finished, but some actions could not be read or saved. Open the run in the Collection Log to see which ones and why. The next collection tries them again.

### Why is an action missing from the archive?
Check these causes first:

- The action is still open, or it expired after the last collection.
- It was deleted from BigFix before it was collected. If you use the Audit Agent, look under **Deleted Before Archived**.
- Your account has a scope that hides it. Ask an administrator.
- BigFix could not return it. The Collection Log names every action that could not be read.
- It was removed by pruning. See [section 10](#10-storage-backup-and-migration).

---

## 5. Cleaning Up the BigFix Console

### Can Action Archive delete old actions from the Console for me?
Yes. **BigFix Console Cleanup**, in the collection settings, can delete archived actions after each collection, or all at once when you click a button. Automatic cleanup is off by default.

### Which actions does automatic cleanup delete?
All archived actions that are still in the Console, including those archived before you turned it on. Make a backup of the archive first, and check a few actions to confirm they were archived as you expect.

### Does cleanup also remove them from the archive?
No. The archive keeps the full record. The action then shows a **REMOVED** badge, which means it is no longer in the BigFix Console.

### Why didn't the BigFix database get smaller after a cleanup?
Cleanup marks the actions as deleted in BigFix, which removes them from the Console. The data stays in the BigFix database until BigFix's own cleanup process removes it.

### What does the REMOVED badge mean if I never used cleanup?
Someone deleted the action in BigFix after it was archived. Each collection compares the archive with the Console and marks the actions that are gone.

---

## 6. The Audit Agent and Deleted Actions

### What does the Audit Agent do?
It reports action deletions. If an action is created and deleted between two collections, Action Archive never sees it. The Audit Agent reads the BigFix server audit log and records which action was deleted, when, by whom, and from which IP address. You find these records under **Deleted Before Archived**.

### Do I need it?
No. Collections work without it. Install it if you need a record of actions that were deleted before they could be archived.

### Can it recover the details of a deleted action?
No. The audit log records the deletion, not the action's content. The script, relevance, and computer results are saved only when the action is collected.

### Where does it run, and where do I get it?
It runs as a scheduled task on a Windows BigFix Root Server and needs Python 3.8 or later. Download it from your own Action Archive server under **Administration > System Settings > API Keys**. Part 3 of the [Installation Guide](docs/ActionArchive-Installation-Guide.pdf) covers the setup.

---

## 7. Users, Roles, and Sign-In

### What can each role do?
- **Viewer:** searches, views, and exports archived actions.
- **Auditor:** the same for every action, plus the deleted actions list and a **Logs** tab with the audit log, the collection, application, and server logs, Performance, and Troubleshooting. An auditor cannot change anything.
- **Admin:** everything, including users, settings, collections, and backups.

### Can I limit which actions a user sees?
Yes. Assign scopes to the user by site, by issuer, or both. The user then sees only matching actions, in lists, searches, details, and exports. With both kinds of scope, an action must match one of the sites and one of the issuers. A viewer without scopes sees no actions, so give each viewer at least one. Admins and auditors always see everything.

### Does it support Active Directory or LDAP sign-in?
Not yet. Accounts are created and managed in Action Archive. LDAP support, including Active Directory, is on the roadmap for a future release, but no date is set.

### Is there two-step verification?
Yes. It works with any standard authenticator app, such as Google Authenticator, Microsoft Authenticator, or Authy. Users turn it on in **My Account**, and an administrator can require it for everyone.

### I lost my phone. How do I sign in?
Use one of the 10 recovery codes you saved during setup. If you don't have those either, ask an administrator to reset your two-step verification. If no administrator can sign in, someone with root access can reset it on the server; see section 13.4 of the [Administrator Guide](docs/ActionArchive-Admin-Guide.pdf).

### Why am I signed out when I'm still working?
Action Archive signs you out after a period without activity, 30 minutes by default. Only activity in its own browser tab counts. A warning appears first, and an administrator can change the time.

### Can users reset their own password?
Yes, when a mail server is configured and the user has an email address. The user clicks **Forgot Password?** on the sign-in page and receives a link that is valid for 15 minutes.

### Can I turn self-service password reset off?
Yes. Set **Password Reset Requests** to Disabled under System Settings > Notifications. The sign-in page then no longer shows **Forgot Password?**, and an administrator resets passwords under User Management.

### An account is locked. How do I unlock it?
Wait for the lockout to end (15 minutes by default), or ask an administrator to click **Unlock** in the user list.

---

## 8. Certificates and the Web Port

### Why does my browser show a security warning?
The installer creates a self-signed certificate unless you provide your own, and browsers don't trust self-signed certificates. The connection is still encrypted. To remove the warning, install a certificate from your organization's certificate authority.

### How do I use my own certificate?
Upload the certificate and its private key under **Administration > System Settings > Certificates**. Both must be in PEM format, and the key must not have a password. Include any intermediate certificates after the server certificate. RSA and EC keys both work.

### I installed my own certificate. Why does the browser still warn me?
Two causes are common:

- The computer doesn't trust the certificate authority that issued it. Import the authority's root certificate on that computer, not the server's certificate.
- The address you typed isn't in the certificate. Its Subject Alternative Name list must include the host name or IP address you use in the browser.

### Can I use a port other than 443?
Yes. Choose it during installation, or change it later under **Connections**. The old port keeps working until you confirm the new one, so a blocked firewall port can't lock you out.

---

## 9. Email and Notifications

### Who receives the notification emails?
The person concerned. For example, a collection email goes to the user who started the collection, and a lockout email goes to the owner of the locked account. Failed sign-ins send that owner one email at the first wrong password and one when the account is locked. Emails about scheduled collections and failed automatic backups go to the recipient list that an administrator sets.

### Why am I not receiving emails?
All of these must be in place:

- The mail server is set up and **Send Test Email** works.
- An administrator has turned on that type of notification.
- You have turned it on in **My Account**.
- Your account has an email address.

### Can it send a regular report?
Yes. The summary email covers collections, problems, new actions, storage, and backups. It can go out daily, weekly, or monthly, and is off by default.

---

## 10. Storage, Backup, and Migration

### How much disk space does the archive use?
Plan for about 15 MB per 1,000 actions. Actions that target many computers need more.

### Does Action Archive delete old records?
Not by default. An administrator can turn on pruning, which permanently removes actions that were archived longer ago than the retention period you set (30 days or more). Make a backup before the first run.

### I pruned an action and it came back. Why?
It is still in the BigFix Console, so the next collection archived it again. To remove it for good, delete it from the Console as well.

### How do I back up the archive?
Under **Backup & Restore**, create a backup with one click or schedule automatic ones, daily or weekly. Backups are stored on the same server, so copy important ones to another location.

### What happens if a restore goes wrong?
Your current data stays in place. Action Archive first saves a safety backup, then builds and checks a new database from your file. It replaces the current one only if that succeeds.

### How do I move to a new server?
Use **Export for Migration** on the old server and **Import Migration** on the new one. The file holds the database and your saved credentials, encrypted with a passphrase you choose. Keep the passphrase safe: without it, the file cannot be opened.

### Can I rename the server?
Not safely. The saved passwords and tokens are encrypted with a key tied to the server, and the host name is part of it. After a rename, Action Archive can't read them and stops working at the next restart. If this has already happened, changing the name back restores access.

---

## 11. Upgrades

### How do I upgrade?
Take a snapshot of the server, extract the new release, run the installer, and choose **Upgrade**. Version 1.7.0 installs directly over version 1.5.0 or later. The web interface is unavailable for about a minute.

### Do I lose anything when I upgrade?
No. An upgrade keeps your archived actions, users, settings, credentials, and web port. Changes you made by hand to the Nginx site file are replaced.

### How do I know when a new version is available?
Open **Administration > System Settings > About** and click **Check for Update**. You can also turn on an automatic check every 30 days. Action Archive never downloads or installs an update by itself.

### Who updates PostgreSQL and Nginx?
You do, with Ubuntu's regular updates. They are standard Ubuntu packages and are not part of the Action Archive release.

---

## 12. Privacy, Security, and Licensing

### Does Action Archive send any data to the developer?
No. It is self-hosted, with no cloud services and no telemetry. **Check for Update** contacts GitHub only when an administrator clicks it or turns on the automatic check, and it sends nothing about your installation.

### Has Action Archive had a security assessment?
Yes, two kinds.
- **Source code review:** the source of an earlier version went through a security assessment of its core components.
- **Penetration test:** version 1.7.1, installed and running, was tested internally in December 2026. The test attacked it from the network without an account (black box) and with a read-only account (grey box).

Improvements that come from these assessments ship in later releases as security hardening, so stay on the latest version. New assessments are scheduled as versions are released.

### What does the support bundle contain, and is it sent automatically?
It is never sent automatically. An administrator downloads it as a zip file and decides whether to share it. It contains logs, settings, and system details. Passwords, tokens, keys, and the BigFix server address are removed, but the logs can still contain computer names, user names, action names, and IP addresses. Review it before you share it.

### What does it cost?
Nothing. You can install it on any number of servers, for any number of users. You may share it in its original, unmodified form. The [LICENSE](LICENSE) has the full terms.

### Is it an official HCL product?
No. Action Archive is an independent tool. It is not affiliated with, certified by, or supported by HCLSoftware. You need your own BigFix license.

---

## 13. Troubleshooting

### Where do I start when something goes wrong?
Open **Administration > Logs > Troubleshooting**. It shows the server checks, the recent collection problems with their reasons, and links to the right logs.

### What does the Server Status light show?
The health of the Action Archive server, not of your endpoints. Green means all is well, yellow means something needs attention, and red means there is a problem to fix now. Click it to see the checks for the database, result storage, the BigFix server, disk space, and memory.

### Why did a collection find 0 actions?
The BigFix account is usually not a Master Operator. Check it in the BigFix Console.

### A collection stopped because the server ran out of memory. What should I do?
First upgrade to version 1.7.0 or later, which needs far less memory for actions that target many computers. If it happens again, add memory or lower **Parallel Fetches**.

### Why is memory use high when Action Archive isn't doing anything?
If the server is a virtual machine, check its host. When a VMware host runs short of memory, it takes some back from its virtual machines, and Linux counts that memory as used. On the server, `vmware-toolbox-cmd stat balloon` shows how much has been taken. If the number is high, free memory on the host or reserve memory for this virtual machine.

### Why are the times wrong after I changed the server's time zone?
Action Archive reads the time zone when it starts. Restart it with `sudo systemctl restart bigfix-archive`.

### How do I get help?
Open an issue on the [project's GitHub page](https://github.com/mxc0bbn/action-archive-bigfix/issues) with your version, the time of the problem, and what you were doing. Issues are public, so don't attach a support bundle or logs with names and addresses from your environment.
