---
layout: post
title: Self-Hosting Journey
description: A new home for my projects, and the story of self-hosting NWSL by the
  Numbers
era: current
permalink: "/posts/self-hosting-journey/"
date: '2026-12-15 12:38:23 -0800'
---
I've been working since June on building the data-oriented NWSL site I've wanted to exist. You can check it out at [NWSL by the Numbers](https://nwsl.jrduncans.com). I also created [jrduncans.com](https://jrduncans.com) alongside it as a personal landing page to link to my other projects and sites. What I want to talk about in this post is how those are hosted and how that evolved.

## Phase 1

From the beginning I knew I'd want to be able to share the website with others, primarily my fellow soccer nerds in the [xOG](https://xowngoals.com) Discord (subscribe on [Patreon](https://www.patreon.com/c/xOwnGoals/posts) to join us if that sounds like a good time to you). With that scenario in mind, I reached for a few things I'd come across for my initial attempt:

* [Caddy](https://caddyserver.com)
* [OrbStack](https://orbstack.dev), particularly its [isolated machines](https://docs.orbstack.dev/machines/isolated) feature
* [Tailscale Funnel](https://tailscale.com/docs/features/tailscale-funnel)

### Caddy

While I'm only really running one application (the NWSL site), and a single static page for [jrduncans.com](https://jrduncans.com), I want to have the flexibility to host more without having to manage multiple hosts. So some reverse proxy is needed, and Caddy is a popular modern choice. I'm not using any particular features, so another option, like [nginx](https://nginx.org/), would also work fine. In the initial phase, this served up the NWSL site at the path `/nwsl-season`, and had a very basic home page at `/` that linked to the NWSL page, and could have been updated to link to any other sites I added. I did add a rate limiter module to Caddy to try to have some degree of protection from excessive calls.

### OrbStack

OrbStack is great for both containers and VMs, including isolated machines. It's free for personal use, so it seemed like a good fit for me. This allowed me to easily create a VM that didn't have access to the Mac's file system or network that could run Caddy and my website software.

### Tailscale Funnel

Tailscale Funnel lets you route traffic from the public internet to a local service running on a device in your Tailscale network. I was already running Tailscale, so this was a natural way to make sure only Caddy on this OrbStack VM was exposed to the internet. I did this by having the VM join the Tailnet as its own machine via a tagged auth key. That tag was also used to limit access to the Tailnet by the VM so that really it could only do the funnel with no access to the rest of the Tailnet devices or vice versa.

With a Tailscale Funnel, the site was available using the randomly generated Tailnet name, so while this setup allowed me to share an https URL to my site running in an OrbStack isolated virtual machine running on my Mac mini, it was only at a funny host name, and with only some basic rate-limiting of calls, so it wasn't really ready to put out broadly on the internet.

## Phase 2

As I started sharing the site with more people, some of whom would want to share links as they shared some projection or chart, I knew I needed to move the site to a proper domain, as well as be prepared for being more visible on the open internet. However, I didn't want to start spending any money on this, at least while I was still searching for a job.

So I stuck with using a domain name I already owned, but hadn't used: `jrduncans.com`. And I stuck with wanting to self-host. The site requires enough RAM, and benefits enough from CPU, that the cheapest VPS options wouldn't work or work well.

At this time, it was also becoming clear that security was an even greater concern, with new reports of vulnerabilities in various server software coming out every day.

### Cloudflare

Cloudflare Tunnel immediately came up as the replacement for Tailscale Funnel, but at a domain you own. And once you're using Cloudflare, you immediately get other improvements important to running a public site such as a WAF, bot protection, and caching.

We also have static hosting options in Cloudflare, so the base website was moved to that, with only `nwsl.jrduncans.com` being served via the Cloudflare tunnel.

I'm able to do everything I need on the free plan level.

### Lima

OrbStack isolated machines were very convenient for the isolated VM, but the security model does have a limitation:

> Isolated machines reduce risk by cutting off access to your files, host, and integrations, but they aren't a full security boundary. All machines and containers run in OrbStack's single Linux VM and share one kernel, so isolation relies on the Linux kernel's security model, with some extra hardening on top.

So the real risk here is that if an attacker somehow got into that machine, and was able to exploit some kernel flaw, it could then reach other containers running in OrbStack that might have more access to the system.

So I decided to switch to a full virtual machine with its own kernel. I used [Lima](https://lima-vm.io). However, it doesn't have a neat built-in configuration for an isolated machine. It needs to be configured to have no mounts and no access to the Mac's host loopback. Even then, though, it can access the local network. So it needed to be set up with its own OS user (a good idea anyway!) and use the `pf` packet filter firewall to limit access to only what is necessary, and block off access to the local network.

## Phase 3

The launch on Cloudflare to the Lima VM went smoothly. The old Tailscale URL kept working as a redirect for a while, but I eventually turned it off. What I wasn't fully prepared for, though, was just how much and how varied bot traffic would be.

Cloudflare blocks plenty on its own (too much at first; make sure not to block Googlebot if you want your site to show up in search!), but lots of bots get past as well. Including at least one time where it was clearly some kind of distributed bot, probably a residential bot network being used to crawl my site, which managed to overwhelm the memory of the service and crash it. Some limits put in place were able to deal with that problem, but at the risk of impacting real users as well.

<figure>
  <a href="{{ '/images/self-hosting-requests.png' | relative_url }}"><img src="{{ '/images/self-hosting-requests.png' | relative_url }}" alt="Line chart of daily requests from November 15 to December 15, 2026, mostly under 100 thousand until early December, then peaking near 1 million on December 5; 5.09 million in total." width="1958" height="850"></a>
  <figcaption>Daily requests over the past month, as reported by Cloudflare.</figcaption>
</figure>

The approach to deal with this more completely was to restructure the site to make it so that the cache hit rate moved as high as possible (currently 98%) instead of the near-zero it was at the beginning. When the site was built expecting a few dozen visitors a day, this wasn't really a concern, but when bots are causing hundreds of thousands of visits a day, the goal became to have as few requests actually hit our VM as possible. 

<figure>
  <a href="{{ '/images/self-hosting-cache.png' | relative_url }}"><img src="{{ '/images/self-hosting-cache.png' | relative_url }}" alt="Stacked bar chart of cached and uncached requests per day over the same month. Requests are almost all uncached until December, and almost all cached from December 7; 3.22 million cached and 1.87 million uncached in total." width="1958" height="852"></a>
  <figcaption>The same requests split by whether Cloudflare’s cache answered them.</figcaption>
</figure>

For the features that can't really be reasonably cached, we do still need further protection. In addition to limiting the number of simultaneous calls the service will handle for these expensive endpoints, I added [Cloudflare Turnstile](https://www.cloudflare.com/products/turnstile/) to try to minimize the risk of bots triggering that problem.

It's working really well now, and hopefully that will continue when the next NWSL season starts and the site begins getting human traffic again. When I feel comfortable spending the money, I may decide to switch to a VPS, or maybe figure out how to re-architect the site to use some Cloudflare serverless features to avoid the need.
