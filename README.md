# PacketLens

A network packet viewer for learning. It shows packets in a table, takes each one apart layer by layer, and draws simple charts. Everything runs in the browser and no file is uploaded.

![An HTTP response with its Ethernet, IP and TCP layers](docs/screenshot.png)

## Features

- Sample data for TCP, DNS and HTTP
- Import of JSON and CSV files
- A packet inspector with the frame, Ethernet, IP, TCP or UDP and application layers
- Filters: free text, `port:443`, `src:10.0.0.1`, `dst:10.0.0.2` and `protocol:tcp`
- Charts for protocols and top sources, and a list of the largest flows
- Hints about handshakes, many SYN packets, large packets and bursts of DNS queries
- A learning page about network layers, the TCP handshake, DNS and TCP flags

PacketLens does not capture traffic and cannot open `.pcap` files. The hints are simple rules for learning, not a security tool.

## Run it locally

You need Node.js 20.9 or newer.

```bash
git clone https://github.com/Amit0730/packetlens.git
cd packetlens
npm install
npm run dev
```

Open http://localhost:3000.
No API key is needed.

## Import your own data

**CSV** needs a header row. These column names are recognised:

| Value | Column names |
| --- | --- |
| Time | `timestamp`, `time`, `date` |
| Source | `source`, `src`, `source_ip` |
| Destination | `destination`, `dst`, `dest`, `destination_ip` |
| Protocol | `protocol`, `proto` |
| Length | `length`, `len`, `size` |
| Info | `info`, `information`, `summary` |
| Ports | `source port`, `sport`, `srcport` and `destination port`, `dport`, `dstport` |

```csv
time,src,dst,proto,len,info,sport,dport
2026-01-01T10:00:00Z,10.0.0.1,10.0.0.2,TCP,60,hello,51234,443
```

**JSON** must be a list of packets in the format of `Packet` in `src/lib/types.ts`.

## Known issues

- The table header covers the first packet. The screenshot shows this: packet 1 is hidden.
- The settings button does nothing yet.

## Built with

Next.js 16, React 19, TypeScript, Tailwind CSS, shadcn/ui, Zustand, Recharts, Papa Parse
