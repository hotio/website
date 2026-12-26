---
hide:
  - toc
title: hotio/prowlarr
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/prowlarr){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/prowlarr){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/prowlarr/prowlarr){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div id="tag17979" onclick="CopyToClipboard('tag17979');return false;" class="tag-decoration">nightly</div><div id="tag17016" onclick="CopyToClipboard('tag17016');return false;" class="tag-decoration">nightly-f907d5f</div><div id="tag11171" onclick="CopyToClipboard('tag11171');return false;" class="tag-decoration">nightly-3.3.0.5896</div></td><td>nightly</td><td><a href="https://github.com/hotio/prowlarr/commit/f907d5f8b4f8d54a4c24c6314078c639062432c8" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/prowlarr/actions/runs/51911592694" target="_blank">2026-12-26 06:50:24</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag10386" onclick="CopyToClipboard('tag10386');return false;" class="tag-decoration">release</div><div id="tag15801" onclick="CopyToClipboard('tag15801');return false;" class="tag-decoration">release-45ce185</div><div id="tag5208" onclick="CopyToClipboard('tag5208');return false;" class="tag-decoration">release-3.2.1.5871</div></td><td>master</td><td><a href="https://github.com/hotio/prowlarr/commit/45ce1853a87b0446e5dd73904a766e11e11d9384" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/prowlarr/actions/runs/51911556600" target="_blank">2026-12-26 06:50:05</a></td></tr>
<tr><td><div id="tag27512" onclick="CopyToClipboard('tag27512');return false;" class="tag-decoration">testing</div><div id="tag24953" onclick="CopyToClipboard('tag24953');return false;" class="tag-decoration">testing-d95aedc</div><div id="tag569" onclick="CopyToClipboard('tag569');return false;" class="tag-decoration">testing-3.2.1.5871</div></td><td>develop</td><td><a href="https://github.com/hotio/prowlarr/commit/d95aedcc891674c699f5a2b222cb040664f0dfd0" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/prowlarr/actions/runs/51911588498" target="_blank">2026-12-26 06:50:21</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="prowlarr" \
        -p 9696:9696 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="9696/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        ghcr.io/hotio/prowlarr
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      prowlarr:
        container_name: prowlarr
        image: ghcr.io/hotio/prowlarr
        ports:
          - "9696:9696"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=9696/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
