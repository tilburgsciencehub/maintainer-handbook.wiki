# Current Website Infrastructure
## Hosting

We host our main platform and all other websites on GitHub. You can find them on the Tilburg Science Hub [GitHub organization](https://github.com/tilburgsciencehub).

## Continuous Deployment

Our websites feature continuous deployment via [Netlify](https://app.netlify.com). Every time a new commit is pushed to the master branch, the edits go live on the production website.

## Domains

We manage our domains with AWS Route 53. For each registered domain, we have a public hosted zone too.

![Hosted zones](hostedzones.png)

In the hosted zone, we have records that point to Netlify, because we use their DNS.

![Hosted zones](records.png)

## DNS

Even though we manage our domains with AWS, we want to use Netlify DNS because it's very convenient. To do so, we need to point our domain's name servers to Netlify.

From Netlify we see:

![Hosted zones](netlify-ns.png)

Therefore, on AWS we set a **NS record** that routes to those servers.

![Hosted zones](aws-ns.png)

We can now manage the DNS records directly from Netlify:

![Hosted zones](netlify-dns.png)

# How to set up a new domain with AWS and Netlify

When you register a domain on AWS Route 53, a new hosted zone is automatically created for you with NS and SOA records. **IMPORTANT! DO NOT DELETE THESE NS AND SOA RECORDS**.

1. Create a new Netlify site as you would normally do.

2. Assign a custom domain to the site. Go to Site settings › Domain management. Select **Add custom domain** at the bottom of the **Custom domains** panel, and enter your domain name. Select **Verify**.

3. Supposing the domain is externally registered (on AWS), you can now choose whether to use the Netlify DNS or not.

- If you want to use the Netlify DNS, you will need to **delegate your domain to Netlify**. Follow [this guide](https://docs.netlify.com/domains-https/netlify-dns/delegate-to-netlify/) to learn how to do it. **IMPORTANT!** Not only you will need update the **NS record in the hosted zone** as explained above with the four name server listed in the **Name servers** panel on Netlify, but you will need to do so AGAIN in your **domain page on Route 53**.
  - Got to Route 53 > Domains > Registered domains.
  - Click on your domain.
  - Click on **Add or edit name servers** on the right and update those.

  ![](teh-aws-ns.png)

- If the above method fails, you can still configure the external DNS provider – AWS in our case – to point to your domain to Netlify (so without using the Netlify DNS). Assuming you want to do it with an apex domain (e.g., the root domain `tilburgsciencehub.com`, NOT `www.tilburgsciencehub.com` or any other subdomain):
  - Go to your domain hosted zone on AWS Route 53.
  - Create a new **A record** for your root domain (leave empty for default option).
  - Point the record to Netlify’s load balancer IP address: `75.2.60.5`

  ![](teh-aws.png)

  Lastly, in order for your `www` subdomain to work too, you may add a **CNAME record** with name `www.yourdomain.com` and your Netlify site link as value.

Need help? See [here](https://docs.netlify.com/domains-https/custom-domains/configure-external-dns/#configure-an-apex-domain) for more instructions.

# How to set up subdomains

**IMPORTANT!**
You cannot use subdomains to redirect to external links with Hugo. For instance, you cannot have `onboarding.tilburgsciencehub.com` to redirect to an external website. Instead, you will need to set up `tilburgsciencehub.com/onboarding`. Keep reading to learn how.

However, you can set up a new Netlify site to publish on a subdomain.

1. First, create a new site on Netlify, as you would normally do.

2. Add a subdomain as custom domain and set it to "primary domain". For instance, `datamining.tilburgsciencehub.com`.

![](subdomain.png)

3. Then, go to the DNS panel of that domain and make sure that there's a corresponding record.

![Hosted zones](subdomain-dns.png)

4. Finally, from AWS Route 53, create a new **CNAME record** with the full subdomain link as name, and the Netlify site link as value.

![Hosted zones](aws-subdomain.png)

Need help? See [here](https://docs.netlify.com/domains-https/custom-domains/configure-external-dns/#configure-a-subdomain) for more information.

# How to set up redirects

Because you cannot use subdomains to redirect to external links, you'll need to set up a [meta refresh](https://en.wikipedia.org/wiki/Meta_refresh) using the `http-equiv` attribute in a custom folder of your Hugo website.

For instance, let's set up a redirect from `https://tilburgsciencehub.com/onboarding` to `https://github.com/tilburgsciencehub/onboard/wiki`.

1. Clone your Hugo website on your machine and `cd` to the `static` folder.

2. Create a new directory here, e.g., "onboarding".

3. Inside this new directory, create a `index.html` file and paste the following:

```html
<html>
<head>
<meta name="robots" content="noindex">
<meta http-equiv="refresh" content="0;url=https://github.com/tilburgsciencehub/onboard/wiki" />
<title>Redirecting you</title>
</head>
<body>
We are redirecting you to the wiki. Click <a href="https://github.com/tilburgsciencehub/onboard/wiki">here</a> to go to the new page.
</body>
</html>
```
