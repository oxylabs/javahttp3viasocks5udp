# HTTP/3 via SOCKS5 UDP Example (Java)

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/banners/148-to-150-http3-via-SOCKS5-UDP.png)](https://oxylabs.io/products/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=javahttp3viasocks5udp&utm_campaign=banner&groupid=877)

<a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=javahttp3viasocks5udp&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/🚀_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
<a href="https://developers.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=javahttp3viasocks5udp&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📚_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
<a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=javahttp3viasocks5udp&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📊_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
<a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/💬_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
<a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/▶️_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>

An example on how to perform an HTTP/3 request through a SOCKS5 UDP proxy from Java.

- [Why HTTP/3 needs SOCKS5 UDP](#why-http3-needs-socks5-udp)
- [Requirements](#requirements)
- [Build](#build)
- [Usage](#usage)
- [Source layout](#source-layout)
- [Integration](#integration)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

## Why HTTP/3 needs SOCKS5 UDP

HTTP/3 does not run on TCP. It runs on QUIC, which is carried in UDP datagrams, so every ordinary proxying route fails: an HTTP `CONNECT` tunnel and SOCKS5 over TCP both carry a byte stream, and a client asked to use one simply falls back to HTTP/1.1 or HTTP/2.

SOCKS5 can carry UDP, through the `UDP ASSOCIATE` command in RFC 1928 §7. The client opens a TCP control connection to the proxy, authenticates (RFC 1929 if the proxy requires it), and asks for an association; the proxy answers with the address of a UDP relay. From then on each datagram is sent to that relay with a short SOCKS5 header naming the real target, and replies come back with the same header to strip. Closing the control connection ends the association.

Few HTTP client libraries expose any of this, which is why the sample wires it by hand: a local UDP shim does the header wrapping, the HTTP/3 stack is pointed at that shim, and TLS SNI and the HTTP `:authority` are kept set to the real target so the origin sees a normal request.

The Oxylabs entry point for SOCKS UDP is `socks.pr.oxylabs.io:7777`; the [protocols documentation](https://developers.oxylabs.io/products/proxies/residential-proxies/protocols?utm_source=github&utm_medium=referral&utm_content=javahttp3viasocks5udp&groupid=877) covers it alongside MASQUE, the native HTTP/3 route.

## How it works

HTTP/3 uses UDP instead of TCP at the transport layer, which requires SOCKS5 UDP
support — a feature not widely available in standard HTTP client libraries. This
project bridges that gap by:

- Performing a SOCKS5 `UDP ASSOCIATE` handshake (RFC 1928 / RFC 1929)
- Wrapping every outgoing UDP datagram with the SOCKS5 UDP request header and
  unwrapping incoming datagrams transparently inside the Netty pipeline
- Driving QUIC and HTTP/3 with the Netty incubator codecs over that pipeline
- Providing a small CLI

## Requirements

- JDK 17+
- Maven 3.8+

The HTTP/3 stack is provided by:

- `io.netty.incubator:netty-incubator-codec-http3`
- `io.netty.incubator:netty-incubator-codec-native-quic` (BoringSSL-backed,
  classifiers for macOS x86_64 / aarch64, Linux x86_64 / aarch64 and Windows x86_64
  are all declared in `pom.xml`)

## Build

```bash
mvn -q package
```

This produces a runnable shaded jar at `target/http3viasocks5udp.jar`.

## Usage

```
  -h <host:port>   proxy host with port (default: socks.pr.oxylabs.io:7777)
  -u <username>    proxy username
  -p <password>    proxy password
  -t <host[:port]> target host, default port 443 (default: echo-udp.oxylabs.io)
  -body <body>     optional request body
```

Example:

```bash
java -jar target/http3viasocks5udp.jar \
    -h socks.pr.oxylabs.io:7777 \
    -u myproxyusername \
    -p myproxypassword \
    -t echo-udp.oxylabs.io \
    -body "Hello HTTP3"
```

Or run directly with Maven during development:

```bash
mvn -q exec:java -Dexec.args="-h socks.pr.oxylabs.io:7777 -u USER -p PASS -t echo-udp.oxylabs.io -body 'Hello HTTP3'"
```

## Source layout

```
src/main/java/io/oxylabs/http3socks5/
    Socks5UdpClient.java       SOCKS5 control connection + UDP header (de)encapsulation
    Socks5DatagramChannel.java Netty handler wiring SOCKS5 UDP into the pipeline
    Http3ViaSocks5Client.java  QUIC + HTTP/3 client built on Netty incubator codecs
    Main.java                  picocli CLI entry point
```

## Integration

For programmatic usage, see `Http3ViaSocks5Client` for:

- Setting up the SOCKS5 UDP relay
- Configuring Netty's QUIC + HTTP/3 codecs
- Authenticating against a SOCKS5 proxy with username/password

## Practical use cases

| Use case | What the project shows |
| --- | --- |
| Confirming HTTP/3 through a proxy | One request to `echo-udp.oxylabs.io`, and the response |
| Wiring SOCKS5 into Netty | A channel handler that wraps and unwraps the SOCKS5 UDP header |
| Driving QUIC from Java | The Netty incubator QUIC and HTTP/3 codecs over that pipeline |
| Authenticating | `-u` and `-p` against a proxy requiring RFC 1929 auth |
| Building a runnable jar | `mvn -q package`, producing `target/http3viasocks5udp.jar` |
| Reusing the code | `Http3ViaSocks5Client` as the entry point for programmatic use |

## Why choose Oxylabs?

- **One of the largest proxy pools on the market:** 175M+ residential IPs across 195 countries, with country, city, state, ZIP, ASN and coordinate-level targeting.
- **Protocols you already use:** HTTP, HTTPS, SOCKS5 over TCP and UDP, and HTTP/3 over MASQUE, authenticated with a username and password or by whitelisting your IP.
- **Stability you can plan around:** an average 99.95% success rate on residential traffic, with 24/7 system maintenance by in-house engineers.
- **Ethically sourced:** the residential pool is built from informed, consenting participants, and Oxylabs is a founding member of the Ethical Web Data Collection Initiative.
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### What do I need to build it?

JDK 17 or newer and Maven 3.8+. The QUIC and HTTP/3 codecs come from the Netty incubator artifacts declared in `pom.xml`, with native classifiers for macOS, Linux and Windows.

### Why can't I use a normal HTTP proxy for HTTP/3?

Because an HTTP `CONNECT` tunnel and SOCKS5 over TCP both carry a TCP stream, and QUIC needs UDP datagrams. A client offered only a TCP tunnel downgrades to HTTP/1.1 or HTTP/2.

### Which entry point handles UDP?

`socks.pr.oxylabs.io:7777`, the dedicated SOCKS UDP entry point. SOCKS TCP for ordinary web requests is `socks5h://pr.oxylabs.io:7777`.

### Is there an alternative to SOCKS5 for HTTP/3?

Yes — MASQUE, which tunnels UDP over HTTP/3 natively at `masque.oxylabs.io:50000` and is the recommended route for HTTP/3 requests. [masque-http3-go-example](https://github.com/oxylabs/masque-http3-go-example) shows it in Go.

### Are there restricted targets?

Google is a restricted target over UDP connections. The [documentation](https://developers.oxylabs.io/products/proxies/residential-proxies/protocols?utm_source=github&utm_medium=referral&utm_content=javahttp3viasocks5udp&groupid=877) lists the current restrictions.

### Can I select a country?

Not with a country-specific entry point — SOCKS5 does not support them. Use username-based location parameters such as `customer-USERNAME-cc-FR`.

## Learn more

- [gohttp3viaSOCKS5UDP](https://github.com/oxylabs/gohttp3viasocks5udp) and [csharphttp3viaSOCKS5UDP](https://github.com/oxylabs/csharphttp3viasocks5udp) — the same example in Go and C#
- [Residential Proxies](https://oxylabs.io/products/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=javahttp3viasocks5udp&groupid=877) — the pool behind the entry point
- [Protocols documentation](https://developers.oxylabs.io/products/proxies/residential-proxies/protocols?utm_source=github&utm_medium=referral&utm_content=javahttp3viasocks5udp&groupid=877) — SOCKS5 over TCP and UDP, and MASQUE
- [masque-http3-go-example](https://github.com/oxylabs/masque-http3-go-example) — the native HTTP/3 route
- [Pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=javahttp3viasocks5udp&groupid=877)
- [Web scraping tutorials](https://github.com/oxylabs/web-scraping-tutorials) — the full index of Oxylabs tutorial repositories

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=javahttp3viasocks5udp&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
