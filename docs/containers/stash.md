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
<tr><td><div id="tag3828" onclick="CopyToClipboard('tag3828');return false;" class="tag-decoration">nightly</div><div id="tag25147" onclick="CopyToClipboard('tag25147');return false;" class="tag-decoration">nightly-8fe2308</div><div id="tag27642" onclick="CopyToClipboard('tag27642');return false;" class="tag-decoration">nightly-1f8b89651abfbba38cd8ac304a551640887a1286</div></td><td>Unstable</td><td><a href="https://github.com/hotio/stash/commit/8fe230832df7a9dd35880c8d39ca28ffcb6b70ea" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/stash/actions/runs/50923898480" target="_blank">2026-12-21 23:20:05</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag26806" onclick="CopyToClipboard('tag26806');return false;" class="tag-decoration">release</div><div id="tag12623" onclick="CopyToClipboard('tag12623');return false;" class="tag-decoration">release-1f91baf</div><div id="tag29227" onclick="CopyToClipboard('tag29227');return false;" class="tag-decoration">release-0.32.1</div><div id="tag3785" onclick="CopyToClipboard('tag3785');return false;" class="tag-decoration">release-v0</div><div id="tag669" onclick="CopyToClipboard('tag669');return false;" class="tag-decoration">release-v0.32</div><div id="tag27224" onclick="CopyToClipboard('tag27224');return false;" class="tag-decoration">release-v0.32.1</div></td><td>Releases</td><td><a href="https://github.com/hotio/stash/commit/1f91baf62d0cc928cbbd2d6b4b04722e946941f0" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/stash/actions/runs/50923912559" target="_blank">2026-12-21 23:20:11</a></td></tr>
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
