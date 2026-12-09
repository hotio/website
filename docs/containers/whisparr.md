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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag7408" onclick="CopyToClipboard('tag7408');return false;" class="tag-decoration">v2</div><div id="tag3873" onclick="CopyToClipboard('tag3873');return false;" class="tag-decoration">v2-02ca824</div><div id="tag25355" onclick="CopyToClipboard('tag25355');return false;" class="tag-decoration">v2-2.3.0-release.455</div><div id="tag6735" onclick="CopyToClipboard('tag6735');return false;" class="tag-decoration">v2-v2</div><div id="tag22565" onclick="CopyToClipboard('tag22565');return false;" class="tag-decoration">v2-v2.3</div><div id="tag6259" onclick="CopyToClipboard('tag6259');return false;" class="tag-decoration">v2-v2.3.0</div></td><td>v2</td><td><a href="https://github.com/hotio/whisparr/commit/02ca824505ef079220bf0392144ac3daa98912de" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/47568553023" target="_blank">2026-12-05 20:59:18</a></td></tr>
<tr><td><div id="tag11245" onclick="CopyToClipboard('tag11245');return false;" class="tag-decoration">v2-develop</div><div id="tag20478" onclick="CopyToClipboard('tag20478');return false;" class="tag-decoration">v2-develop-0b202cd</div><div id="tag20272" onclick="CopyToClipboard('tag20272');return false;" class="tag-decoration">v2-develop-2.3.0-develop.453</div><div id="tag26443" onclick="CopyToClipboard('tag26443');return false;" class="tag-decoration">v2-develop-v2</div><div id="tag14228" onclick="CopyToClipboard('tag14228');return false;" class="tag-decoration">v2-develop-v2.3</div><div id="tag22767" onclick="CopyToClipboard('tag22767');return false;" class="tag-decoration">v2-develop-v2.3.0</div></td><td>v2-develop</td><td><a href="https://github.com/hotio/whisparr/commit/0b202cd446ae7627e2d00a87b13d7b6ad064f0d3" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/48424752298" target="_blank">2026-12-09 22:52:13</a></td></tr>
<tr><td><div id="tag30873" onclick="CopyToClipboard('tag30873');return false;" class="tag-decoration">v3</div><div id="tag31263" onclick="CopyToClipboard('tag31263');return false;" class="tag-decoration">v3-c004e58</div><div id="tag3762" onclick="CopyToClipboard('tag3762');return false;" class="tag-decoration">v3-3.6.5-release.1886</div><div id="tag2768" onclick="CopyToClipboard('tag2768');return false;" class="tag-decoration">v3-v3</div><div id="tag31564" onclick="CopyToClipboard('tag31564');return false;" class="tag-decoration">v3-v3.6</div><div id="tag31358" onclick="CopyToClipboard('tag31358');return false;" class="tag-decoration">v3-v3.6.5</div></td><td>eros</td><td><a href="https://github.com/hotio/whisparr/commit/c004e58145df088f18fdd22f15c44f9cf68959e6" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/47568548838" target="_blank">2026-12-05 20:59:14</a></td></tr>
<tr><td><div id="tag10440" onclick="CopyToClipboard('tag10440');return false;" class="tag-decoration">v3-develop</div><div id="tag29085" onclick="CopyToClipboard('tag29085');return false;" class="tag-decoration">v3-develop-7f8c414</div><div id="tag19770" onclick="CopyToClipboard('tag19770');return false;" class="tag-decoration">v3-develop-3.6.6-develop.1954</div><div id="tag3090" onclick="CopyToClipboard('tag3090');return false;" class="tag-decoration">v3-develop-v3</div><div id="tag15786" onclick="CopyToClipboard('tag15786');return false;" class="tag-decoration">v3-develop-v3.6</div><div id="tag5597" onclick="CopyToClipboard('tag5597');return false;" class="tag-decoration">v3-develop-v3.6.6</div></td><td>eros-develop</td><td><a href="https://github.com/hotio/whisparr/commit/7f8c4140fa3d8b2d7bc5ba5d9b5e40e1b81a9413" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/47568553395" target="_blank">2026-12-05 20:59:18</a></td></tr>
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
