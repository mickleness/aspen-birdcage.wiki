This page describes a special customized Quick Letter that can be set up to be immediately emailed.

## Security Disclaimer

I should preface all this by saying: email is inherently unsecure. (There are lots of articles about this. Here's [one of many](https://www.digitaltrends.com/computing/can-email-ever-be-secure/).) I'm not a lawyer and I don't have a solid understanding of the nuances of [FERPA](https://www2.ed.gov/policy/gen/guid/fpco/ferpa/index.html), but as a rule of thumb: you should NOT set up automated emails that contain any potentially sensitive data.

You know how your bank sometimes sends you messages like, "You have a new message in our secure messaging service. Log in to read it." That's because they can't safely send you the message over email. Likewise Follett strongly prefers you to log in to Aspen to read documents, because that's a better way to present sensitive information.

(I tried asking Follett once if it would be OK to email an encrypted PDF. I never got a direct answer, but the general impression I got was that they'd rather each school's legal team decide for themselves if that's safe/appropriate.)

## Installing Emailable Quick Letters

Still reading? OK. Great. Let's suppose you know what you're doing and you've decided it's OK to email certain information out.

[Here is a new custom quick letter](https://github.com/mickleness/aspen-birdcage/raw/master/target/bundles/Quick%20Letter%20-%20Email.bundle) that includes the option to email students, their contacts, and/or a fixed set of email addresses. (Procedure ID "ABC-QL-EMAIL", name "Quick Letter - Email").

Steps to install:
1. Open Aspen
2. Navigate to your tools (you need to be an admin)
3. Select "Procedures"
4. Under "Options" select "Import Bundle"
5. Select this .bundle file
6. Log out of Aspen
7. Log back into Aspen (to refresh your available quick letters)

Now when you click the "Quick Letter" icon you should see a new option.

(To uninstall this quick letter: just delete the procedure ID "ABC-QL-EMAIL", then log out and back in.)

## Inputs

There are 4 unique inputs for this new quick letter:
1. Email subject. Everyone gets the same email subject. (Java developers: see the `getSubject(..)` method to customize this.)
2. Include Contacts. When this checkbox is selected: the email-able contacts will receive a copy. (A student contact has a separate checkbox for "can receive email".)
3. Include Student. When this checkbox is select: the student will receive a copy.
4. Email Recipients. This is an optional semicolon-separated list of additional email addresses to include for every email. For example: you may want to send a copy to someone internally to keep as a record. You can even leave the previous two checkboxes unchecked and ONLY send letters to yourself as test runs.

This assumes the students/contacts may have an email set up in their psnEmail01 field. If that field is empty: that recipient is skipped. If that field contains a typo: then it's possible the email will go to the wrong address or no email will be sent (depending on the typo).

It's important to realize that you may think you relayed important information to parents/students, but it's possible (if their email had a typo or is empty) that they never received your message.