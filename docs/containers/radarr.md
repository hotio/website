---
hide:
  - toc
title: hotio/radarr
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/radarr){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/radarr){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/radarr/radarr){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div id="tag15810" onclick="CopyToClipboard('tag15810');return false;" class="tag-decoration">nightly</div><div id="tag4409" onclick="CopyToClipboard('tag4409');return false;" class="tag-decoration">nightly-d095627</div><div id="tag31917" onclick="CopyToClipboard('tag31917');return false;" class="tag-decoration">nightly-7.1.2.11038</div></td><td>nightly</td><td><a href="https://github.com/hotio/radarr/commit/d0956275da2374d864f0ec6fbf684bd3c2d15d8c" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/radarr/actions/runs/47952235923" target="_blank">2026-12-08 00:16:29</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag22526" onclick="CopyToClipboard('tag22526');return false;" class="tag-decoration">release</div><div id="tag30916" onclick="CopyToClipboard('tag30916');return false;" class="tag-decoration">release-00d20f0</div><div id="tag26061" onclick="CopyToClipboard('tag26061');return false;" class="tag-decoration">release-7.0.3.10918</div></td><td>master</td><td><a href="https://github.com/hotio/radarr/commit/00d20f0f7297c39698b136cdc498c0565a8e8e06" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/radarr/actions/runs/47569145357" target="_blank">2026-12-05 21:05:17</a></td></tr>
<tr><td><div id="tag13526" onclick="CopyToClipboard('tag13526');return false;" class="tag-decoration">testing</div><div id="tag9236" onclick="CopyToClipboard('tag9236');return false;" class="tag-decoration">testing-0a88b0e</div><div id="tag32756" onclick="CopyToClipboard('tag32756');return false;" class="tag-decoration">testing-7.1.0.10948</div></td><td>develop</td><td><a href="https://github.com/hotio/radarr/commit/0a88b0e9315810f36d62b0783470119a8bc4213e" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/radarr/actions/runs/47569146688" target="_blank">2026-12-05 21:05:18</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="radarr" \
        -p 7878:7878 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="7878/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        -v /<host_folder_data>:/data \
        ghcr.io/hotio/radarr
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      radarr:
        container_name: radarr
        image: ghcr.io/hotio/radarr
        ports:
          - "7878:7878"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=7878/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
          - /<host_folder_data>:/data
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
