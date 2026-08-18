# DNS Walkthrough — How My Portfolio Website Reaches Visitors

**Evelyn Anastasia · General AI Fluency, PF-04**

## What DNS Does

DNS (Domain Name System) is like a directory for the internet. People use readable website addresses such as `anstevelynnn.web.app`, while computers ultimately need network addresses to communicate with the server hosting the website. DNS helps translate a hostname into the information needed to reach the correct service.

My portfolio website is currently hosted at `https://anstevelynnn.web.app/`. I do not need to remember the server's IP address when opening my website because DNS handles the lookup behind the scenes.

## What a CNAME Record Is

A CNAME (Canonical Name) record is a DNS record that makes one hostname an alias for another hostname. Instead of directly storing an IP address for the alias, the CNAME tells DNS to look at another hostname.

For example, if I later connect a custom subdomain to my portfolio, a CNAME can be used to point that subdomain to the hostname provided by the hosting service. The exact DNS configuration depends on the hosting provider and whether the hostname is a root domain or a subdomain.

I am not currently using a custom domain for this website. My current public address is the free Firebase-hosted URL `anstevelynnn.web.app`.

## What Happens When Someone Opens My Website

When someone types `anstevelynnn.web.app` into a browser, several steps happen before the page appears.

1. The browser first needs to find the network destination associated with the hostname. It can use information already cached locally, but if the answer is not available, the request goes to a DNS resolver.

2. The DNS resolver acts as a middleman. It checks its cache and, when necessary, queries the DNS hierarchy and the authoritative nameservers responsible for the domain.

3. The resolver receives the DNS information needed to identify where the hostname should be reached. DNS records can contain different types of information, depending on the service and configuration.

4. The resolver returns the result to the user's device. The browser can then use the resolved network destination to contact the hosting service.

5. The browser sends an HTTPS request to the hosting service. The hosting service receives the request and returns the website resources, such as HTML, CSS, JavaScript, images, and other files.

6. Finally, the browser processes those resources and renders my portfolio website on the screen.

The whole process happens very quickly, so from a user's perspective it looks like simply entering a website address and seeing the page.

## What I Learned

Before learning about DNS, I mainly thought that having a hosting URL was enough to make a website accessible. Now I understand that DNS is an important part of how a hostname is connected to the infrastructure serving a website. I also understand that a CNAME is an alias between hostnames rather than simply an IP address.

My current portfolio uses the Firebase-hosted address `anstevelynnn.web.app`, so I did not need to configure a custom domain for this assignment. However, understanding DNS and CNAME records means I now have a better idea of what would happen if I connected a custom domain or subdomain to my website in the future.
