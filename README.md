# XML External Entity (XXE) Injection

Solutions to the PortSwigger Web Security Academy XML external entity (XXE) injection labs, with custom Python exploit scripts and step-by-step walkthroughs.

## About

XML external entity (XXE) injection happens when an application parses XML that contains attacker-controlled content, and the XML parser resolves external entities or DTDs. An attacker can use this to read local files, make the server send requests to internal or cloud endpoints, or leak data through error messages, even when the normal response shows nothing.

XXE is not limited to forms that obviously accept XML. Anything the server parses as XML can be affected, including SVG images, XInclude fragments, and uploaded documents.

Each lab in this repository has its own folder containing:

- **Python exploit script:** automates the requests needed to deliver the payload, where a script is useful.
- **Step-by-step walkthrough:** explains the parser behaviour being abused, the payload, and how to prevent it.

Some labs are solved in the browser alone, and some use the exploit server to host a DTD. Labs that confirm a solve through Burp Collaborator are noted in the table below.

## Labs

| # | Lab | Technique | Status |
|---|-----|-----------|--------|
| 1 | Exploiting XXE using external entities to retrieve files | Entity in DOCTYPE reads `file:///etc/passwd` and echoes it | ✅ Solved |
| 2 | Exploiting XXE to perform SSRF attacks | Entity points to the EC2 metadata endpoint to read IAM credentials | ✅ Solved |
| 3 | Exploiting blind XXE to retrieve data via error messages | Malicious external DTD builds an invalid path containing `/etc/passwd` | ✅ Solved |
| 4 | Exploiting XInclude to retrieve files | `xi:include parse="text"` in a value the server places into its XML | ✅ Solved |
| 5 | Exploiting XXE via image file upload | SVG avatar with an external entity, rendered by Batik | ✅ Solved |
| 6 | Exploiting XXE to retrieve data by repurposing a local DTD | Local Yelp DTD loaded, `ISOamso` redefined to leak `/etc/passwd` | ✅ Solved |


Enter the base URL of your lab instance, without any path after it, for example `https://YOUR-LAB-ID.web-security-academy.net`.

For Lab 3, the script needs the DTD URL from the exploit server. Paste the DTD into the exploit server body first, click **Store**, then enter the URL from **View exploit**, which ends in `/exploit`.

Some responses return HTTP 400. This is expected when the product ID is invalid, because the error message carries the data. Each script checks for the expected content rather than relying on the status code.

## Key Takeaways and Prevention

- **Disable DTD processing and external entities.** Turning these off in the XML parser stops most XXE variants, including the local DTD and error-based attacks.
- **Do not show raw parser errors.** Log them on the server and return a generic error message.
- **Prefer JSON when XML is not needed.** Fewer parsers means fewer places for XXE to appear.
- **Treat every XML parser as a risk.** SVG uploads, XInclude, and image libraries parse XML too.
- **Keep secrets and metadata endpoints out of reach.** Restrict the server's outbound requests and require IMDSv2 on cloud instances.

## Disclaimer

This repository is created strictly for educational purposes and authorized security research. All exercises were performed within isolated PortSwigger Web Security Academy environments.

## Author
GlitchWH (Waqas Hussain)
