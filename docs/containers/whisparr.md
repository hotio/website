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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag26966" onclick="CopyToClipboard('tag26966');return false;" class="tag-decoration">v2</div><div id="tag30619" onclick="CopyToClipboard('tag30619');return false;" class="tag-decoration">v2-fdb9c13</div><div id="tag21752" onclick="CopyToClipboard('tag21752');return false;" class="tag-decoration">v2-2.3.0-release.455</div><div id="tag7274" onclick="CopyToClipboard('tag7274');return false;" class="tag-decoration">v2-v2</div><div id="tag14717" onclick="CopyToClipboard('tag14717');return false;" class="tag-decoration">v2-v2.3</div><div id="tag19403" onclick="CopyToClipboard('tag19403');return false;" class="tag-decoration">v2-v2.3.0</div></td><td>v2</td><td><a href="https://github.com/hotio/whisparr/commit/fdb9c13fee8d3f467ef3fbfa1eb95e0cd6aa1a3b" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/50213604291" target="_blank">2026-12-18 02:59:11</a></td></tr>
<tr><td><div id="tag5504" onclick="CopyToClipboard('tag5504');return false;" class="tag-decoration">v2-develop</div><div id="tag1396" onclick="CopyToClipboard('tag1396');return false;" class="tag-decoration">v2-develop-11cfe3f</div><div id="tag12618" onclick="CopyToClipboard('tag12618');return false;" class="tag-decoration">v2-develop-2.3.0-develop.453</div><div id="tag1953" onclick="CopyToClipboard('tag1953');return false;" class="tag-decoration">v2-develop-v2</div><div id="tag6160" onclick="CopyToClipboard('tag6160');return false;" class="tag-decoration">v2-develop-v2.3</div><div id="tag6247" onclick="CopyToClipboard('tag6247');return false;" class="tag-decoration">v2-develop-v2.3.0</div></td><td>v2-develop</td><td><a href="https://github.com/hotio/whisparr/commit/11cfe3f2565da471435a80cd6660a0c99c2303ab" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/50213596923" target="_blank">2026-12-18 02:59:07</a></td></tr>
<tr><td><div id="tag19481" onclick="CopyToClipboard('tag19481');return false;" class="tag-decoration">v3</div><div id="tag2894" onclick="CopyToClipboard('tag2894');return false;" class="tag-decoration">v3-286fbc5</div><div id="tag31314" onclick="CopyToClipboard('tag31314');return false;" class="tag-decoration">v3-3.6.5-release.1886</div><div id="tag22741" onclick="CopyToClipboard('tag22741');return false;" class="tag-decoration">v3-v3</div><div id="tag6743" onclick="CopyToClipboard('tag6743');return false;" class="tag-decoration">v3-v3.6</div><div id="tag23384" onclick="CopyToClipboard('tag23384');return false;" class="tag-decoration">v3-v3.6.5</div></td><td>eros</td><td><a href="https://github.com/hotio/whisparr/commit/286fbc5694211a7b523da2ac521bb88d5840f8d4" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/49948304037" target="_blank">2026-12-17 01:11:08</a></td></tr>
<tr><td><div id="tag19510" onclick="CopyToClipboard('tag19510');return false;" class="tag-decoration">v3-develop</div><div id="tag25778" onclick="CopyToClipboard('tag25778');return false;" class="tag-decoration">v3-develop-ce6e930</div><div id="tag32176" onclick="CopyToClipboard('tag32176');return false;" class="tag-decoration">v3-develop-3.6.6-develop.1954</div><div id="tag25343" onclick="CopyToClipboard('tag25343');return false;" class="tag-decoration">v3-develop-v3</div><div id="tag14146" onclick="CopyToClipboard('tag14146');return false;" class="tag-decoration">v3-develop-v3.6</div><div id="tag3493" onclick="CopyToClipboard('tag3493');return false;" class="tag-decoration">v3-develop-v3.6.6</div></td><td>eros-develop</td><td><a href="https://github.com/hotio/whisparr/commit/ce6e9306aee6610b8040228a4c03aa8400d07bc3" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/49948314873" target="_blank">2026-12-17 01:11:13</a></td></tr>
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
