Part 6 of HTB Academy's **Using Web Proxies**. Once you're editing and replaying requests by hand ([Part 5](/post?slug=walkthrough-htb-using-web-proxies-pt5)), you run into a practical snag: a lot of request data has to be **encoded** to survive the trip to the server, and a lot of what comes back is encoded too. Section 8 is the built-in **encoders and decoders** in Burp and ZAP. Method and workflow only, no flags or payloads.

## 1. Why encoding matters when you tamper

When you type a value straight into a request, some characters don't mean what you think. A few that bite you constantly:

- **Space** — can be read as the end of the request data if it isn't encoded.
- **`&`** — otherwise interpreted as a parameter delimiter (the thing that separates `a=1&b=2`).
- **`#`** — otherwise interpreted as a fragment identifier, so everything after it may never reach the server.

So if your edited value contains any of these, you URL-encode it first, or the server sees something different from what you intended (often a 500 error, sometimes a silently truncated value). Getting this right is the difference between "my payload didn't work" and "my payload never actually arrived."

## 2. URL-encoding in the tools

### Burp

In Repeater (or anywhere you're editing a request), **select the text**, right-click → **Convert Selection → URL → URL-encode key characters**, or just select and press **Ctrl+U**. Burp can also URL-encode **as you type** if you right-click and enable that option.

Two heavier variants exist for awkward cases:

- **Full URL-encoding** — encodes *every* character, not just the key ones.
- **Unicode URL-encoding** — useful for requests with lots of special characters, and occasionally for slipping past naive filters.

### ZAP

ZAP generally **URL-encodes request data automatically in the background** before sending, so you often won't see it happen explicitly. Handy, but worth knowing so you're not surprised when the raw request looks different from what you typed.

## 3. The full encoder/decoder

For anything beyond quick URL-encoding, both tools have a dedicated workbench:

- **Burp:** the **Decoder** tab. Paste text in, pick **Decode as…** or **Encode as…** (Base64, URL, ASCII hex, HTML, etc.) or **Hash…**.
- **ZAP:** **Encoder/Decoder/Hash** dialog, opened with **Ctrl+E**, with **Encode / Decode / Hash** tabs.
- **Burp Inspector** — in recent Burp, the Inspector panel (available inside Proxy and Repeater) also does encoding/decoding inline, so you can decode a value without leaving the request.

![A dedicated encoder/decoder: paste text, choose decode/encode/hash and the method, and read the result. Burp's Decoder and ZAP's Encoder/Decoder/Hash both do this.](/posts/img/encoding-layers.svg)

## 4. A worked example: a Base64 cookie

The module's clean example is a cookie that's just Base64. Decode it in Burp Decoder (**Decode as → Base64**) and it turns out to be a small chunk of JSON holding a username and an `is_admin` flag.

That's the whole lesson in one object:

1. **Decode** the cookie to see what it really holds.
2. If a pentest turns up a value like `is_admin`, you'd **test** changing it — flip the privilege flag, swap the username — to see if it changes what the app lets you do.
3. **Re-encode** your edited JSON with the *same* method it came in (Base64 here), and send it back in the request.

The security point: Base64 is **encoding, not encryption**. There's no key. Anyone can decode and re-encode it, so a cookie that trusts a Base64 `is_admin: false` is trusting data the client fully controls. (The real fix is a signed/encrypted token the server verifies, not a readable blob.)

> **Tip worth stealing:** in Burp Decoder you can **chain** encoders — the output pane has its own Decode/Encode dropdown, so you can decode one layer and immediately decode the next in the same window. In ZAP you copy the output back into the input and go again. **Smart decode** tries to guess the encoding for you, which is a good first move when you don't know what you're looking at.

## 5. Recognising a layer

Half the skill is spotting *what* an encoded string is before you decode it:

| Clue | Likely encoding |
|---|---|
| `%20`, `%2F`, lots of `%xx` | URL-encoding |
| Ends in `=` or `==`, only `A–Z a–z 0–9 + /` | Base64 |
| Only `0–9 a–f` | Hex (ASCII hex) |
| Not sure | Hit **Smart decode** and see what comes out |

If the result still looks like gibberish after one decode, it's probably **encoded more than once** — decode again. The output simply getting *shorter and more structured* each pass is the sign you're going the right way.

## 6. The lab, and the honest note

> **Honest note on the lab:** section 8's exercise gives you a file containing a string that's been **encoded several times with different encoders**, and asks you to decode it down to a flag. I'm keeping to my rule: **no flag, and I'm not posting the exact decode chain** (which layers, in which order), because that's just handing over the answer.
>
> What *is* worth taking away is the method, and it's a genuinely useful one:
> 1. Look at the string and **guess the outermost layer** from the clues above (padding, `%`, character set).
> 2. Decode that one layer in Burp Decoder (or ZAP), using **Smart decode** if you're unsure.
> 3. Look at the result. Still encoded? Decode the next layer. Repeat.
> 4. Stop when it reads like text.
>
> The module's own hint tells you which two encodings are involved, and the answer tab is there if you get stuck. The transferable skill is the **peel-one-layer-at-a-time loop**, not the specific flag.

## Key takeaways

1. Encode request data before you send it, or characters like **space, `&` and `#`** will break or truncate your value. In Burp: select → **Ctrl+U**; ZAP URL-encodes automatically.
2. **Full** and **Unicode** URL-encoding exist for awkward or filter-dodging cases.
3. The full workbench is **Burp Decoder** / **ZAP Encoder/Decoder/Hash (Ctrl+E)** / **Burp Inspector** — encode, decode or hash any text.
4. **Base64 is not encryption.** Decode a cookie to read it, and treat any client-side `is_admin`-style flag as attacker-controlled.
5. For multi-layer strings, **decode one layer at a time**, recognising each by its clues, and lean on **Smart decode** when unsure.

**Next:** proxying tools other than the browser — routing cURL and other command-line tools through Burp/ZAP so you can intercept *their* traffic too.

— Tides
