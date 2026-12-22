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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag466" onclick="CopyToClipboard('tag466');return false;" class="tag-decoration">v2</div><div id="tag16630" onclick="CopyToClipboard('tag16630');return false;" class="tag-decoration">v2-271bd57</div><div id="tag25144" onclick="CopyToClipboard('tag25144');return false;" class="tag-decoration">v2-2.3.0-release.455</div><div id="tag9984" onclick="CopyToClipboard('tag9984');return false;" class="tag-decoration">v2-v2</div><div id="tag3543" onclick="CopyToClipboard('tag3543');return false;" class="tag-decoration">v2-v2.3</div><div id="tag14806" onclick="CopyToClipboard('tag14806');return false;" class="tag-decoration">v2-v2.3.0</div></td><td>v2</td><td><a href="https://github.com/hotio/whisparr/commit/271bd5700543b6c01df18acbb544e482bdac88a2" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/50974224776" target="_blank">2026-12-22 04:41:29</a></td></tr>
<tr><td><div id="tag29430" onclick="CopyToClipboard('tag29430');return false;" class="tag-decoration">v2-develop</div><div id="tag7354" onclick="CopyToClipboard('tag7354');return false;" class="tag-decoration">v2-develop-4031510</div><div id="tag19926" onclick="CopyToClipboard('tag19926');return false;" class="tag-decoration">v2-develop-2.3.0-develop.453</div><div id="tag31154" onclick="CopyToClipboard('tag31154');return false;" class="tag-decoration">v2-develop-v2</div><div id="tag21673" onclick="CopyToClipboard('tag21673');return false;" class="tag-decoration">v2-develop-v2.3</div><div id="tag6351" onclick="CopyToClipboard('tag6351');return false;" class="tag-decoration">v2-develop-v2.3.0</div></td><td>v2-develop</td><td><a href="https://github.com/hotio/whisparr/commit/40315102b11761c567843afd41bea165c95b9745" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/50380225002" target="_blank">2026-12-18 20:18:21</a></td></tr>
<tr><td><div id="tag2962" onclick="CopyToClipboard('tag2962');return false;" class="tag-decoration">v3</div><div id="tag14062" onclick="CopyToClipboard('tag14062');return false;" class="tag-decoration">v3-dea4031</div><div id="tag12544" onclick="CopyToClipboard('tag12544');return false;" class="tag-decoration">v3-3.6.5-release.1886</div><div id="tag15938" onclick="CopyToClipboard('tag15938');return false;" class="tag-decoration">v3-v3</div><div id="tag3881" onclick="CopyToClipboard('tag3881');return false;" class="tag-decoration">v3-v3.6</div><div id="tag12743" onclick="CopyToClipboard('tag12743');return false;" class="tag-decoration">v3-v3.6.5</div></td><td>eros</td><td><a href="https://github.com/hotio/whisparr/commit/dea4031d8d451d9364dbf075cef2754e13f1a798" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/50380192480" target="_blank">2026-12-18 20:18:09</a></td></tr>
<tr><td><div id="tag9385" onclick="CopyToClipboard('tag9385');return false;" class="tag-decoration">v3-develop</div><div id="tag21204" onclick="CopyToClipboard('tag21204');return false;" class="tag-decoration">v3-develop-5695205</div><div id="tag15444" onclick="CopyToClipboard('tag15444');return false;" class="tag-decoration">v3-develop-3.6.6-develop.1954</div><div id="tag20803" onclick="CopyToClipboard('tag20803');return false;" class="tag-decoration">v3-develop-v3</div><div id="tag25470" onclick="CopyToClipboard('tag25470');return false;" class="tag-decoration">v3-develop-v3.6</div><div id="tag29769" onclick="CopyToClipboard('tag29769');return false;" class="tag-decoration">v3-develop-v3.6.6</div></td><td>eros-develop</td><td><a href="https://github.com/hotio/whisparr/commit/5695205b19f3728527ca3bca1571e43929360188" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/50974238959" target="_blank">2026-12-22 04:41:35</a></td></tr>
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
