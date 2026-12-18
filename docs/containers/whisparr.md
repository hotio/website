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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag30480" onclick="CopyToClipboard('tag30480');return false;" class="tag-decoration">v2</div><div id="tag581" onclick="CopyToClipboard('tag581');return false;" class="tag-decoration">v2-fdb9c13</div><div id="tag6658" onclick="CopyToClipboard('tag6658');return false;" class="tag-decoration">v2-2.3.0-release.455</div><div id="tag19158" onclick="CopyToClipboard('tag19158');return false;" class="tag-decoration">v2-v2</div><div id="tag12294" onclick="CopyToClipboard('tag12294');return false;" class="tag-decoration">v2-v2.3</div><div id="tag32158" onclick="CopyToClipboard('tag32158');return false;" class="tag-decoration">v2-v2.3.0</div></td><td>v2</td><td><a href="https://github.com/hotio/whisparr/commit/fdb9c13fee8d3f467ef3fbfa1eb95e0cd6aa1a3b" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/50213604291" target="_blank">2026-12-18 02:59:11</a></td></tr>
<tr><td><div id="tag9856" onclick="CopyToClipboard('tag9856');return false;" class="tag-decoration">v2-develop</div><div id="tag28006" onclick="CopyToClipboard('tag28006');return false;" class="tag-decoration">v2-develop-11cfe3f</div><div id="tag24591" onclick="CopyToClipboard('tag24591');return false;" class="tag-decoration">v2-develop-2.3.0-develop.453</div><div id="tag10331" onclick="CopyToClipboard('tag10331');return false;" class="tag-decoration">v2-develop-v2</div><div id="tag12419" onclick="CopyToClipboard('tag12419');return false;" class="tag-decoration">v2-develop-v2.3</div><div id="tag13325" onclick="CopyToClipboard('tag13325');return false;" class="tag-decoration">v2-develop-v2.3.0</div></td><td>v2-develop</td><td><a href="https://github.com/hotio/whisparr/commit/11cfe3f2565da471435a80cd6660a0c99c2303ab" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/50213596923" target="_blank">2026-12-18 02:59:07</a></td></tr>
<tr><td><div id="tag26560" onclick="CopyToClipboard('tag26560');return false;" class="tag-decoration">v3</div><div id="tag18995" onclick="CopyToClipboard('tag18995');return false;" class="tag-decoration">v3-f2a9a89</div><div id="tag30022" onclick="CopyToClipboard('tag30022');return false;" class="tag-decoration">v3-3.6.5-release.1886</div><div id="tag29562" onclick="CopyToClipboard('tag29562');return false;" class="tag-decoration">v3-v3</div><div id="tag3537" onclick="CopyToClipboard('tag3537');return false;" class="tag-decoration">v3-v3.6</div><div id="tag20988" onclick="CopyToClipboard('tag20988');return false;" class="tag-decoration">v3-v3.6.5</div></td><td>eros</td><td><a href="https://github.com/hotio/whisparr/commit/f2a9a89fb12440c1ec7d3fb29abf623bd3b012cf" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/50213613219" target="_blank">2026-12-18 02:59:16</a></td></tr>
<tr><td><div id="tag14499" onclick="CopyToClipboard('tag14499');return false;" class="tag-decoration">v3-develop</div><div id="tag27793" onclick="CopyToClipboard('tag27793');return false;" class="tag-decoration">v3-develop-062b11e</div><div id="tag19718" onclick="CopyToClipboard('tag19718');return false;" class="tag-decoration">v3-develop-3.6.6-develop.1954</div><div id="tag26153" onclick="CopyToClipboard('tag26153');return false;" class="tag-decoration">v3-develop-v3</div><div id="tag10183" onclick="CopyToClipboard('tag10183');return false;" class="tag-decoration">v3-develop-v3.6</div><div id="tag12853" onclick="CopyToClipboard('tag12853');return false;" class="tag-decoration">v3-develop-v3.6.6</div></td><td>eros-develop</td><td><a href="https://github.com/hotio/whisparr/commit/062b11ec50bb24fc231f94bfe62b820ecc1e1cec" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/50213612285" target="_blank">2026-12-18 02:59:16</a></td></tr>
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
