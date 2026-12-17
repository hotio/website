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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag32111" onclick="CopyToClipboard('tag32111');return false;" class="tag-decoration">v2</div><div id="tag21511" onclick="CopyToClipboard('tag21511');return false;" class="tag-decoration">v2-791ade3</div><div id="tag8345" onclick="CopyToClipboard('tag8345');return false;" class="tag-decoration">v2-2.3.0-release.455</div><div id="tag14477" onclick="CopyToClipboard('tag14477');return false;" class="tag-decoration">v2-v2</div><div id="tag22482" onclick="CopyToClipboard('tag22482');return false;" class="tag-decoration">v2-v2.3</div><div id="tag11347" onclick="CopyToClipboard('tag11347');return false;" class="tag-decoration">v2-v2.3.0</div></td><td>v2</td><td><a href="https://github.com/hotio/whisparr/commit/791ade35a8660348d4bdf811a06b431e9a053368" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/49888854543" target="_blank">2026-12-16 19:47:55</a></td></tr>
<tr><td><div id="tag7702" onclick="CopyToClipboard('tag7702');return false;" class="tag-decoration">v2-develop</div><div id="tag27131" onclick="CopyToClipboard('tag27131');return false;" class="tag-decoration">v2-develop-e70ac75</div><div id="tag28281" onclick="CopyToClipboard('tag28281');return false;" class="tag-decoration">v2-develop-2.3.0-develop.453</div><div id="tag25199" onclick="CopyToClipboard('tag25199');return false;" class="tag-decoration">v2-develop-v2</div><div id="tag8286" onclick="CopyToClipboard('tag8286');return false;" class="tag-decoration">v2-develop-v2.3</div><div id="tag28883" onclick="CopyToClipboard('tag28883');return false;" class="tag-decoration">v2-develop-v2.3.0</div></td><td>v2-develop</td><td><a href="https://github.com/hotio/whisparr/commit/e70ac7506cedaf86e5a4996fc6b22c22554b932e" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/49888862204" target="_blank">2026-12-16 19:47:57</a></td></tr>
<tr><td><div id="tag23807" onclick="CopyToClipboard('tag23807');return false;" class="tag-decoration">v3</div><div id="tag2102" onclick="CopyToClipboard('tag2102');return false;" class="tag-decoration">v3-286fbc5</div><div id="tag23544" onclick="CopyToClipboard('tag23544');return false;" class="tag-decoration">v3-3.6.5-release.1886</div><div id="tag5232" onclick="CopyToClipboard('tag5232');return false;" class="tag-decoration">v3-v3</div><div id="tag31803" onclick="CopyToClipboard('tag31803');return false;" class="tag-decoration">v3-v3.6</div><div id="tag25281" onclick="CopyToClipboard('tag25281');return false;" class="tag-decoration">v3-v3.6.5</div></td><td>eros</td><td><a href="https://github.com/hotio/whisparr/commit/286fbc5694211a7b523da2ac521bb88d5840f8d4" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/49948304037" target="_blank">2026-12-17 01:11:08</a></td></tr>
<tr><td><div id="tag16045" onclick="CopyToClipboard('tag16045');return false;" class="tag-decoration">v3-develop</div><div id="tag5043" onclick="CopyToClipboard('tag5043');return false;" class="tag-decoration">v3-develop-ce6e930</div><div id="tag8644" onclick="CopyToClipboard('tag8644');return false;" class="tag-decoration">v3-develop-3.6.6-develop.1954</div><div id="tag24030" onclick="CopyToClipboard('tag24030');return false;" class="tag-decoration">v3-develop-v3</div><div id="tag12557" onclick="CopyToClipboard('tag12557');return false;" class="tag-decoration">v3-develop-v3.6</div><div id="tag1002" onclick="CopyToClipboard('tag1002');return false;" class="tag-decoration">v3-develop-v3.6.6</div></td><td>eros-develop</td><td><a href="https://github.com/hotio/whisparr/commit/ce6e9306aee6610b8040228a4c03aa8400d07bc3" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/49948314873" target="_blank">2026-12-17 01:11:13</a></td></tr>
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
