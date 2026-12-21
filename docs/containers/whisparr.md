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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag14178" onclick="CopyToClipboard('tag14178');return false;" class="tag-decoration">v2</div><div id="tag18888" onclick="CopyToClipboard('tag18888');return false;" class="tag-decoration">v2-1298830</div><div id="tag17647" onclick="CopyToClipboard('tag17647');return false;" class="tag-decoration">v2-2.3.0-release.455</div><div id="tag17895" onclick="CopyToClipboard('tag17895');return false;" class="tag-decoration">v2-v2</div><div id="tag10950" onclick="CopyToClipboard('tag10950');return false;" class="tag-decoration">v2-v2.3</div><div id="tag25493" onclick="CopyToClipboard('tag25493');return false;" class="tag-decoration">v2-v2.3.0</div></td><td>v2</td><td><a href="https://github.com/hotio/whisparr/commit/1298830cf4e0377f33971b74748bfa1cbb46ed99" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/50380200245" target="_blank">2026-12-18 20:18:11</a></td></tr>
<tr><td><div id="tag32590" onclick="CopyToClipboard('tag32590');return false;" class="tag-decoration">v2-develop</div><div id="tag26336" onclick="CopyToClipboard('tag26336');return false;" class="tag-decoration">v2-develop-4031510</div><div id="tag21473" onclick="CopyToClipboard('tag21473');return false;" class="tag-decoration">v2-develop-2.3.0-develop.453</div><div id="tag11142" onclick="CopyToClipboard('tag11142');return false;" class="tag-decoration">v2-develop-v2</div><div id="tag31940" onclick="CopyToClipboard('tag31940');return false;" class="tag-decoration">v2-develop-v2.3</div><div id="tag470" onclick="CopyToClipboard('tag470');return false;" class="tag-decoration">v2-develop-v2.3.0</div></td><td>v2-develop</td><td><a href="https://github.com/hotio/whisparr/commit/40315102b11761c567843afd41bea165c95b9745" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/50380225002" target="_blank">2026-12-18 20:18:21</a></td></tr>
<tr><td><div id="tag5492" onclick="CopyToClipboard('tag5492');return false;" class="tag-decoration">v3</div><div id="tag32532" onclick="CopyToClipboard('tag32532');return false;" class="tag-decoration">v3-dea4031</div><div id="tag7574" onclick="CopyToClipboard('tag7574');return false;" class="tag-decoration">v3-3.6.5-release.1886</div><div id="tag2344" onclick="CopyToClipboard('tag2344');return false;" class="tag-decoration">v3-v3</div><div id="tag32312" onclick="CopyToClipboard('tag32312');return false;" class="tag-decoration">v3-v3.6</div><div id="tag8968" onclick="CopyToClipboard('tag8968');return false;" class="tag-decoration">v3-v3.6.5</div></td><td>eros</td><td><a href="https://github.com/hotio/whisparr/commit/dea4031d8d451d9364dbf075cef2754e13f1a798" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/50380192480" target="_blank">2026-12-18 20:18:09</a></td></tr>
<tr><td><div id="tag26299" onclick="CopyToClipboard('tag26299');return false;" class="tag-decoration">v3-develop</div><div id="tag5179" onclick="CopyToClipboard('tag5179');return false;" class="tag-decoration">v3-develop-c652dc2</div><div id="tag17169" onclick="CopyToClipboard('tag17169');return false;" class="tag-decoration">v3-develop-3.6.6-develop.1954</div><div id="tag9026" onclick="CopyToClipboard('tag9026');return false;" class="tag-decoration">v3-develop-v3</div><div id="tag262" onclick="CopyToClipboard('tag262');return false;" class="tag-decoration">v3-develop-v3.6</div><div id="tag30873" onclick="CopyToClipboard('tag30873');return false;" class="tag-decoration">v3-develop-v3.6.6</div></td><td>eros-develop</td><td><a href="https://github.com/hotio/whisparr/commit/c652dc26f0af6efa5af5a607773b60435ec0bde1" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/50380204014" target="_blank">2026-12-18 20:18:13</a></td></tr>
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
