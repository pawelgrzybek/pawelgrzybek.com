---
title: "Only 1024 bytes to reveal your character encoding"
summary: "The “Determining the character encoding” section of the HTML spec defines the algorithm to pick the encoding. There are differences between implementations, mainly based on their priorities and the context available to them."
---

Recently, a kind user of [url.space](https://url.space) reported an [issue with a garbled title](https://mastodon.social/@pupismyname/117815383163179272) fetched from [one of the articles on the Video Games Chronicle (VGC)](https://www.videogameschronicle.com/features/the-story-of-rez-25-years-on/) website. Comparing the title on the page with the one returned by the API, I suspected a character encoding mismatch.

{{< figure src="broken.jpg" alt="A screenshot of a form in a dialog to add a new link to the service, with incorrect-looking quotation marks and apostrophes" caption="A form to add a link on url.space with incorrectly encoded quotation marks and apostrophes" >}}

```
Expected:
‘It was the coolest thing I’d ever seen’: The story of Rez, 25 years on | VGC

Received:
â€˜It was the coolest thing Iâ€™d ever seenâ€™: The story of Rez, 25 years on | VGC
```

I ran a couple of quick checks to validate my theory: one in the browser console and another in the Go API. The `charset.DetermineEncoding` function maintained by the Go team is made precisely for that.

```javascript
document.characterSet;
// "UTF-8"
```

```go {hl_lines=13}
func main() {
	resp, err := http.Get("https://www.videogameschronicle.com/features/the-story-of-rez-25-years-on/")
	if err != nil {
		log.Fatal(err)
	}
	defer resp.Body.Close()

	body, err := io.ReadAll(resp.Body)
	if err != nil {
		log.Fatal(err)
	}

	e, n, c := charset.DetermineEncoding(body, resp.Header.Get("Content-Type"))

	fmt.Printf("encoding: %v, charset: %s, certain: %t", e, n, c)
	// encoding: Windows 1252, charset: windows-1252, certain: false
}
```

Voilà! `UTF-8` vs. `windows-1252`. But why? This is where I went down the rabbit hole of how different implementations determine character encoding.

## Determining the character encoding

The ["Determining the character encoding" section of the HTML spec](https://html.spec.whatwg.org/multipage/parsing.html#determining-the-character-encoding) defines the algorithm to pick the encoding. There are differences between implementations, mainly based on their priorities and the context available to them. Browsers implement the whole algorithm, including some optional guessing steps. Most other implementations stop much earlier. There are some steps that most implementers follow, though: [BOM sniffing](https://encoding.spec.whatwg.org/#bom-sniff), reading the HTTP header and pre-scanning the first 1024 bytes.

- **BOM sniffing**: getting an encoding from the first few invisible bytes of the file.
- **Reading the HTTP header**: looking for a `charset` in the `Content-Type` header.
- **First 1024-byte pre-scan**: a quick scan for a `<meta charset>` declaration.

Knowing that, let's revisit the VGC article. BOM sniffing finds nothing, because the file doesn't start with one of the byte order marks. The HTTP header is no help either, because it's a bare `Content-Type: text/html` with no `charset`. But hey, there is a `<meta charset="utf-8">` in the `head`.

![A screenshot of the Video Game Chronicle website with a developer tools panel open on the Elements tab. It highlights the existence of a meta charset definition that is put after a big ASCII art just above the head tag.](source.png)

The `<meta charset="utf-8">` starts at byte 1144, so the pre-scan misses it by 120 bytes. Browsers get away with it because the spec treats a missed pre-scan as a guess. When the parser later finds <meta charset> in the head, it switches to `UTF-8`. Go's `charset.DetermineEncoding` (and plenty of other server-side implementations) only looks at the first 1024 bytes. In this case, an ASCII-art ad for the hosting provider, which no visitor will ever see, takes up most of the first 1024 bytes and pushes the `charset` declaration below the threshold. The company is called 44 Bytes, so you would assume they know plenty about bytes, right?

## First 1024 bytes matter

Be a good web citizen and reveal your character encoding information in the first 1024 bytes, or better still, in the `Content-Type` header. Browsers are forgiving engines, but not every other client is as sophisticated, and some social card scrapers, RSS readers or bookmarking services like [url.space](https://url.space) may simply break without some extra care. Make the client do less work. Both the W3C validator and Lighthouse flag it.

![A screenshot of the video game Chronicle. Website opened in the Lighthouse audit that shows a warning for character encoding declaration missing.](lighthouse.png)

I contacted the VGC team with an explanation of the issue and a recommendation. In the meantime, the [url.space](https://url.space) API now falls back to `UTF-8` when it can't determine the encoding for certain. It is a sane default nowadays and probably a little safer than the `windows-1252`.

{{< figure src="fixed.jpg" alt="A screenshot of a form in a dialog to add a new link to the service, with correctly formatted quotation marks and apostrophes" caption="A form to add a link on url.space with correctly encoded metadata." >}}
