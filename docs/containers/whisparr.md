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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag11103" onclick="CopyToClipboard('tag11103');return false;" class="tag-decoration">v2</div><div id="tag11498" onclick="CopyToClipboard('tag11498');return false;" class="tag-decoration">v2-fe0bf42</div><div id="tag4641" onclick="CopyToClipboard('tag4641');return false;" class="tag-decoration">v2-2.3.0-release.455</div><div id="tag17967" onclick="CopyToClipboard('tag17967');return false;" class="tag-decoration">v2-v2</div><div id="tag23143" onclick="CopyToClipboard('tag23143');return false;" class="tag-decoration">v2-v2.3</div><div id="tag20490" onclick="CopyToClipboard('tag20490');return false;" class="tag-decoration">v2-v2.3.0</div></td><td>v2</td><td><a href="https://github.com/hotio/whisparr/commit/fe0bf420e63c2f28d0378032b3c43314b481c845" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/48868929688" target="_blank">2026-12-11 20:27:05</a></td></tr>
<tr><td><div id="tag22929" onclick="CopyToClipboard('tag22929');return false;" class="tag-decoration">v2-develop</div><div id="tag14806" onclick="CopyToClipboard('tag14806');return false;" class="tag-decoration">v2-develop-97baaf6</div><div id="tag29096" onclick="CopyToClipboard('tag29096');return false;" class="tag-decoration">v2-develop-2.3.0-develop.453</div><div id="tag6175" onclick="CopyToClipboard('tag6175');return false;" class="tag-decoration">v2-develop-v2</div><div id="tag26515" onclick="CopyToClipboard('tag26515');return false;" class="tag-decoration">v2-develop-v2.3</div><div id="tag924" onclick="CopyToClipboard('tag924');return false;" class="tag-decoration">v2-develop-v2.3.0</div></td><td>v2-develop</td><td><a href="https://github.com/hotio/whisparr/commit/97baaf651162f51582b91222f5560d9ea0e20f12" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/48868942698" target="_blank">2026-12-11 20:27:09</a></td></tr>
<tr><td><div id="tag19225" onclick="CopyToClipboard('tag19225');return false;" class="tag-decoration">v3</div><div id="tag12048" onclick="CopyToClipboard('tag12048');return false;" class="tag-decoration">v3-f2c14e9</div><div id="tag21145" onclick="CopyToClipboard('tag21145');return false;" class="tag-decoration">v3-3.6.5-release.1886</div><div id="tag11955" onclick="CopyToClipboard('tag11955');return false;" class="tag-decoration">v3-v3</div><div id="tag326" onclick="CopyToClipboard('tag326');return false;" class="tag-decoration">v3-v3.6</div><div id="tag22103" onclick="CopyToClipboard('tag22103');return false;" class="tag-decoration">v3-v3.6.5</div></td><td>eros</td><td><a href="https://github.com/hotio/whisparr/commit/f2c14e9367feabee29537eb4929c58a28f7531d6" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/48868963322" target="_blank">2026-12-11 20:27:16</a></td></tr>
<tr><td><div id="tag20554" onclick="CopyToClipboard('tag20554');return false;" class="tag-decoration">v3-develop</div><div id="tag10689" onclick="CopyToClipboard('tag10689');return false;" class="tag-decoration">v3-develop-060cca8</div><div id="tag17790" onclick="CopyToClipboard('tag17790');return false;" class="tag-decoration">v3-develop-3.6.6-develop.1954</div><div id="tag24037" onclick="CopyToClipboard('tag24037');return false;" class="tag-decoration">v3-develop-v3</div><div id="tag19675" onclick="CopyToClipboard('tag19675');return false;" class="tag-decoration">v3-develop-v3.6</div><div id="tag14969" onclick="CopyToClipboard('tag14969');return false;" class="tag-decoration">v3-develop-v3.6.6</div></td><td>eros-develop</td><td><a href="https://github.com/hotio/whisparr/commit/060cca8d18f3e53aefeef324971b3fd2d7c0768e" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/48868938365" target="_blank">2026-12-11 20:27:08</a></td></tr>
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
