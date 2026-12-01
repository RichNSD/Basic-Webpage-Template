# Basic Webpage Template
A basic template for a webpage meant to be hosted via GitHub pages. Starts as an "under construction" page.



### File Structure

```
.
├── index.html          # Home (Starts as an "under construction" page)
├── 404.html            # Custom not-found page
├── css/main.css        # Base styles
├── js/                 # Folder for site scripts
│   └── main.js         
├── assets/
│   ├── favicon.svg
│   └── images/         # Image assets (.gitkeep placeholder)
├── robots.txt
└── .nojekyll           # Serve files as-is, skip Jekyll processing
```


<br />
<br />
<br />
<br />

---

# On New Sites
- [ ] Replace `{{SITE_NAME}}` with the site's name on all pages.
- [ ] Replace `DOMAIN.com` with the website's actual domain in:
  - [ ] `/sitemap.xml`
  - [ ] `/robots.txt`
  - [ ] `/index.html` (the "Contact Us" `mailto:` link)
- [ ] Add `/assets/images/Logo.svg` and `/assets/icons/favicon.svg`.
- [ ] Create the `CNAME` file (if it doesn't already exist) and insert the domain name. See [CNAME File](#cname-file) for details.




<br />
<br />

## `CNAME` File
CNAME files are strictly for the domain name configured to host the GitHub Pages website. For example:

### "Primary" Domain
The CNAME file for the [Total Spectrum Health](https://totalspectrumhealth.com/) website is:
```
totalspectrumhealth.com
```

Which was configured using the following `A` records.

<table>
  <thead>
    <tr>
      <th>Type</th>
      <th>Name</th>
      <th>Priority</th>
      <th>TTL</th>
      <th>Data</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>A</td>
      <td><pre>@</pre></td>
      <td>N/A</td>
      <td>(Default)</td>
      <td><pre>185.199.111.153</pre></td>
    </tr>
    <tr>
      <td>A</td>
      <td><pre>@</pre></td>
      <td>N/A</td>
      <td>(Default)</td>
      <td><pre>185.199.110.153</pre></td>
    </tr>
    <tr>
      <td>A</td>
      <td><pre>@</pre></td>
      <td>N/A</td>
      <td>(Default)</td>
      <td><pre>185.199.109.153</pre></td>
    </tr>
    <tr>
      <td>A</td>
      <td><pre>@</pre></td>
      <td>N/A</td>
      <td>(Default)</td>
      <td><pre>185.199.108.153</pre></td>
    </tr>
  </tbody>
</table>



### Subdomains
Configured using *actual* `CNAME` Records
```
site.domain.com
```

