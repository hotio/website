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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag23900" onclick="CopyToClipboard('tag23900');return false;" class="tag-decoration">v2</div><div id="tag3666" onclick="CopyToClipboard('tag3666');return false;" class="tag-decoration">v2-791ade3</div><div id="tag12563" onclick="CopyToClipboard('tag12563');return false;" class="tag-decoration">v2-2.3.0-release.455</div><div id="tag11882" onclick="CopyToClipboard('tag11882');return false;" class="tag-decoration">v2-v2</div><div id="tag10265" onclick="CopyToClipboard('tag10265');return false;" class="tag-decoration">v2-v2.3</div><div id="tag23390" onclick="CopyToClipboard('tag23390');return false;" class="tag-decoration">v2-v2.3.0</div></td><td>v2</td><td><a href="https://github.com/hotio/whisparr/commit/791ade35a8660348d4bdf811a06b431e9a053368" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/49888854543" target="_blank">2026-12-16 19:47:55</a></td></tr>
<tr><td><div id="tag23338" onclick="CopyToClipboard('tag23338');return false;" class="tag-decoration">v2-develop</div><div id="tag32021" onclick="CopyToClipboard('tag32021');return false;" class="tag-decoration">v2-develop-43c5f66</div><div id="tag13438" onclick="CopyToClipboard('tag13438');return false;" class="tag-decoration">v2-develop-2.3.0-develop.453</div><div id="tag15534" onclick="CopyToClipboard('tag15534');return false;" class="tag-decoration">v2-develop-v2</div><div id="tag24567" onclick="CopyToClipboard('tag24567');return false;" class="tag-decoration">v2-develop-v2.3</div><div id="tag27878" onclick="CopyToClipboard('tag27878');return false;" class="tag-decoration">v2-develop-v2.3.0</div></td><td>v2-develop</td><td><a href="https://github.com/hotio/whisparr/commit/43c5f6685c3d29382e20b1a1a543ab053d9dd1d6" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/49451015070" target="_blank">2026-12-15 02:57:06</a></td></tr>
<tr><td><div id="tag27824" onclick="CopyToClipboard('tag27824');return false;" class="tag-decoration">v3</div><div id="tag32244" onclick="CopyToClipboard('tag32244');return false;" class="tag-decoration">v3-0a012e3</div><div id="tag30481" onclick="CopyToClipboard('tag30481');return false;" class="tag-decoration">v3-3.6.5-release.1886</div><div id="tag17404" onclick="CopyToClipboard('tag17404');return false;" class="tag-decoration">v3-v3</div><div id="tag2069" onclick="CopyToClipboard('tag2069');return false;" class="tag-decoration">v3-v3.6</div><div id="tag28235" onclick="CopyToClipboard('tag28235');return false;" class="tag-decoration">v3-v3.6.5</div></td><td>eros</td><td><a href="https://github.com/hotio/whisparr/commit/0a012e368ca2eb79b896788ddc1f675dbeccde2e" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/49451027311" target="_blank">2026-12-15 02:57:12</a></td></tr>
<tr><td><div id="tag30899" onclick="CopyToClipboard('tag30899');return false;" class="tag-decoration">v3-develop</div><div id="tag25269" onclick="CopyToClipboard('tag25269');return false;" class="tag-decoration">v3-develop-1df4503</div><div id="tag10857" onclick="CopyToClipboard('tag10857');return false;" class="tag-decoration">v3-develop-3.6.6-develop.1954</div><div id="tag8291" onclick="CopyToClipboard('tag8291');return false;" class="tag-decoration">v3-develop-v3</div><div id="tag18452" onclick="CopyToClipboard('tag18452');return false;" class="tag-decoration">v3-develop-v3.6</div><div id="tag19508" onclick="CopyToClipboard('tag19508');return false;" class="tag-decoration">v3-develop-v3.6.6</div></td><td>eros-develop</td><td><a href="https://github.com/hotio/whisparr/commit/1df45034ccf68df157b360e0e2dc896b0fb62038" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/49451026383" target="_blank">2026-12-15 02:57:10</a></td></tr>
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
