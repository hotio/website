---
hide:
  - toc
title: hotio/stash
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/stash){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/stash){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/stashapp/stash){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div id="tag1045" onclick="CopyToClipboard('tag1045');return false;" class="tag-decoration">nightly</div><div id="tag12390" onclick="CopyToClipboard('tag12390');return false;" class="tag-decoration">nightly-0411fa3</div><div id="tag22422" onclick="CopyToClipboard('tag22422');return false;" class="tag-decoration">nightly-2179973363b91c67f7168366a50d6e06ebbbd107</div></td><td>Unstable</td><td><a href="https://github.com/hotio/stash/commit/0411fa39772460ef6bb98f8a33fe93018eaa04dc" target="_blank">Modified: meta.json, packages.txt</a></td><td><a href="https://github.com/hotio/stash/actions/runs/49315813803" target="_blank">2026-12-14 14:59:38</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag31033" onclick="CopyToClipboard('tag31033');return false;" class="tag-decoration">release</div><div id="tag19910" onclick="CopyToClipboard('tag19910');return false;" class="tag-decoration">release-e3b1077</div><div id="tag21825" onclick="CopyToClipboard('tag21825');return false;" class="tag-decoration">release-0.32.1</div><div id="tag12340" onclick="CopyToClipboard('tag12340');return false;" class="tag-decoration">release-v0</div><div id="tag22154" onclick="CopyToClipboard('tag22154');return false;" class="tag-decoration">release-v0.32</div><div id="tag29833" onclick="CopyToClipboard('tag29833');return false;" class="tag-decoration">release-v0.32.1</div></td><td>Releases</td><td><a href="https://github.com/hotio/stash/commit/e3b10772a980e2fca4a16ebf7023d91439d5e13a" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/stash/actions/runs/49086138928" target="_blank">2026-12-13 08:16:09</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="stash" \
        -p 9999:9999 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="9999/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        -v /<host_folder_data>:/data \
        ghcr.io/hotio/stash
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      stash:
        container_name: stash
        image: ghcr.io/hotio/stash
        ports:
          - "9999:9999"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=9999/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
          - /<host_folder_data>:/data
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
