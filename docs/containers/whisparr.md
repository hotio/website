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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag24920" onclick="CopyToClipboard('tag24920');return false;" class="tag-decoration">v2</div><div id="tag1274" onclick="CopyToClipboard('tag1274');return false;" class="tag-decoration">v2-271bd57</div><div id="tag11278" onclick="CopyToClipboard('tag11278');return false;" class="tag-decoration">v2-2.3.0-release.455</div><div id="tag32162" onclick="CopyToClipboard('tag32162');return false;" class="tag-decoration">v2-v2</div><div id="tag3588" onclick="CopyToClipboard('tag3588');return false;" class="tag-decoration">v2-v2.3</div><div id="tag13155" onclick="CopyToClipboard('tag13155');return false;" class="tag-decoration">v2-v2.3.0</div></td><td>v2</td><td><a href="https://github.com/hotio/whisparr/commit/271bd5700543b6c01df18acbb544e482bdac88a2" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/50974224776" target="_blank">2026-12-22 04:41:29</a></td></tr>
<tr><td><div id="tag9515" onclick="CopyToClipboard('tag9515');return false;" class="tag-decoration">v2-develop</div><div id="tag32582" onclick="CopyToClipboard('tag32582');return false;" class="tag-decoration">v2-develop-4031510</div><div id="tag22614" onclick="CopyToClipboard('tag22614');return false;" class="tag-decoration">v2-develop-2.3.0-develop.453</div><div id="tag24260" onclick="CopyToClipboard('tag24260');return false;" class="tag-decoration">v2-develop-v2</div><div id="tag15342" onclick="CopyToClipboard('tag15342');return false;" class="tag-decoration">v2-develop-v2.3</div><div id="tag11243" onclick="CopyToClipboard('tag11243');return false;" class="tag-decoration">v2-develop-v2.3.0</div></td><td>v2-develop</td><td><a href="https://github.com/hotio/whisparr/commit/40315102b11761c567843afd41bea165c95b9745" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/50380225002" target="_blank">2026-12-18 20:18:21</a></td></tr>
<tr><td><div id="tag25777" onclick="CopyToClipboard('tag25777');return false;" class="tag-decoration">v3</div><div id="tag10120" onclick="CopyToClipboard('tag10120');return false;" class="tag-decoration">v3-d516d49</div><div id="tag22287" onclick="CopyToClipboard('tag22287');return false;" class="tag-decoration">v3-3.6.5-release.1886</div><div id="tag19941" onclick="CopyToClipboard('tag19941');return false;" class="tag-decoration">v3-v3</div><div id="tag15699" onclick="CopyToClipboard('tag15699');return false;" class="tag-decoration">v3-v3.6</div><div id="tag17653" onclick="CopyToClipboard('tag17653');return false;" class="tag-decoration">v3-v3.6.5</div></td><td>eros</td><td><a href="https://github.com/hotio/whisparr/commit/d516d49cc2f36e29688f2c5059112987c563f9f4" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/50974267093" target="_blank">2026-12-22 04:41:47</a></td></tr>
<tr><td><div id="tag19813" onclick="CopyToClipboard('tag19813');return false;" class="tag-decoration">v3-develop</div><div id="tag2965" onclick="CopyToClipboard('tag2965');return false;" class="tag-decoration">v3-develop-5695205</div><div id="tag1058" onclick="CopyToClipboard('tag1058');return false;" class="tag-decoration">v3-develop-3.6.6-develop.1954</div><div id="tag17573" onclick="CopyToClipboard('tag17573');return false;" class="tag-decoration">v3-develop-v3</div><div id="tag1346" onclick="CopyToClipboard('tag1346');return false;" class="tag-decoration">v3-develop-v3.6</div><div id="tag27688" onclick="CopyToClipboard('tag27688');return false;" class="tag-decoration">v3-develop-v3.6.6</div></td><td>eros-develop</td><td><a href="https://github.com/hotio/whisparr/commit/5695205b19f3728527ca3bca1571e43929360188" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/50974238959" target="_blank">2026-12-22 04:41:35</a></td></tr>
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
