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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag16761" onclick="CopyToClipboard('tag16761');return false;" class="tag-decoration">v2</div><div id="tag9998" onclick="CopyToClipboard('tag9998');return false;" class="tag-decoration">v2-02ca824</div><div id="tag23458" onclick="CopyToClipboard('tag23458');return false;" class="tag-decoration">v2-2.3.0-release.455</div><div id="tag12792" onclick="CopyToClipboard('tag12792');return false;" class="tag-decoration">v2-v2</div><div id="tag16934" onclick="CopyToClipboard('tag16934');return false;" class="tag-decoration">v2-v2.3</div><div id="tag6738" onclick="CopyToClipboard('tag6738');return false;" class="tag-decoration">v2-v2.3.0</div></td><td>v2</td><td><a href="https://github.com/hotio/whisparr/commit/02ca824505ef079220bf0392144ac3daa98912de" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/47568553023" target="_blank">2026-12-05 20:59:18</a></td></tr>
<tr><td><div id="tag15275" onclick="CopyToClipboard('tag15275');return false;" class="tag-decoration">v2-develop</div><div id="tag25370" onclick="CopyToClipboard('tag25370');return false;" class="tag-decoration">v2-develop-93211c2</div><div id="tag1483" onclick="CopyToClipboard('tag1483');return false;" class="tag-decoration">v2-develop-2.3.0-develop.453</div><div id="tag12292" onclick="CopyToClipboard('tag12292');return false;" class="tag-decoration">v2-develop-v2</div><div id="tag32318" onclick="CopyToClipboard('tag32318');return false;" class="tag-decoration">v2-develop-v2.3</div><div id="tag15179" onclick="CopyToClipboard('tag15179');return false;" class="tag-decoration">v2-develop-v2.3.0</div></td><td>v2-develop</td><td><a href="https://github.com/hotio/whisparr/commit/93211c2c19c3653c9ed74cd7afa41ce6bd9626b8" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/47281773356" target="_blank">2026-12-04 06:29:54</a></td></tr>
<tr><td><div id="tag29341" onclick="CopyToClipboard('tag29341');return false;" class="tag-decoration">v3</div><div id="tag27904" onclick="CopyToClipboard('tag27904');return false;" class="tag-decoration">v3-c004e58</div><div id="tag20719" onclick="CopyToClipboard('tag20719');return false;" class="tag-decoration">v3-3.6.5-release.1886</div><div id="tag2167" onclick="CopyToClipboard('tag2167');return false;" class="tag-decoration">v3-v3</div><div id="tag6578" onclick="CopyToClipboard('tag6578');return false;" class="tag-decoration">v3-v3.6</div><div id="tag2497" onclick="CopyToClipboard('tag2497');return false;" class="tag-decoration">v3-v3.6.5</div></td><td>eros</td><td><a href="https://github.com/hotio/whisparr/commit/c004e58145df088f18fdd22f15c44f9cf68959e6" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/47568548838" target="_blank">2026-12-05 20:59:14</a></td></tr>
<tr><td><div id="tag219" onclick="CopyToClipboard('tag219');return false;" class="tag-decoration">v3-develop</div><div id="tag23967" onclick="CopyToClipboard('tag23967');return false;" class="tag-decoration">v3-develop-7f8c414</div><div id="tag361" onclick="CopyToClipboard('tag361');return false;" class="tag-decoration">v3-develop-3.6.6-develop.1954</div><div id="tag32298" onclick="CopyToClipboard('tag32298');return false;" class="tag-decoration">v3-develop-v3</div><div id="tag21230" onclick="CopyToClipboard('tag21230');return false;" class="tag-decoration">v3-develop-v3.6</div><div id="tag29651" onclick="CopyToClipboard('tag29651');return false;" class="tag-decoration">v3-develop-v3.6.6</div></td><td>eros-develop</td><td><a href="https://github.com/hotio/whisparr/commit/7f8c4140fa3d8b2d7bc5ba5d9b5e40e1b81a9413" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/47568553395" target="_blank">2026-12-05 20:59:18</a></td></tr>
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
