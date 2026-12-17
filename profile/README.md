# Dispergo

An operator-first media server for live delivery, recording, and distribution.

Dispergo brings in streams over SRT and feeds a shared, normalized media pipeline.
Explicit input, output, and runtime modules let one Go binary run as a standalone
node, an origin, or an edge. Start with one node and add cascade links when the
media path needs more levels.

See **[dispergo.net](https://dispergo.net/)** for an overview and deployment
examples. The **[blog](https://dispergo.net/blog/)** covers new releases and
the decisions behind them.

With **[Dispergo Map](https://map.dispergo.net/)** you can draw a streaming
setup in your browser and download a draft configuration for each tier.

## What it does

- **Ingest:** accept SRT/MPEG-TS publishers, start managed SRT pulls, or fetch a
  stream from an upstream Dispergo node on LL-HLS or WHEP viewer demand.
- **Deliver live:** serve HLS and LL-HLS, offer WebRTC playback through WHEP, or
  publish and relay Media over QUIC (MoQT) over native QUIC and WebTransport.
  MoQT requires draft-23-compatible clients and peers.
- **Repair and normalize:** use optional, bounded CPU or GPU workers for
  compatibility repair or a configured H.264 target. Automatic mode preserves
  passthrough for matching inputs.
- **Record and publish:** retain durable recordings that stay playable while
  growing, generate JPEG thumbnails, and publish committed artifacts to
  S3-compatible storage.
- **Route onward:** push active streams to external SRT destinations or serve
  downstream Dispergo nodes through cascade output.
- **Operate:** inspect stream and job status through APIs, Prometheus metrics,
  structured logs, health probes, and webhooks. Media delivery and operational
  listeners are separate.

Output branches have explicit resource limits. Recording or S3 publication
failures do not stop an otherwise healthy live stream.

## Status

The Dispergo Server image is available as a **public alpha** for Linux amd64
and arm64. Interfaces may still change. The Server is proprietary, and its
source repository remains private.

```sh
docker pull ghcr.io/dispergo/server:latest
```

Follow the **[Quickstart](https://dispergo.net/start)** to send a test stream
over SRT and play it back over HLS or LL-HLS.

Without a license file, the free preview allows one stream at a time per server
process. Graceful shutdown begins one hour after startup, even if the server
has been idle. WebRTC and Media over QUIC require an
[offline full license](https://dispergo.net/licensing/).

## Talk to us

To discuss a test partnership, email [contact@dispergo.dev](mailto:contact@dispergo.dev)
with a short description of your use case.

- **[Discussions](https://github.com/orgs/dispergo/discussions):** questions,
  integration help, and ideas.
- **[Issues](https://github.com/dispergo/.github/issues):** bug reports,
  interoperability problems, deployment trouble, documentation gaps, and feature
  requests.

Please [report suspected vulnerabilities privately](https://dispergo.net/support/#security).
Keep the details out of public issues and discussions.

For bug reports, include the version you are running, what you expected and
what happened. Remove secrets from configuration snippets and logs before
sharing them.
