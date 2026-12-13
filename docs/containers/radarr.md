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
<tr><td><div id="tag12386" onclick="CopyToClipboard('tag12386');return false;" class="tag-decoration">nightly</div><div id="tag24301" onclick="CopyToClipboard('tag24301');return false;" class="tag-decoration">nightly-38ff904</div><div id="tag1599" onclick="CopyToClipboard('tag1599');return false;" class="tag-decoration">nightly-7.1.2.11046</div></td><td>nightly</td><td><a href="https://github.com/hotio/radarr/commit/38ff904fd1e3d00ce5b57929ead105356058a912" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/radarr/actions/runs/48903311959" target="_blank">2026-12-12 00:07:03</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag8616" onclick="CopyToClipboard('tag8616');return false;" class="tag-decoration">release</div><div id="tag13943" onclick="CopyToClipboard('tag13943');return false;" class="tag-decoration">release-907967f</div><div id="tag32239" onclick="CopyToClipboard('tag32239');return false;" class="tag-decoration">release-7.0.3.10918</div></td><td>master</td><td><a href="https://github.com/hotio/radarr/commit/907967fd42cbbbb83a004ef3dcfb669f68340ba6" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/radarr/actions/runs/48903306057" target="_blank">2026-12-12 00:07:00</a></td></tr>
<tr><td><div id="tag18228" onclick="CopyToClipboard('tag18228');return false;" class="tag-decoration">testing</div><div id="tag13583" onclick="CopyToClipboard('tag13583');return false;" class="tag-decoration">testing-f61a2a7</div><div id="tag14458" onclick="CopyToClipboard('tag14458');return false;" class="tag-decoration">testing-7.1.1.11035</div></td><td>develop</td><td><a href="https://github.com/hotio/radarr/commit/f61a2a7cc7037f1580c6372dee92f4e478d5c26c" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/radarr/actions/runs/49075469719" target="_blank">2026-12-13 06:12:30</a></td></tr>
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
