## Prerequisites

- One of
    - Docker with no additional dependencies
    - Go 1.25+, or a pre-compiled release binary
        - In that case, you must also have a local installation of
            - `nmap` to run the default scanner
            - `libpcap` and `masscan` for the masscan scanner
- Network access to authorized targets

## Fastest run (Docker)

```bash
docker run --rm -t --net=host ullaakut/cameradar --targets 192.168.100.0/24
```

This scans default RTSP ports: `554`, `5554`, and `8554`.

## Local install (Go)

```bash
go install github.com/Ullaakut/cameradar/v6/cmd/cameradar@latest
cameradar --targets 192.168.100.0/24
```

## Run a pre-compiled binary (GitHub Releases)

1. Open [latest releases](https://github.com/Ullaakut/cameradar/releases/latest).
2. In the **Assets** section, download the pre-compiled binary for your platform.
3. If needed, extract the downloaded file and make the binary executable:

```bash
chmod +x cameradar
```

4. Install it into your `PATH` (standard Linux/macOS location):

```bash
sudo install -m 0755 cameradar /usr/local/bin/cameradar
```

5. Run it like any other command:

```bash
cameradar --targets 192.168.100.0/24
```

## Typical next flags

- `--ports "554,8554"` to override ports
- `--scanner masscan` for faster large-range discovery
- `--ui plain` for non-interactive terminals
- `--output /tmp/cameradar.m3u` to write an M3U playlist

## Next reading

- [[Configuration reference]]
- [[Troubleshooting & FAQ]]
