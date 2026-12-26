---
hide:
  - toc
title: hotio/radarr
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/radarr){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/radarr){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/radarr/radarr){ class="header-links" target="_blank" rel="noopener" }  

<div id="tags-table">
  <table>
    <thead>
      <tr>
        <th>Tags <span class="twemoji" title="Click Tag to Copy"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"><path d="M11 9h2V7h-2m1 13c-4.41 0-8-3.59-8-8s3.59-8 8-8 8 3.59 8 8-3.59 8-8 8m0-18A10 10 0 0 0 2 12a10 10 0 0 0 10 10 10 10 0 0 0 10-10A10 10 0 0 0 12 2m-1 15h2v-6h-2z"></path></svg></span></th>
        <th>Description</th>
        <th>Commit</th>
        <th>Last Updated</th>
      </tr>
    </thead>
    <tbody id="tags-table-body">
<tr><td><div id="tag30447" onclick="CopyToClipboard('tag30447');return false;" class="tag-decoration">nightly</div><div id="tag865" onclick="CopyToClipboard('tag865');return false;" class="tag-decoration">nightly-1830d61</div><div id="tag8006" onclick="CopyToClipboard('tag8006');return false;" class="tag-decoration">nightly-7.2.0.11120</div></td><td>nightly</td><td><a href="https://github.com/hotio/radarr/commit/1830d615bd19f49c99090ce1b2bc8583b07e6e66" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/radarr/actions/runs/51906400399" target="_blank">2026-12-26 06:01:10</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag24813" onclick="CopyToClipboard('tag24813');return false;" class="tag-decoration">release</div><div id="tag11604" onclick="CopyToClipboard('tag11604');return false;" class="tag-decoration">release-2c5e98a</div><div id="tag1705" onclick="CopyToClipboard('tag1705');return false;" class="tag-decoration">release-7.1.2.11103</div></td><td>master</td><td><a href="https://github.com/hotio/radarr/commit/2c5e98ad6231642e0a78d823108d4a5c3ae78c94" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/radarr/actions/runs/51906403629" target="_blank">2026-12-26 06:01:12</a></td></tr>
<tr><td><div id="tag20639" onclick="CopyToClipboard('tag20639');return false;" class="tag-decoration">testing</div><div id="tag26007" onclick="CopyToClipboard('tag26007');return false;" class="tag-decoration">testing-b146998</div><div id="tag24820" onclick="CopyToClipboard('tag24820');return false;" class="tag-decoration">testing-7.1.2.11103</div></td><td>develop</td><td><a href="https://github.com/hotio/radarr/commit/b1469988efcba869eb5e3c4cb0b0b508bc2d543f" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/radarr/actions/runs/51906410785" target="_blank">2026-12-26 06:01:15</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="radarr" \
        -p 7878:7878 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="7878/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        -v /<host_folder_data>:/data \
        ghcr.io/hotio/radarr
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      radarr:
        container_name: radarr
        image: ghcr.io/hotio/radarr
        ports:
          - "7878:7878"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=7878/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
          - /<host_folder_data>:/data
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
