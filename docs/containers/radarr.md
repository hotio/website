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
<tr><td><div id="tag6140" onclick="CopyToClipboard('tag6140');return false;" class="tag-decoration">nightly</div><div id="tag11455" onclick="CopyToClipboard('tag11455');return false;" class="tag-decoration">nightly-a515758</div><div id="tag20273" onclick="CopyToClipboard('tag20273');return false;" class="tag-decoration">nightly-7.1.2.11076</div></td><td>nightly</td><td><a href="https://github.com/hotio/radarr/commit/a5157581b40b11c06102f92df0d49df3666a6d46" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/radarr/actions/runs/49495247162" target="_blank">2026-12-15 08:13:25</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag21596" onclick="CopyToClipboard('tag21596');return false;" class="tag-decoration">release</div><div id="tag30104" onclick="CopyToClipboard('tag30104');return false;" class="tag-decoration">release-fc14ff4</div><div id="tag6381" onclick="CopyToClipboard('tag6381');return false;" class="tag-decoration">release-7.0.3.10918</div></td><td>master</td><td><a href="https://github.com/hotio/radarr/commit/fc14ff4c192bce24b0cdfac30e932abfd684dc60" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/radarr/actions/runs/49495246513" target="_blank">2026-12-15 08:13:25</a></td></tr>
<tr><td><div id="tag11608" onclick="CopyToClipboard('tag11608');return false;" class="tag-decoration">testing</div><div id="tag30066" onclick="CopyToClipboard('tag30066');return false;" class="tag-decoration">testing-217f6bf</div><div id="tag23790" onclick="CopyToClipboard('tag23790');return false;" class="tag-decoration">testing-7.1.1.11035</div></td><td>develop</td><td><a href="https://github.com/hotio/radarr/commit/217f6bfe04b3ccdd2c0ecba9eba2d9319f889661" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/radarr/actions/runs/49925378846" target="_blank">2026-12-16 22:52:01</a></td></tr>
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
