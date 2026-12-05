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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag17615" onclick="CopyToClipboard('tag17615');return false;" class="tag-decoration">v2</div><div id="tag7871" onclick="CopyToClipboard('tag7871');return false;" class="tag-decoration">v2-02ca824</div><div id="tag15695" onclick="CopyToClipboard('tag15695');return false;" class="tag-decoration">v2-2.3.0-release.455</div><div id="tag9489" onclick="CopyToClipboard('tag9489');return false;" class="tag-decoration">v2-v2</div><div id="tag32766" onclick="CopyToClipboard('tag32766');return false;" class="tag-decoration">v2-v2.3</div><div id="tag7036" onclick="CopyToClipboard('tag7036');return false;" class="tag-decoration">v2-v2.3.0</div></td><td>v2</td><td><a href="https://github.com/hotio/whisparr/commit/02ca824505ef079220bf0392144ac3daa98912de" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/47568553023" target="_blank">2026-12-05 20:59:18</a></td></tr>
<tr><td><div id="tag11313" onclick="CopyToClipboard('tag11313');return false;" class="tag-decoration">v2-develop</div><div id="tag19499" onclick="CopyToClipboard('tag19499');return false;" class="tag-decoration">v2-develop-bb87961</div><div id="tag28099" onclick="CopyToClipboard('tag28099');return false;" class="tag-decoration">v2-develop-2.3.0-develop.453</div><div id="tag32478" onclick="CopyToClipboard('tag32478');return false;" class="tag-decoration">v2-develop-v2</div><div id="tag25398" onclick="CopyToClipboard('tag25398');return false;" class="tag-decoration">v2-develop-v2.3</div><div id="tag26946" onclick="CopyToClipboard('tag26946');return false;" class="tag-decoration">v2-develop-v2.3.0</div></td><td>v2-develop</td><td><a href="https://github.com/hotio/whisparr/commit/bb879618e2dd39cfcd16c73a27ea47956198357c" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/47568552195" target="_blank">2026-12-05 20:59:17</a></td></tr>
<tr><td><div id="tag15119" onclick="CopyToClipboard('tag15119');return false;" class="tag-decoration">v3</div><div id="tag25017" onclick="CopyToClipboard('tag25017');return false;" class="tag-decoration">v3-c004e58</div><div id="tag31475" onclick="CopyToClipboard('tag31475');return false;" class="tag-decoration">v3-3.6.5-release.1886</div><div id="tag8040" onclick="CopyToClipboard('tag8040');return false;" class="tag-decoration">v3-v3</div><div id="tag30972" onclick="CopyToClipboard('tag30972');return false;" class="tag-decoration">v3-v3.6</div><div id="tag23983" onclick="CopyToClipboard('tag23983');return false;" class="tag-decoration">v3-v3.6.5</div></td><td>eros</td><td><a href="https://github.com/hotio/whisparr/commit/c004e58145df088f18fdd22f15c44f9cf68959e6" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/47568548838" target="_blank">2026-12-05 20:59:14</a></td></tr>
<tr><td><div id="tag31038" onclick="CopyToClipboard('tag31038');return false;" class="tag-decoration">v3-develop</div><div id="tag8008" onclick="CopyToClipboard('tag8008');return false;" class="tag-decoration">v3-develop-7f8c414</div><div id="tag2768" onclick="CopyToClipboard('tag2768');return false;" class="tag-decoration">v3-develop-3.6.6-develop.1954</div><div id="tag27361" onclick="CopyToClipboard('tag27361');return false;" class="tag-decoration">v3-develop-v3</div><div id="tag4425" onclick="CopyToClipboard('tag4425');return false;" class="tag-decoration">v3-develop-v3.6</div><div id="tag5959" onclick="CopyToClipboard('tag5959');return false;" class="tag-decoration">v3-develop-v3.6.6</div></td><td>eros-develop</td><td><a href="https://github.com/hotio/whisparr/commit/7f8c4140fa3d8b2d7bc5ba5d9b5e40e1b81a9413" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/47568553395" target="_blank">2026-12-05 20:59:18</a></td></tr>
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
