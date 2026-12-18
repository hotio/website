---
hide:
  - toc
title: hotio/whisparr
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/whisparr){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/whisparr){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project v2](https://github.com/whisparr/whisparr){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-link-16: Upstream Project v3](https://github.com/whisparr/whisparr-eros){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag4938" onclick="CopyToClipboard('tag4938');return false;" class="tag-decoration">v2</div><div id="tag6965" onclick="CopyToClipboard('tag6965');return false;" class="tag-decoration">v2-fdb9c13</div><div id="tag19765" onclick="CopyToClipboard('tag19765');return false;" class="tag-decoration">v2-2.3.0-release.455</div><div id="tag32389" onclick="CopyToClipboard('tag32389');return false;" class="tag-decoration">v2-v2</div><div id="tag15678" onclick="CopyToClipboard('tag15678');return false;" class="tag-decoration">v2-v2.3</div><div id="tag28440" onclick="CopyToClipboard('tag28440');return false;" class="tag-decoration">v2-v2.3.0</div></td><td>v2</td><td><a href="https://github.com/hotio/whisparr/commit/fdb9c13fee8d3f467ef3fbfa1eb95e0cd6aa1a3b" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/50213604291" target="_blank">2026-12-18 02:59:11</a></td></tr>
<tr><td><div id="tag20323" onclick="CopyToClipboard('tag20323');return false;" class="tag-decoration">v2-develop</div><div id="tag13107" onclick="CopyToClipboard('tag13107');return false;" class="tag-decoration">v2-develop-a2c22f8</div><div id="tag22477" onclick="CopyToClipboard('tag22477');return false;" class="tag-decoration">v2-develop-2.3.0-develop.453</div><div id="tag27328" onclick="CopyToClipboard('tag27328');return false;" class="tag-decoration">v2-develop-v2</div><div id="tag21132" onclick="CopyToClipboard('tag21132');return false;" class="tag-decoration">v2-develop-v2.3</div><div id="tag23623" onclick="CopyToClipboard('tag23623');return false;" class="tag-decoration">v2-develop-v2.3.0</div></td><td>v2-develop</td><td><a href="https://github.com/hotio/whisparr/commit/a2c22f827e6c4b3d0a0ffe0a13f07b7b599e8fe6" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/49948307759" target="_blank">2026-12-17 01:11:10</a></td></tr>
<tr><td><div id="tag30762" onclick="CopyToClipboard('tag30762');return false;" class="tag-decoration">v3</div><div id="tag7465" onclick="CopyToClipboard('tag7465');return false;" class="tag-decoration">v3-286fbc5</div><div id="tag28486" onclick="CopyToClipboard('tag28486');return false;" class="tag-decoration">v3-3.6.5-release.1886</div><div id="tag10390" onclick="CopyToClipboard('tag10390');return false;" class="tag-decoration">v3-v3</div><div id="tag24637" onclick="CopyToClipboard('tag24637');return false;" class="tag-decoration">v3-v3.6</div><div id="tag25935" onclick="CopyToClipboard('tag25935');return false;" class="tag-decoration">v3-v3.6.5</div></td><td>eros</td><td><a href="https://github.com/hotio/whisparr/commit/286fbc5694211a7b523da2ac521bb88d5840f8d4" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/49948304037" target="_blank">2026-12-17 01:11:08</a></td></tr>
<tr><td><div id="tag10286" onclick="CopyToClipboard('tag10286');return false;" class="tag-decoration">v3-develop</div><div id="tag17634" onclick="CopyToClipboard('tag17634');return false;" class="tag-decoration">v3-develop-ce6e930</div><div id="tag4773" onclick="CopyToClipboard('tag4773');return false;" class="tag-decoration">v3-develop-3.6.6-develop.1954</div><div id="tag21050" onclick="CopyToClipboard('tag21050');return false;" class="tag-decoration">v3-develop-v3</div><div id="tag20103" onclick="CopyToClipboard('tag20103');return false;" class="tag-decoration">v3-develop-v3.6</div><div id="tag4558" onclick="CopyToClipboard('tag4558');return false;" class="tag-decoration">v3-develop-v3.6.6</div></td><td>eros-develop</td><td><a href="https://github.com/hotio/whisparr/commit/ce6e9306aee6610b8040228a4c03aa8400d07bc3" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/49948314873" target="_blank">2026-12-17 01:11:13</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="whisparr" \
        -p 6969:6969 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="6969/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        -v /<host_folder_data>:/data \
        ghcr.io/hotio/whisparr
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      whisparr:
        container_name: whisparr
        image: ghcr.io/hotio/whisparr
        ports:
          - "6969:6969"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=6969/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
          - /<host_folder_data>:/data
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
