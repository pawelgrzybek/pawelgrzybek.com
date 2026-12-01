---
title: "Announcing url.space, a bookmarking service for people who love the web"
summary: "I’ve spent every spare moment of the last few months building url.space. For me, a reliable bookmarking system isn’t a convenience but a necessity."
---

I’m a curious human being, blogger and lifelong learner. I constantly save things for later and come back to the ones I found interesting. Search engines no longer search. They track us, sell our data and serve up a mediocre mashup of other people’s work with no credit given. I don’t care about that internet. I care about the one built by people, for people. For me, a reliable bookmarking system isn't a convenience but a necessity.

Over the last two decades, I’ve tried every bookmarking solution under the sun. The ones built into browsers suck. I’ve also tried many bookmarking services and some are ok. Unfortunately, most of them struggle with reliability and others have drifted away from the essence of bookmarking by adding features they simply don’t need.

Between my day job and my responsibilities as a husband and father, I’ve spent every spare moment of the last few months building [url.space](https://url.space). It’s the bookmarking tool I’ve always wanted. I focused on accessibility, performance, privacy and ease of use.

{{< figure src="pwa.png" alt="Desktop and mobile versions of the url.space progressive web app (PWA)" size="biggie" >}}

## What does it do and who is it for?

It does everything a bookmarking service should do and nothing else. No fancy visuals. No AI suggestions. No bloat. Just you and your carefully curated list of links.

Saving a link or adding it to “For later” is instant. You can do it on the website, with [Apple Shortcuts](https://url.space/documentation/integrations/apple-shortcuts) or through the [API](https://url.space/documentation/api). Browser extensions and Raycast integration are coming soon. Collections and tags help you organise your links in a way that makes sense to you. Browsing and filtering them is really fast. Vim users will appreciate a bunch of key bindings for flying through the interface.

{{< figure src="keybindings.png" alt="Key bindings available in the url.space app" size="biggie" >}}

{{< figure-video path="vim.mp4" caption="Demo of keyboard shortcuts, like 'ga' (go to all), 'gf' (go to favourite), 'gl' (go to for later), 'G' to scroll to the last and 'gg' to scroll to the first. There are a lot more to explore!" >}}

If your browser bookmarks are getting out of control, or you’re one of those people with 68 tabs open in Google Chrome, then url.space is for you. Switching is super easy because you can import bookmarks from popular browsers and other bookmarking services. The free plan is plenty for most people: up to 1,000 links, 100 collections and 100 tags.

The unlimited plan costs £30 a year and removes all limits. On top of that, it gives you access to public collections. They’re handy for things like a [wishlist](https://url.space/pawelgrzybek/wishlist) or [the best record stores in your town](https://url.space/pawelgrzybek/record-stores-in-northampton) for friends visiting for the first time. Anyone can clone a public collection to their account with a single click, and you can protect yours with a password.

![Creating and viewing a public collection](public.png)

## Under the hood

The backend is written in [Go](https://go.dev) and stays very close to the standard libraries. It’s hosted on [Railway](https://railway.com), which also provides the Postgres database. The frontend is built with [TanStack Start](https://tanstack.com/start/latest). That makes it easy to render on the server and leave the more dynamic bits to the client. It runs on [Cloudflare Workers](https://www.cloudflare.com/products/workers/) and Cloudflare also handles DNS and some HTTP request interception. [Polar](https://polar.sh) is the merchant of record and handles payment processing. I never store your billing information or credit card details. Never ever! All emails go through [Resend](https://resend.com), and [Grafana](https://grafana.com) collects all the [OpenTelemetry](https://opentelemetry.io) traces and metrics.

Every single line of code behind url.space is [open source on GitHub](https://github.com/urlspace). I may regret this decision later, but I still believe in humanity. Hopefully, you’re all gonna help me build the best bookmarking service ever.

## I'd love you to join

[Create an account on url.space](https://url.space/auth/signup) and give it a go. If you like it, I’d appreciate it more than anything if you told your friends about it. If you come across any issues, please ping me at [mail@url.space](mailto:mail@url.space) or report them on [GitHub](https://github.com/urlspace). Follow url.space on [Mastodon](https://mastodon.social/@urlspace) and [Bluesky](https://bsky.app/profile/url.space).

Happy bookmarking, everyone!
