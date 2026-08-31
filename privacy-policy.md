**Effective Date:** September 1, 2026

# Privacy Policy — Mikun

This Privacy Policy explains what information the Mikun Discord bot and web dashboard (the "Service"), operated by Xyvern Arena ("we," "us," or "our"), collects, how it is used, and how it is protected. By using the Service, you agree to the practices described in this Policy.

## 1. Information We Collect

The Service is designed to be as minimal as possible: it does not use a database, and it does not permanently store your Discord data. Specifically:

- **Discord profile information:** When you log in with Discord OAuth2, we receive your Discord user ID, username, and avatar, as needed to display your identity in the dashboard.
- **Server (guild) list:** We receive the list of Discord servers you belong to, and your permissions in each, in order to show you only the servers where you have Manage Server permission and where the Mikun bot is present.
- **Access token:** Your Discord OAuth2 access token is stored in a signed, `httpOnly` browser cookie. This cookie expires automatically after 6 hours. The token is used only to make requests to Discord's API on your behalf (e.g., listing your servers and channels) and is never shared with third parties.
- **Embed content you compose:** Any embed text, images, or links you build in the dashboard are sent directly to Discord's API when you click "Send." We do not log or store the content of embeds you create or send.

We do **not** collect payment information, precise location data, or the content of your server's message history beyond what is required to render the live embed preview you build yourself.

## 2. How We Use Information

Information described above is used solely to operate the Service:

- Authenticating you and keeping you logged in for the duration of your session;
- Determining which servers and channels you're permitted to send embeds to;
- Sending the embed content you create to the Discord channel you select;
- Verifying, on every send request, that you still hold Manage Server permission on the target server.

We do not use your information for advertising, profiling, or sell it to third parties.

## 3. Data Storage and Retention

The Service does not use a persistent database. Your session (including your Discord profile info and access token) exists only as a signed, `httpOnly` cookie in your browser, which:

- Expires automatically after 6 hours;
- Is not readable by client-side JavaScript;
- Is transmitted only over HTTPS in production.

Once your session expires or you log out, that data is no longer accessible to the Service. We do not retain copies of your Discord data on any server after your session ends.

## 4. Data Sharing

We do not sell, rent, or share your information with third parties, except:

- With Discord itself, as required to operate the Service (all requests go through Discord's official API);
- If required by law, legal process, or to protect the rights, safety, or property of Xyvern Arena, our users, or the public.

## 5. Your Rights and Choices

You can revoke the Service's access to your Discord account at any time via **Discord → User Settings → Authorized Apps**. You can also remove the Mikun bot from any server you administer via that server's **Integrations** settings. Because we do not retain a persistent copy of your data, revoking access and/or logging out effectively removes any data associated with your session.

## 6. Children's Privacy

The Service is not directed at children under the age required by Discord's own Terms of Service to maintain a Discord account. We do not knowingly collect information from children below that age.

## 7. Security

We take reasonable measures to protect your information, including signed and `httpOnly` cookies, HTTPS in production, and server-side re-verification of permissions on every action. However, no method of transmission or storage is 100% secure, and we cannot guarantee absolute security.

## 8. Third-Party Services

The Service is built on top of Discord's API and hosted on infrastructure such as Render and/or Vercel. Your use of Discord is separately governed by Discord's own Privacy Policy. We encourage you to review it as well.

## 9. Changes to This Policy

We may update this Privacy Policy from time to time. Material changes will be reflected by updating the "Effective Date" above. Continued use of the Service after changes take effect constitutes acceptance of the revised Policy.

## 10. Contact

Questions about this Privacy Policy, or requests related to your data, can be directed to us through our Discord server or the contact details listed on our hosted deployment of the Service.

---

*This Privacy Policy is a template intended for a small/independent Discord application. Consider having it reviewed by a legal professional if the Service scales, handles sensitive data, or serves users in jurisdictions with specific data-protection requirements (e.g., GDPR, CCPA).*
