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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag9728" onclick="CopyToClipboard('tag9728');return false;" class="tag-decoration">v2</div><div id="tag26208" onclick="CopyToClipboard('tag26208');return false;" class="tag-decoration">v2-791ade3</div><div id="tag16431" onclick="CopyToClipboard('tag16431');return false;" class="tag-decoration">v2-2.3.0-release.455</div><div id="tag19526" onclick="CopyToClipboard('tag19526');return false;" class="tag-decoration">v2-v2</div><div id="tag6094" onclick="CopyToClipboard('tag6094');return false;" class="tag-decoration">v2-v2.3</div><div id="tag1608" onclick="CopyToClipboard('tag1608');return false;" class="tag-decoration">v2-v2.3.0</div></td><td>v2</td><td><a href="https://github.com/hotio/whisparr/commit/791ade35a8660348d4bdf811a06b431e9a053368" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/49888854543" target="_blank">2026-12-16 19:47:55</a></td></tr>
<tr><td><div id="tag7211" onclick="CopyToClipboard('tag7211');return false;" class="tag-decoration">v2-develop</div><div id="tag8127" onclick="CopyToClipboard('tag8127');return false;" class="tag-decoration">v2-develop-a2c22f8</div><div id="tag13352" onclick="CopyToClipboard('tag13352');return false;" class="tag-decoration">v2-develop-2.3.0-develop.453</div><div id="tag13297" onclick="CopyToClipboard('tag13297');return false;" class="tag-decoration">v2-develop-v2</div><div id="tag8322" onclick="CopyToClipboard('tag8322');return false;" class="tag-decoration">v2-develop-v2.3</div><div id="tag3502" onclick="CopyToClipboard('tag3502');return false;" class="tag-decoration">v2-develop-v2.3.0</div></td><td>v2-develop</td><td><a href="https://github.com/hotio/whisparr/commit/a2c22f827e6c4b3d0a0ffe0a13f07b7b599e8fe6" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/49948307759" target="_blank">2026-12-17 01:11:10</a></td></tr>
<tr><td><div id="tag27314" onclick="CopyToClipboard('tag27314');return false;" class="tag-decoration">v3</div><div id="tag21100" onclick="CopyToClipboard('tag21100');return false;" class="tag-decoration">v3-286fbc5</div><div id="tag25837" onclick="CopyToClipboard('tag25837');return false;" class="tag-decoration">v3-3.6.5-release.1886</div><div id="tag19486" onclick="CopyToClipboard('tag19486');return false;" class="tag-decoration">v3-v3</div><div id="tag7491" onclick="CopyToClipboard('tag7491');return false;" class="tag-decoration">v3-v3.6</div><div id="tag366" onclick="CopyToClipboard('tag366');return false;" class="tag-decoration">v3-v3.6.5</div></td><td>eros</td><td><a href="https://github.com/hotio/whisparr/commit/286fbc5694211a7b523da2ac521bb88d5840f8d4" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/49948304037" target="_blank">2026-12-17 01:11:08</a></td></tr>
<tr><td><div id="tag9008" onclick="CopyToClipboard('tag9008');return false;" class="tag-decoration">v3-develop</div><div id="tag1788" onclick="CopyToClipboard('tag1788');return false;" class="tag-decoration">v3-develop-ce6e930</div><div id="tag2740" onclick="CopyToClipboard('tag2740');return false;" class="tag-decoration">v3-develop-3.6.6-develop.1954</div><div id="tag13415" onclick="CopyToClipboard('tag13415');return false;" class="tag-decoration">v3-develop-v3</div><div id="tag25420" onclick="CopyToClipboard('tag25420');return false;" class="tag-decoration">v3-develop-v3.6</div><div id="tag26184" onclick="CopyToClipboard('tag26184');return false;" class="tag-decoration">v3-develop-v3.6.6</div></td><td>eros-develop</td><td><a href="https://github.com/hotio/whisparr/commit/ce6e9306aee6610b8040228a4c03aa8400d07bc3" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/49948314873" target="_blank">2026-12-17 01:11:13</a></td></tr>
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
