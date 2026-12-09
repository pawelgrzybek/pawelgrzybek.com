---
title: "Exclude shorts from YouTube RSS feeds"
summary: "One thing that bothered me about YouTube feeds was the mix of shorts, live streams and regular recordings landing in my RSS reader. There is a solution!"
---

Six years ago I wrote about ["RSS feed for YouTube channels and GitHub project"](/rss-feed-for-youtube-channels-and-github-project/). I still use this trick to stay up to date with my favourite repositories and video makers.

{{< figure src="rss.png" alt="Browsing YouTube content via an RSS reader, in my case NetNewsWire" size="biggie" >}}

One thing that bothered me about YouTube feeds was the mix of shorts, live streams and regular recordings landing in my RSS reader. All I care about are long-form videos. Luckily, there is a trick to do exactly that. Let's look at the [Digging The Greats YouTube channel](https://www.youtube.com/@diggingthegreats) as an example. It's a really good one if you're into hip-hop!

## Custom YouTube feeds for long-form videos, shorts and live streams

The first thing to do is convert the channel name, in this case `@diggingthegreats`, to the channel ID, which for this one is `UCGSg3iQgRQ5M9CpluqkMAZg`. On the YouTube website, you can click "more", then "Share channel", and then "Copy channel ID". Alternatively, use this one-liner:

```sh
curl -s https://www.youtube.com/@diggingthegreats | grep -oE '"externalId":"[^"]+' | cut -d'"' -f4
```

Knowing that, we can construct feed endpoints just by changing the query parameter and the ID prefix. For example:

- `https://www.youtube.com/feeds/videos.xml?channel_id=UCGSg3iQgRQ5M9CpluqkMAZg` - `channel_id` with the `UC` prefix gives us the whole channel feed
- `https://www.youtube.com/feeds/videos.xml?playlist_id=UUGSg3iQgRQ5M9CpluqkMAZg` - `playlist_id` with the `UU` prefix gives us the all-uploads feed
- `https://www.youtube.com/feeds/videos.xml?playlist_id=UULFGSg3iQgRQ5M9CpluqkMAZg` - `playlist_id` with the `UULF` prefix gives us long-form videos feed
- `https://www.youtube.com/feeds/videos.xml?playlist_id=UUSHGSg3iQgRQ5M9CpluqkMAZg` - `playlist_id` with the `UUSH` prefix gives us shorts feed
- `https://www.youtube.com/feeds/videos.xml?playlist_id=UULVGSg3iQgRQ5M9CpluqkMAZg` - `playlist_id` with the `UULV` prefix gives us live streams feed

```
Channel ID:                                        👇
https://www.youtube.com/feeds/videos.xml?channel_id=UCGSg3iQgRQ5M9CpluqkMAZg

Playlist ID:                                        👇
https://www.youtube.com/feeds/videos.xml?playlist_id=UUGSg3iQgRQ5M9CpluqkMAZg
https://www.youtube.com/feeds/videos.xml?playlist_id=UULFGSg3iQgRQ5M9CpluqkMAZg
https://www.youtube.com/feeds/videos.xml?playlist_id=UUSHGSg3iQgRQ5M9CpluqkMAZg
https://www.youtube.com/feeds/videos.xml?playlist_id=UULVGSg3iQgRQ5M9CpluqkMAZg
```

YouTube folks don't officially document these features, for an obvious reason. They want us to land on their website, watch nonsense shorts for hours, so they can collect every piece of data about us they possibly can. Some [curious Hacker News users](https://news.ycombinator.com/item?id=48032508) reverse-engineered their feeds. I found this really helpful, and maybe you will too.
